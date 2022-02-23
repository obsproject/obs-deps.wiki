The following is a list of changes/patches applied to aom as part of obs-deps.

# 0001-force-threading-shim-usage

Forces the usage of the pthread shim implemented in aom by disabling CMake's `Threads` finder when the MINGW32-w64 toolchain is used (Windows only).