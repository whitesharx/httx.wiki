## Easily get Content-Length of request

```csharp
var contentLength = new Length(url);
```

## How to get only status code of request

```csharp
// When you add Code() decorator to any request, it will 
// return only HTTP response code as result
var request = new As<int>(new Get(new Code(new Text(url))));
```

## Hooks and how to get access to raw request and response

```csharp
var callbacks = new Callback<UnityWebRequest> {
    OnBeforeRequestSent = requestBeforeSent => {
      // Here your have access to ready to fire raw request
    },
    OnResponseReceived = requestAfterReceived => {
      // Here your have access to raw response that arrived
    }
};

var request = new As<string>(new Get(new Hook<UnityWebRequest>(new Text(url), callbacks)));
```

## How to load content from StreamingAssets folder

```csharp
// Httx internally supports assets:// prefix. Just compose URL starting
// with this prefix and path to file you want to load. For example, let's load
// a file that places at StreamingAssets/tests/content.json.
var url = "assets://tests/content.json"
var model = await new As<JsonResponseModel>(new Get(new Json(url)));
```

## Basic example for ETag/If-None-Match strategy

```csharp
```


## Custom mapper, NewtonsoftJson mapper