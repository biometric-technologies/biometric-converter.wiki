CLI Usage
---------------------------------------------

Convert file.

```bash
convert -i <input_file> -ti <input_type> -o <output_file> -to <output_type>
```

| Param       | Description                                |
|-------------|--------------------------------------------|
| input_file  | path to file you want convert from         |
| input_type  | input file type format (image or minutiae) |
| output_file | path to file you want convert to           |
| output_type | output file type format (minutiae)         |

You can also use docker image from [Docker Hub](https://hub.docker.com/r/biometrictechnologies/biometric-converter-cli)
to use CLI without building/installing software.

1. Pull image

```shell
docker pull biometrictechnologies/biometric-converter-cli
```

2. Use CLI

```shell
docker run -i --rm -v ./work:/opt/work biometrictechnologies/biometric-converter-cli convert -i <input_file> -ti <input_type> -o <output_file> -to <output_type>
```

### Demo

[![Demo CLI Tool](https://j.gifs.com/jYkBkz.gif)](https://www.youtube.com/watch?v=Ke1P1PfEm30)
