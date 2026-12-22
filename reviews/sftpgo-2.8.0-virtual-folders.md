# Bounded review: SFTPGo 2.8.0 virtual-folder sub-paths

**Outcome:** closed without a vulnerability report. This was a source review of one new feature, not a whole-product audit or a runtime exploit test.

SFTPGo 2.8.0 introduced sub-path virtual-folder mounts. I checked whether a user-supplied file path could escape a mount, reach a sibling directory, or cause an unusable mount to fall back to the user's root filesystem. The review followed virtual-path selection, sub-path validation, filesystem re-rooting, and the local mount anchor.

The [user path selector](https://github.com/drakkan/sftpgo/blob/v2.8.0/internal/dataprovider/user.go#L667-L752) returns an error for a matching mount it cannot serve. The [mount validation](https://github.com/drakkan/sftpgo/blob/v2.8.0/internal/dataprovider/dataprovider.go#L2886-L2984) requires a canonical sub-path, and the [folder re-rooting code](https://github.com/drakkan/sftpgo/blob/v2.8.0/internal/vfs/folder.go#L155-L198) carries the selected mount into a filesystem instance. The repository also contains SFTP tests for symlinks that point to a sibling or outside the configured prefix.

I did not find a lower-trust path that crosses the mount boundary in this review. Because I did not run the service against a crafted SFTP client, this conclusion is limited to the inspected source paths. The release also includes related path hardening, so a generic mount-bypass claim would have high duplicate risk without new runtime evidence.

This is an example of a lead I closed before reporting: a source pattern alone is not a vulnerability without a reachable boundary crossing and a demonstrated impact.
