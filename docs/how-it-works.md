# How Kitty Finder works

Kitty Finder is a SwiftUI/AppKit menu bar app that runs a bundled copy of
[rclone](https://rclone.org) for each account:

- `rclone nfsmount` serves the drive to Finder through macOS's built-in NFS
  client.
- `--vfs-cache-mode full` downloads only the parts of files that are read,
  keeps edits on disk until they've uploaded, and evicts least-recently-used
  copies above your limit.
- `-o locallocks` is required: rclone's NFS server has no lock manager, and
  without local locking macOS can't store extended attributes, so Finder
  copies fail with "Operation not permitted".
- Five patches to rclone live in `patches/rclone/`:
  - **0001** adds `--nfs-apple-meta-dir`, which keeps macOS `._*` and
    `.DS_Store` files on the Mac instead of uploading them next to every file
    in Drive.
  - **0002** fixes a race where deleting or renaming a file while its upload
    was being cancelled left a ghost copy on Google Drive.
  - **0003** adds pinned folders and an offline mode to rclone's VFS cache
    (`vfs/pin`, `vfs/offline`): pinned files are never cleared and don't count
    toward the space limit, and while offline, reads of files that aren't
    downloaded fail at once and folders are listed from the cache.
  - **0004** saves Google Drive's root folder ID in the config, so a drive can
    start with no internet connection.
  - **0005** adds `--vfs-pin`, so offline folders are pinned before rclone's
    first cache clean-up at startup.
- Google Drive settings (upload chunk size, request pacing, Google Docs) are
  stored in each drive's section of `rclone.conf`, not passed as `--drive-*`
  flags. With flags, rclone adds a hash of them to the drive's name, and its
  cache folder is named after that, so any change would start a new, empty
  cache and leave the old one behind.
- Settings are measured, not guessed: `spike/bench.py` benchmarks a real
  drive (results in `spike/bench-*.json`). Compared with rclone's defaults,
  uploading many files is 2.2× faster, folders open instantly once listed,
  changes made elsewhere appear in about 35 s, and Finder↔drive transfers are
  up to 7× faster.
