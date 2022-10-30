Web Service
--------------------
Web service accepts and respond in JSON format, files should be transferred in base64 encoding.

## Run locally

1. Follow instruction from [Installation Page](Installation.md)

2. Clean project

```shell
cd web-service
./gradlew clean
```

3. Start Web Service

```shell
./gradlew bootRun
```

## Run docker image from docker hub

1. Pull image

```shell
docker pull biometrictechnologies/biometric-converter
```

2. Start Web Service

```shell
docker run -it -p 8080:8080 biometrictechnologies/biometric-converter
```

## Convert single file

### Request

`POST /convert`

    curl --location --request POST 'http://localhost:8080/convert' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "input": "...",
    "inputType": "WSQ"
    "outputType": "ANSI"
    }'

| Param      | Description                                            |
|------------|--------------------------------------------------------|
| input      | image data in BASE64 encoding you want to convert from |
| inputType  | input file type format (image or minutiae)             |
| outputType | output file type format (minutiae)                     |
| imageResX  | image x resolution for ISO Card format (optional)      |
| imageResY  | image y resolution for ISO Card format (optional)      |

### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2022 04:00:00 GMT+2
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {
        "output": "..."
    }

| Param  | Description                |
|--------|----------------------------|
| output | BASE64 encoded output data |

## Convert batch

Convert multiple files, response array is not in the same order as requested. Use `id` field to map your files.

### Request

`POST /convert-batch`

    curl --location --request POST 'http://localhost:8080/convert' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "data": [...]
    }'

| Param | Description                |
|-------|----------------------------|
| data  | Array of files to convert  |

File to convert

| Param      | Description                                            |
|------------|--------------------------------------------------------|
| id         | id of the requested image                              |
| input      | image data in BASE64 encoding you want to convert from |
| inputType  | input file type format (image or minutiae)             |
| outputType | output file type format (minutiae)                     |
| imageResX  | image x resolution for ISO Card format (optional)      |
| imageResY  | image y resolution for ISO Card format (optional)      |

### Response

    HTTP/1.1 200 OK
    Date: Thu, 24 Feb 2022 04:00:00 GMT+2
    Status: 200 OK
    Connection: close
    Content-Type: application/json
    Content-Length: 2

    {
        "data": [...]
    }

| Param | Description              |
|-------|--------------------------|
| data  | Array of converted files |

Converted file

| Param  | Description                 |
|--------|-----------------------------|
| id     | id of the requested image   |
| output | BASE64 encoded output data  |
