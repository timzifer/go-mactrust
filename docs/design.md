# Design notes

What was decided, and what was measured on macOS 27 with Apple silicon. The notes come from
`appkit`, where these packages were until v0.12.

## Secure Enclave without blocks

`secureenclave.Open` does not call
`evaluatePolicy:localizedReason:reply:`. It puts an `LAContext` with
`localizedReason` into the attributes of `SecKeyCreateWithData`
(`kSecUseAuthenticationContext`); `SecKeyCreateDecryptedData` then shows
the system dialog and blocks until the person decides. No callback slot,
no main queue; a cancelled `ctx` sends `invalidate` to the context, which
ends the pending call with `LAErrorAppCancel`. The wrapped key is the
`toid` attribute of the key, not
`SecKeyCopyExternalRepresentation`. The access control of a key is read
from the description of its `SecAccessControl` (there is no public
accessor): operations and constraints sorted, the finger hashes of
`pbioc`/`pbioh` dropped, then compared with the description of a new
one with the same flags. On top, the key must refuse to decrypt with an
`LAContext` whose `interactionNotAllowed` is set.

## Several secrets, one approval

`secureenclave.OpenAll` restores
every key with the same `LAContext` (`kSecUseAuthenticationContext`)
and decrypts them one after the other; only the first decryption
shows the dialog. Measured on macOS 27 with Touch ID: three keys, one
touch, 2.5-3.8 s in all, the time of the touch; no
`evaluateAccessControl:` needed. From the second key on the context
has `interactionNotAllowed` set, so a key the first approval does not
cover fails instead of asking again, and `check` has already refused
every key whose access control differs from the one `Seal` gives.
The context is invalidated when the call returns; a second `OpenAll`
asks again (measured: it showed a new dialog). Not yet tried: the
approval by Apple Watch instead of Touch ID.

## Keychain: login keychain, Objective-C dictionaries

`keychain` uses
`SecItemAdd`/`SecItemCopyMatching`/`SecItemUpdate`/`SecItemDelete` on
generic passwords without `kSecUseDataProtectionKeychain`: the data
protection keychain needs a keychain access group and so a team ID. The
login keychain's default access list trusts the creating program's code
signature, which is enough for items the same program reads back; an ad
hoc signature changes with every build, so a rebuilt program asks once
more. Queries are `NSMutableDictionary` values (toll-free bridged to
`CFDictionary`) from the package's `symbols.txt`, as in `secureenclave`;
the C functions and `kSec*` constants are resolved by hand, and the
package does not load AppKit. Measured: `SecItemUpdate` with empty
`kSecValueData` returns `errSecSuccess` but keeps the old data, so `Set`
deletes and adds the item for an empty secret.

## Peers by audit token

`peer` reads `LOCAL_PEERTOKEN` with
`getsockopt` from libSystem (purego, no cgo), after `getsockname` has
shown an `AF_UNIX` socket: `SOL_LOCAL` is 0, which on other sockets is
`IPPROTO_IP`, where option 6 means something else. The token's eight
words are decoded in libbsm's order (auid, euid, egid, ruid, rgid, pid,
asid, pid version). `Running` compares the PID version with
`proc_pidinfo(PROC_PIDUNIQIDENTIFIERINFO)`, whose
`proc_uniqidentifierinfo` (56 bytes, `p_idversion` at offset 32) is not
in the public SDK; a different size is reported as `ErrUnsupported`.
It answers for processes of other users (launchd) and needs no
`task_name_for_pid`, which fails for them. purego reports errno as a
64-bit load of the 32-bit `errno`; only the low half counts.

## Code signatures by audit token

`codesign` looks the guest up with
`SecCodeCopyGuestWithAttributes` and `kSecGuestAttributeAudit`, so the
answer is for the execution the token names; a process that exited
gives OSStatus 100003 (UNIX `ESRCH`), one that exec'd
`errSecCSNoSuchCode`, both `ErrNoProcess`. Validity is
`SecCodeCheckValidity` without a requirement; the kind comes from
requirements evaluated against the chain (`anchor apple` plus
`kSecCodeInfoPlatformIdentifier` for system binaries, the Mac App Store
leaf marker `1.2.840.113635.100.6.1.9`, Apple's Developer ID
requirement, `anchor apple generic`), never from certificate names,
which only feed the description. Measured: 1-2 ms for the lookup, 2-6
ms for the first validity check (Chrome), well under 1 ms for each
requirement after it.

## Touch ID, by hand

`secureenclave`'s manual test
(`MACTRUST_TEST_TOUCHID=1 go test -run Manual -v ./secureenclave`) passed
on macOS 27 with Touch ID: a touch returns the secret, Cancel gives
`ErrCancelled`, and a context that ends closes the dialog
(`context.DeadlineExceeded`). Changing the enrolled fingers is not yet
tried.

That was in appkit. Since the move, `secureenclave` no longer loads AppKit; the manual test has to be
repeated once.
