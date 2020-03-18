## Overview

Hardware dependencies are introduced through [HVE](https://github.com/bmegli/hardware-video-encoder) library.
HVE currently supports [VAAPI](https://en.wikipedia.org/wiki/Video_Acceleration_API) hardware acceleration.

See [FFmpeg HWAccelIntro](https://trac.ffmpeg.org/wiki/HWAccelIntro) for acceleration technologies supported by hardware overview.

For Intel support by generation see [FFmpeg QuickSync](https://trac.ffmpeg.org/wiki/Hardware/QuickSync).

For AMD support see [FFmpeg AMD/Mesa](https://trac.ffmpeg.org/wiki/Hardware/VAAPI).

From my experience it is possible to get NVIDIA decoding through VAAPI but not encoding. This works either through VDPAU/VAAPI bridge or directly.

Support for RNHVE [encoding pipelines](https://github.com/bmegli/realsense-network-hardware-video-encoder/wiki/How-it-works#encoding-pipelines) may depend on:
- hardware
- OS level support
   - drivers (like intel-vaapi-driver, libva-mesa-driver)
   - libraries (like libva, libmfx)
- FFmpeg (version, how it was compiled)

The situation is quite complex, under investigation [now](https://github.com/bmegli/hardware-video-encoder/issues/21).

## Infrared

This is the most common scenario with NV12 pixel format. With H.264 it should work almost everywhere (only Intel KabyLake tested). On Intel HEVC is supported since Skylake.

## Color

Implementation needs yuyv422 pixel format support (4:2:2 chroma sampling).

It works on Ubuntu 18.04 with KabyLake.\
Problems were experienced in Ubuntu 16.04 with default system configuration (probably drivers/libraries/FFmpeg version).

## Depth/textured depth

Implementation needs HEVC Main10 (10 bit per channel) with [P010LE pixel](https://github.com/bmegli/hardware-video-encoder/issues/18#issuecomment-569501602) format support.

For this project you are interested in Encoding.\
Decoding for reference (you may need it at receiving end).

|                     | Intel           | AMD        | Nvidia                 | 
|---------------------|-----------------|------------|------------------------|
| Decoding            | >= Apollo Lake  |  GCN4      |      ?                 |
| Encoding            | >= Kaby Lake    |  ?         |      ?                 |
| Technology          |  VAAPI          |  VAAPI     |      ?                 |
| Tested              |  yes            |  no        |    no                  |

For HEVC Main10 encoding support on Intel KabyLake you need at least [intel-vaapi-driver 1.7.3](https://github.com/intel/intel-vaapi-driver/blob/master/NEWS):
- not satisfied on Ubuntu 16.04 (1.7.0)
- satisfied on Ubuntu 18.04 (2.1.0)

You may check support with `vainfo`:

```bash
vainfo
# alternatively with multiple cards
#vainfo --display drm --device /dev/dri/renderD128
#vainfo --display drm --device /dev/dri/renderD129
...
```

What you have to look for is:
```bash
VAProfileHEVCMain10             :	VAEntrypointEncSlice
```
