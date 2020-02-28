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

# Decoding

The left D435 imager is already aligned with depth data (no CPU expansive alignment process needed).

After decoding the data to P010LE format for UV plane:
- the stride will be at least 2*width size (16 bit P010LE data)
- the height is half the size of Y

This means that we have 2 rows of infrared data in every logical row of UV plane data.

If we didn't have every second value in UV plane missing (the 4:2:2 like sampling resulting from 10 bit encoding) the mapping would be:

``` C
//depth->colors as UV plane of HEVC Main10 P010LE
int r; //the row in HEVC Main10 P010LE decoded data
int c;//the column in HEVC Main10 P010LE decoded data
int stride; //stride in bytes of HEVC Main10 P010LE decoded data, at least 2*width
//two rows of infrared colors encoded in every row of data
pc->colors[points] = depth->colors[r/2 * depth->stride + (r % 2) * depth->width + c];
```

Additionally every even value is missing. To take the right infrared value for missing values:

``` C
//offset the above index by +1 in case of even column
pc->colors[points] = depth->colors[r/2 * depth->stride + (r % 2) * depth->width  + c + 1 - c % 2];
```
