# Encoding

The Y luminance plane, which is ideal for encoding infrared, is already taken by depth map.

[P010LE](https://github.com/bmegli/hardware-video-encoder/issues/18#issuecomment-569501602) chroma UV plane is used for encoding infrared greyscale data.

The UV plane is:
- half the size of Y (H/2 height and same stride as Y)
- with P010LE this means 16 bits for each color value of which only 10 MSBs are used

The P010LE UV plane size exactly matches D435 infrared greyscale data size with RS2_FORMAT_Y8 format.

For Realsense the stride of infrared matches its width which makes possible to:
- directly map infrared data to UV plane data
- at the cost of losing every second value (P010LE 16 bits of which only 10 MSBs are used)

The 2 excess LSB bits should not affect the encoding too much (LSB) and may be ignored after decoding.

This is somewhat like 4:2:2 [chroma sampling](https://en.wikipedia.org/wiki/Chroma_subsampling#4:2:2) (if you consider IR "to be" the UV chroma).