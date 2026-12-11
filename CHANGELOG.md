# Fork changelog

## Unreleased

- Windows client: named-pipe IPC, attended terminal streaming, resize tracking,
  and Windows process lifecycle handling. Automatic daemon streamer launch and
  zombie healing on Windows are not supported by this update.
- Windows SSH host: use the exec relay and configured remote executable rather
  than SSH multiplexing; see [Windows support](WINDOWS_PORT.md).
