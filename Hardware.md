## Overview

Hardware dependencies are introduced through [HVE](https://github.com/bmegli/hardware-video-encoder) library.
HVE currently supports [VAAPI](https://en.wikipedia.org/wiki/Video_Acceleration_API) hardware acceleration.

VAAPI encoding hardware acceleration is supported by:
- Intel
- AMD

NVIDIA situation is complex (depends on hardware and nouveau/proprietriary).  From my experience it is possible to get working decoding and not possible to get working encoding through VAAPI.

Support for [encoding pipelines](https://github.com/bmegli/realsense-network-hardware-video-encoder/wiki/How-it-works#encoding-pipelines) depends on:
- hardware
- OS level support
   - drivers (like intel-vaapi-driver, libva-mesa-driver)
   - libraries (like libva)
- FFmpeg (version, how it was compiled)

## Video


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
