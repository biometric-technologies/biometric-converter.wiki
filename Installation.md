Build / Installation
------------

## Prerequisites

* [Git](https://git-scm.com/downloads)
* [Cmake 3.10.2+](https://cmake.org/install/)
* [GCC 8+](https://gcc.gnu.org/install/)
* [JDK 11*](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html) optional, required for WS
* [Docker*](https://docs.docker.com/engine/install/) optional

## Install dependencies

### NBIS

1. Clone [repository](https://github.com/biometric-technologies/nist-biometric-image-software-nbis.git)   
   `git clone https://github.com/biometric-technologies/nist-biometric-image-software-nbis`
2. Follow commands to install:

```bash
./setup.sh <INSTALLATION DIR> --without-X11 [--32 | --64]  
make config
make it
make install LIBNBIS=no
```  

### BIOMDI

1. Clone [repository](https://github.com/usnistgov/biomdi.git)   
   `git clone https://github.com/usnistgov/biomdi.git`
2. Edit `common/common.mk` if you want to install to custom location
3. Follow commands to install:

```bash
make  
make install
```

## Build and install convert library with CLI

1. Modify `CMakeLists.txt`, set path to dependencies libraries and installation directory

2. Run commands to install:

```bash
mkdir build
cd build
cmake ..
make install 
```

## Build Web Service

1. Run commands to install:

```bash
cd web-service
./gradlew clean build
```

## Build Example

1. Modify `example/CMakeLists.txt`, set path to dependencies libraries and installation directory
2. Run commands to install:

```bash
mkdir build
cd build
cmake ..
make
```
