## Contents

This repository consists of a small example application demonstrating the use
of the libraries API (cameraexample). The Java-bindings to the native ARM
library can be found in the org.mtnwrw.pdqimg subfolder.

## Technical Summary

The main part of the library consists of a compression/decompression algorithm
that is capable of compressing image data with bit-depths of up to 14 bits.
Both, the algorithms and the output format are proprietary (sorry, no JPEG) and
are picked this way in order to achieve maximum speed on the target architecture
as well as flexibility in the input formats, which can range from YUV 420 (P & SP)
to various raw CFA inputs (all four permutations which are supported by the Android
platform).

The emphasis on compression throughput sacrifices compression efficiency, therefore
the output filesize, though within the ballpark range of JPEG, will not necessarily
match that of JPEG (especially on RAW input images, though plain JPEG does not support CFA
images anyway). As with standard JPEG, the compression algorithm used here belongs to
the family of __lossy__ algorithms. This means that after decompressing the image again,
there will be a difference between the original image and the reconstructed image.
The algorithms are chosen such that the perceived difference will only be slightly
noticeable, depending on the chosen output image quality.

In order to achieve high compression throughput this library uses:
 * Multithreading 
 * Optimized ARM/NEON assembler
 * Algorithmically simplicistic coders

for optimum performance. As of now, there is no version for Android/ix86 of this
library, though there might be in the future. As emphasis is currently put on the compression
part, as of now the decoding is not as fast as the encoding, though the algorithm
itself is rather symmetric on compression/decompression throughput.

For convenience purposes, the library also features a simple demosaicing algorithm
in order to convert compressed RAW images into a format that can be displayed
on the device. It also contains a basic DNG exporter, which converts a compressed
image into an uncompressed DNG image that can be exported to other applications
for post-processing.

To the best of my knowledge, the algorithms used in the compression and decompression
are patent-free.

## Performance

So how fast is it ? And what does "real-time" imply ?

A camera sensor connected via MIPI-2 in standard handheld devices can acquire around
250 Megapixels/s (assuming 2-bytes per pixel), which is equivalent to streaming
8-Megapixel images with a framerate of around 33 fps or 4k images at around 30 fps.
The goal of this library is to compress images of that size in about the same framerate
they can be acquired in, at least on a decent CPU.

In order to determine how fast this library can compress, a simple test that compresses
the __same__ image 20 times with timings taken on every run has been used and the
following results have been achieved on an LG Nexus 5 (2013) running a quad-core
Qualcomm Snapdragon 800 CPU at 2.2 GHz (32-bit ARMv7-compatible) using 4 compression
threads:

| Image Quality   | Fastest Run  | Output Size  | Original Size | Image Format      |
| --------------- | ------------ | -----------: | ------------: | ----------------- |
| LOW             | 23.9ms       |  3,748,552   | 16,163,840    | RAW (RGGB) 10-Bit |
| MEDIUM          | 27.3ms       |  5,062,360   | 16,163,840    | RAW (RGGB) 10-Bit |
| HIGH            | 31.3ms       |  6,297,704   | 16,163,840    | RAW (RGGB) 10-Bit |

The input image for testing had the following specifications:
 * RAW 10-bit (RGGB CFA pattern)
 * 3280 x 2460 pixels

As can be seen on the timings above, compression runs at up to 41 fps, which matches the requirements
to be real-time on 30 fps input sources.
