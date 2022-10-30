C Library Usage
---------------------------------------------

## Setup

1. Add library to the project, include directory with a library header and link library files.

```cmake
include_directories(/usr/local/lib/include)
link_directories(/usr/local/lib)

find_library(converter REQUIRED)

target_link_libraries(<your target> PUBLIC converter)
```

2. Import header `#include <converter.h>`
3. Use library methods

## Methods overview

### Convert image to fingerprint minutiae format

```C
img2fmr(unsigned char *, int , char *, unsigned char **, int *)
```

| Param         | Description                                |
|---------------|--------------------------------------------|
| input_data    | image data want to convert from            |
| input_length  | image data length you want to convert from |
| output_type   | output file type format (minutiae)         |
| output_data   | output data                                |
| output_length | output data length                         |

### Convert fingerprint minutiae to fingerprint minutiae

```C
fmr2fmr(unsigned char *, int , unsigned char **, int *, char *, char *)
```

| Param         | Description                               |
|---------------|-------------------------------------------|
| input_data    | file data want to convert from            |
| input_length  | file data length you want to convert from |
| output_data   | output data                               |
| output_length | output data length                        |
| input_type    | input file type format (minutiae)         |
| output_type   | output file type format (minutiae)        |

### Convert fingerprint minutiae to ISO(Card/Compact Card)

```C
int fmr2fmr_iso_card(unsigned char *, int , unsigned char **, int *,char *, char *, int , int )
```

| Param         | Description                                         |
|---------------|-----------------------------------------------------|
| input_data    | file data want to convert from                      |
| input_length  | file data length you want to convert from           |
| output_data   | output data                                         |
| output_length | output data length                                  |
| input_type    | input file type format (minutiae)                   |
| output_type   | output file type format (minutiae, ISOC/ISOCC only) |
| x resolution  | image resolution x                                  |
| y resolution  | image resolution y                                  |

Check `example` dir for a usage sample.
