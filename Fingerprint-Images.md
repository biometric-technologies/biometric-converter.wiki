# About

Biometric fingerprint images are captured manually rolling them or using fingerprint scanners connected to computer or
mobile phone.

Image compression technologies can be broadly defined as being either lossless and lossy. Lossless
formats compress data without losing information. Lossy formats compress data even further with some degree of
information loss, which helps to keep the data footprint smaller, losing some recognition quality. Selection of a
compression format intends a trade off between amount of stored data and system reliability.

# Overview of supported formats

| Abbreviation | Explanation                      |
|--------------|----------------------------------|
| WSQ          | Wavelet Scalar Quantization      |
| PNG          | Portable Network Graphics        |
| JPEG         | Joint Photographic Experts Group |

### WSQ

**WSQ** is a compression algorithm used for grayscale fingerprint images. It is based on wavelet theory and has become a
standard for the replacement and storage of fingerprint images. WSQ was developed by the Federal Bureau of
Investigation (FBI) for the compression of 500 dpi fingerprint images. This compression method is chosen over standard
compression methods like JPEG because at the same compression ratios WSQ doesn't present the "blocking artifacts" and
failure of fine-scale features that are not suitable for identification in financial environments and criminal justice.

### PNG

**PNG**is a raster-graphics file format that supports lossless data compression. Lossless compression is a type of image
compression algorithm that allows the original data to be perfectly reconstructed from the compressed data. Typical
image file formats of lossless compression is PNG. It produces images with better quality and bigger size than JPEG.

### IHead

NIST **IHead** format (sometimes called IHDR) is a raster graphics format associated with some image databases published
by
NIST (National Institute of Standards and Technology). The IHead format is not a not particularly complex and is
adequately documented. But it is still confusing, because every NIST database uses a different variant of it, and
because everything associated with these databases seems to have multiple names. The image may be uncompressed, or use
one of many compression algorithms. Compression code 0 means uncompressed, 2 is CCITT Group 4, and 6 is modified
Lossless JPEG.

### JPEG-related

#### JPEG 2000

**JPEG 2000** (JP2) was created by the Joint Photographic Experts Group in 2000 with the purpose of superseding their
original discrete cosine transform based JPEG standard (created in 1992) with a newly designed, wavelet based method.
There is a modest increase in compression performance of JPEG 2000 compared to JPEG.

#### JPEG

**JPEG** is a commonly used method of lossy compression for digital images, particularly for those images produced by
digital photography. The term "JPEG" is an acronym for the Joint Photographic Experts Group, which developed the format.
The JPEG compression technique has some benefits such as simplicity, universality and availability. However, it offers
poor performance at low bit-rates.

#### JPEGL

Lossless JPEG compression.

#### JPEGB

Lossy Baseline JPEG compression.



