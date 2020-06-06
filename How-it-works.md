# Program structure

- process user input
  - host, port, stream type/alignment, widths, heights, framerate, seconds, hardware device, bitrate, depth units
- init Realsense D400 device (for user input and resulting encoding pipeline)
- init network and VAAPI encoder(s) with NHVE (for user input and encoding pipeline)
- start encoding pipeline loop
- keep (seconds)
   - getting data from D400 device
   - aligning streams if necessary
   - hardware encoding
   - sending through network
- cleanup

# Encoding pipelines

| Pipeline     | D400 formats                      |VAAPI format|  Codec     | Comment |
|--------------|-----------------------------------|------------|------------|-------------------------|
|  color       | RS2_FORMAT_YUYV                   | yuyv422    | H.264/HEVC | Matching format <br> Realsense native |
|  infrared    | RS2_FORMAT_Y8                     | nv12       | H.264/HEVC | Y [infrared encoding details](https://github.com/bmegli/realsense-ir-to-vaapi-h264/wiki/How-it-works#the-encoding) <br> UV plane dummy        |
|  depth       | RS2_FORMAT_Z16                    | p010le     | HEVC Main10| Y [depth encoding details](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/wiki/How-it-works#the-encoding) <br> UV plane dummy |
| infrared textured depth | RS2_FORMAT_Z16 <br> RS2_FORMAT_Y8 | p010le <br> nv12 | HEVC Main10 <br> HEVC Main | See depth above <br> See infrared above |
| color textured depth <br> (aligned to color)| RS2_FORMAT_Z16 <br> RS2_FORMAT_YUYV | p010le <br> yuyv422 | HEVC Main10 <br> HEVC Main | See depth above <br> See color above |
| color textured depth <br> (aligned to depth)| RS2_FORMAT_Z16 <br> RS2_FORMAT_RGBA8 | p010le <br> rgb0 | HEVC Main10 <br> HEVC Main | See depth above <br> [Matching format](https://github.com/bmegli/realsense-network-hardware-video-encoder/issues/15#issuecomment-639036853) |


# Deprecated pipelines

| Pipeline     | D400 formats                      |VAAPI format|  Codec     | Comment |
|--------------|-----------------------------------|------------|------------|-------------------------|
|textured depth| RS2_FORMAT_Z16 <br> RS2_FORMAT_Y8 | p010le     | HEVC Main10| VAAPI native (10 bit) <br> Y [depth encoding details](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/wiki/How-it-works#the-encoding) <br> UV [infrared encoding details](https://github.com/bmegli/realsense-network-hardware-video-encoder/wiki/Infrared-encoding-in-P010LE-UV-plane)    |

This pipeline was replaced with a newer one.
You may still try it out with previous releases:
- [RNHVE](https://github.com/bmegli/realsense-network-hardware-video-encoder/releases/tag/hardware-accelerated-infrared-textured-point-cloud-streaming) hardware-accelerated-infrared-textured-point-cloud-streaming
- [UNHVD](https://github.com/bmegli/unity-network-hardware-video-decoder/releases/tag/hardware-accelerated-infrared-textured-point-cloud-streaming) hardware-accelerated-infrared-textured-point-cloud-streaming

