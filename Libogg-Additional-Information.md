The following is a list of changes/patches applied to libogg as part of obs-deps.

# 0001-fix-library-output-name

Ensures that the library created by the build process is actually called `libogg` even when cross-compiling for Windows to ensure other dependencies' expectations are met (Windows only).