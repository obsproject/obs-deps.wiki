# Important Note

When trying to use the FFmpeg build scripts within a Windows Subsystem for Linux (WSL) environment, please ensure that the `obs-deps` git checkout was done **within the WSL environment**.

The zsh-based scripts expect a normal Unix-based file system (with symlink functionality) - as Windows/NTFS does not have file system support for a similar kind of symbolic link, the aliased script for building FFmpeg will not resolve correctly.