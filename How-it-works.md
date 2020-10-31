# Program structure

- process user input
  - host, port, stream type/alignment, widths, heights, framerate, seconds, hardware device, bitrate, depth units
- init Realsense device (for user input and resulting encoding pipeline)
- init network and VAAPI encoder(s) with NHVE (for user input and encoding pipeline)
- start encoding pipeline loop
- keep (seconds)
   - getting data from D400/L515 device
   - aligning streams if necessary
   - post-processing depth if necessary
   - hardware encoding
   - sending through network
- cleanup

# Encoding pipelines

| Pipeline     | Post <br> processing | D400 <br> format |VAAPI <br> format|  Codec     | Comment |
|--------------|----------------|----------------|-----------------|------------|-------------------------|
|  color       |  | YUYV | yuyv422    | H.264/HEVC | Matching format <br> Realsense native |
|  infrared    |  | Y8   | nv12       | H.264/HEVC | Y [infrared encoding](https://github.com/bmegli/realsense-ir-to-vaapi-h264/wiki/How-it-works#the-encoding) <br> UV plane dummy        |
|  infrared-rgb    |  | UYVY   | uyvy422       | H.264/HEVC | [Matching format](https://github.com/bmegli/realsense-network-hardware-video-encoder/issues/26#issuecomment-718940884)        |
|  depth       |  | Z16  | p010le     | HEVC Main10| Y [depth encoding](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/wiki/How-it-works#the-encoding) <br> UV plane dummy |
| depth + infrared |  |Z16 <br> Y8 | p010le <br> nv12 | HEVC Main10 <br> HEVC Main | See depth above <br> See infrared above |
| depth + infrared rgb |  |Z16 <br> UYVY | p010le <br> uyvy422 | HEVC Main10 <br> HEVC Main | See depth above <br> See infrared-rgb above |
| depth + color <br> color aligned | alignment | Z16 <br> YUYV | p010le <br> yuyv422 | HEVC Main10 <br> HEVC Main | See depth above <br> See color above |
| depth + color <br> depth aligned| alignment | Z16 <br> RGBA8 | p010le <br> rgb0 | HEVC Main10 <br> HEVC Main | See depth above <br> [Matching format](https://github.com/bmegli/realsense-network-hardware-video-encoder/issues/15#issuecomment-639036853) |

D415 and D455 have color IR imagers suitable for infrared rgb streaming.

For L515 all depth pipelines perform additional post-processing to simulate depth units and depth clamping.

# Deprecated pipelines

| Pipeline     | Post <br> processing | D400 <br> format                      |VAAPI <br> format|  Codec     | Comment |
|--------------|-------------|----------------------|------------|------------|-------------------------|
| depth + infrared |    | Z16 <br> Y8 | p010le     | HEVC Main10| Y [depth encoding](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/wiki/How-it-works#the-encoding) <br> UV [infrared encoding](https://github.com/bmegli/realsense-network-hardware-video-encoder/wiki/Infrared-encoding-in-P010LE-UV-plane)    |

This pipeline was replaced with a newer one.
You may still try it out with previous releases:
- [RNHVE](https://github.com/bmegli/realsense-network-hardware-video-encoder/releases/tag/hardware-accelerated-infrared-textured-point-cloud-streaming) hardware-accelerated-infrared-textured-point-cloud-streaming
- [UNHVD](https://github.com/bmegli/unity-network-hardware-video-decoder/releases/tag/hardware-accelerated-infrared-textured-point-cloud-streaming) hardware-accelerated-infrared-textured-point-cloud-streaming

