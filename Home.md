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
the output file-size, though within the ballpark range of JPEG, will not necessarily
match that of JPEG (especially on RAW input images, though plain JPEG does not support CFA
images anyway). As with standard JPEG, the compression algorithm used here belongs to
the family of _lossy_ algorithms. This means that after decompressing the image again,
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

Most camera sensors connected via MIPI/CSI-2 in standard handheld devices can acquire around
250 Megapixels/s, which is equivalent to streaming
8-Megapixel images with a frame-rate of around 33 fps or 4k images at around 30 fps.
The new MIPI/CSI-2 v1.3 specification - using a different PHY that embeds the clock in the signal -
technically allows for bandwidths of up to 5.7 Gbps per lane, which accumulates
to 22.8 Gbps on a 4-lane system, therefore being able to stream 4k RAW images with 12 bits
of depth at a blazing 230 fps. But do not expect to have this kind of power in your phone anytime
soon.

The goal of this library is to compress images in about the same frame-rate
they can be acquired in on current mobile camera hardware, at least on a decent CPU.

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


and looks like this:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/raw_reference_s.png]]

As can be seen on the timings in the table above, compression runs at up to 41 fps, which matches the requirements to be real-time on 30 fps input sources. It should be noted that this benchmark was acquired
by using a command-line executable on a rooted phone, therefore bypassing the Java layer and the camera was not actively acquiring data at the same time. 

## Image Quality

The compression algorithm used in this library is lossy and therefore the image quality will be degraded,
depending on the selected target image quality, where lower quality is associated with smaller output
files. The above test image was used again to compress it down using different quality settings. In
order to assess the signal quality, the Peak-Signal-to-Noise-Ratio (PSNR) of the decompressed
images were computed with respect to the (uncompressed) original. It should be noted that both,
the original and the decompressed images in this test were RAW images whereas the PSNR was computed on __demosaiced__ images that were also truncated to 8 bits per pixel (the original data has a depth of 10 bits and dcraw was used for demosaicing). This unorthodox baseline for comparison was used in order to be able to draw a
comparison between JPEG and this implementation. The former not being able to process RAW images.

| Image Quality   | PSNR (dB)   | Output Size  | Original Size | Image Format      |
| --------------- | ----------- | -----------: | ------------: | ----------------- |
| LOW             | 32.73       |  3,748,552   | 16,163,840    | RAW (RGGB) 10-Bit |
| MEDIUM          | 35.67       |  5,062,360   | 16,163,840    | RAW (RGGB) 10-Bit |
| HIGH            | 39.69       |  6,297,704   | 16,163,840    | RAW (RGGB) 10-Bit |

Here is how the output for the low-quality image looks like (note to mobile-phone users:
sorry for the huge datasets):

[[https://github.com/mtnwrw/pdqimage/blob/master/images/raw_low_s.png]]

..and the same for medium quality:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/raw_medium_s.png]]

...and finally for high quality:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/raw_high_s.png]]

### Comparison to JPEG

So how are we standing in relation to JPEG ?

First of all, standard JPEG was not specified for compressing raw images and images with
larger bit-depths (OK, JPEG 9.1 can compress 12 bits now). So the comparison between the
Bayer/raw image compressor and JPEG lags a bit behind. Nevertheless, the _demosaiced_ reference
image (truncated to 8 bits) underwent compression using JPEG with different quality factors.
Please note that the JPEG files only store 8-bits per element, therefore 2 bits per element
are already "lost" from the original raw image. Without further ado, here are the results:

| Image Quality   | PSNR (dB)   | Output Size  |
| --------------- | ----------- | -----------: |
| 80              | 33.35       |  1,509,596   |
| 90              | 37.07       |  3,199,063   |
| 95              | 39.46       |  4,858,581   |


And here are the output images, first for quality 80:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/raw_jpeg_80.jpg]]


...quality 90:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/raw_jpeg_90.jpg]]


...and quality 95:
[[https://github.com/mtnwrw/pdqimage/blob/master/images/raw_jpeg_95.jpg]]


### Compression Artifacts

Another concern when using lossy image compression algorithms are _compression artifacts_ . These artifacts
usually originate from the underlying mathematical transform in conjunction with coefficient quantization
and also from computation-block boundaries that are often found in image compression schemes. For example,
JPEG uses so-called macroblocks of sizes 16x16 (Y) and 8x8 (CrCb) as computation-block for the transform.
As each block is processed separately and without overlap, the boundaries at blocks often do not match
due to coefficient truncation and the associated imperfect reconstruction.

Of course the algorithm implemented in this library also suffers from these artifacts. However as it does
not make use of small-block DCT (or other transforms directly related to the DFT), it actually does not
suffer too much from it. However it has other drawbacks, like a strong low-pass
characteristic that might be visually displeasing in areas where detail is required.

In order to illustrate how artifacts look like, consider a part of the test image (highlighted in red):

[[https://github.com/mtnwrw/pdqimage/blob/master/images/zoom1_reference.png]]

Zooming-in on the area marked in red, which contains a couple of high-frequency details, this is how the uncompressed original looks like:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/zoomwin1_reference.png]]

Now compare that to JPEG, compressed with quality 80:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/zoomwin1_jpeg80.png]]

So-called "ringing artifacts" which originate from truncation errors and partly also
from blocking-artifacts are quite apparent, especially around the twigs.

Finally, this is how the LOW quality image with the algorithm in this repository looks like:

[[https://github.com/mtnwrw/pdqimage/blob/master/images/zoomwin1_low.png]]

### YUV Data

See [here](Performance-on-8-Bit-YUV-Data) for results of the evaluation for YUV420 images.

### Conclusion

As far as one can make assumptions and draw conclusions from only one test-case (answer: no, one can not),
it can be estimated that the image quality is comparable to that of JPEG and the file-sizes are "slightly" larger than JPEG (though the compressed files in this comparison actually have 2 bits per pixel information gain on  JPEG which was factored out for the PSNR comparison).

## Future Work

Currently, the decompression part is completely unoptimized and therefore decompression takes significantly
longer than compression. The employed algorithms are quite symmetric from a computational point of view,
thus an equally intensive optimization at this point should also yield real-time performance on decompression. Furthermore, an additional post-processing after decompression, which has not been implemented yet, can be used to further enhance the PSNR, especially at block boundaries.

As this library also contains some Bayer/raw processing code for demosaicing, (mildly) optimizing that part is
next on the list.
