### Introduction
This page describes an uploading parameters wrapped in the **UploadParameters** class.
## Builder
You must use the `UploadParameters.Builder` to build a new parameters.

It is default structurized java builder with `build()` method which returns a configured `UploadParameters` instance:
```java
UploadParameters params = new UploadParameters.Builder()
        .build();
```

To modify required and optional parameters you can use next builder methods:
* `.apiKey("YOUR API KEY")` - **[REQUIRED]** Specifies the API key parameter.
* `.imageBase64("BASE64 ENCODED IMAGE")` - **[REQUIRED]** Specifies the image parameter encoded in *base64*.

