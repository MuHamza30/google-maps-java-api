# Street View API

```java
StreetViewAPIController streetViewAPIController = client.getStreetViewAPIController();
```

## Class Name

`StreetViewAPIController`

## Methods

* [Street View](../../doc/controllers/street-view-api.md#street-view)
* [Street View Metadata](../../doc/controllers/street-view-api.md#street-view-metadata)


# Street View

The Street View Static API lets you embed a static (non-interactive) Street View panorama or thumbnail into your web page, without the use of JavaScript. The viewport is defined with URL parameters sent through a standard HTTP request, and is returned as a static image.

```java
CompletableFuture<String> streetViewAsync(
    final String size,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `size` | `String` | Query, Required | (Required) Specifies the output size of the image in pixels. Size is specified as `{width}x{height}` - for example, `size=600x400` returns an image 600 pixels wide, and 400 high. |
| `accept` | `String` | Header, Required | - |

## Server

`Server.SERVER_3`

## Response Type

`String`

## Example Usage

```java
String size = "<string>";
String accept = "image/*";

streetViewAPIController.streetViewAsync(size, accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response

```
"sint cillum"
```


# Street View Metadata

The Street View Static API metadata requests provide data about Street View panoramas. Using the metadata, you can find out if a Street View image is available at a given location, as well as getting programmatic access to the latitude and longitude, the panorama ID, the date the photo was taken, and the copyright information for the image. Accessing this metadata allows you to customize error behavior in your application.

```java
CompletableFuture<M200OK44> streetViewMetadataAsync(
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accept` | `String` | Header, Required | - |

## Server

`Server.SERVER_3`

## Response Type

[`M200OK44`](../../doc/models/m200-ok44.md)

## Example Usage

```java
String accept = "application/json";

streetViewAPIController.streetViewMetadataAsync(accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "copyright": "© Google",
  "date": "2014-04",
  "location": {
    "lat": 46.41434210086409,
    "lng": 10.01400595356193
  },
  "pano_id": "vPnURflnc8AZu5NMLYRddw",
  "status": "OK"
}
```

