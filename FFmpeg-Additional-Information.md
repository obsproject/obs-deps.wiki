The following is a list of changes/patches applied to FFmpeg as part of obs-deps.

# 0001-FFmpeg-9010

Fixes a regression with HLS streams tracked as [FFmpeg issue 9010](https://trac.ffmpeg.org/ticket/9010).

# 0002-FFmpeg-4.4.1-OBS

Includes a fix for FLV as well as an increased quality/speed ratio modifier for aom (increased to 10 from 8) to allow improved encoding performance at slightly reduced quality.

# 0003-FFmpeg-4.4.1-libaomenc

TBC

# 0004-FFmpeg-4.4.1-librist

This patch includes several recent fixes for librist which haven't been backported to FFmpeg 4.4.1.