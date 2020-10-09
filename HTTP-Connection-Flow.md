### HTTP Connection Flow

When Connection with Client is established via HTTP/2:

1. All HTTP/2 stream are first checked for `Content-Encoding` by `HTTP2ContentDecompressor`. If HTTP/2 Headers contains `Content-Encoding` and the `Content-Encoding` is supported by `HTTP2ContentDecompressor` then we'll decompress all HTTP/2 Data Frames and remove `Content-Encoding` header. If HTTP/2 Headers does not contain `Content-Encoding` or `Content-Encoding` is not supported, we'll simply pass all HTTP/2 frames to `InboundHttp2ToHttpObjectAdapter`.

2. Once HTTP/2 frames arrive at `InboundHttp2ToHttpObjectAdapter`, we check HTTP/2 Headers. If they have `endOfStream` flag set to true when we will create `FullHttpRequest` else we will `HttpRequest` and set `Transfer-Encoding=CHUNKED` and pass it down to `UpstreamHandler`. In case of `HttpRequest`, we'll read all HTTP/2 Data Frames and convert it to `DefaultHttp2TranslatedHttpContent`. Once HTTP/2 Data sets `endOfStream` flag to true then we will convert it to `DefaultHttp2TranslatedHttpContent` followed by `DefaultHttp2TranslatedLastHttpContent`.

3. Once `HttpRequest` arrives at `UpstreamHandler`, it selects a backend. If no backend is available, HTTP ERROR 502 (BAD GATEWAY) is returned. If Backend is available, we'll establish a connection with Backend is not done already. Then we'll check if the Client is connected over HTTP/2, if yes then we'll check if the request contains `Accept-Encoding` headers, if yes then we'll map the Stream-ID (`x-http2-stream-id`) and `Accept-Encoding` values and remove the `Accept-Encoding` header. Then we'll add our `Accept-Encoding` headers and send requests ahead for processing.

4. If Connection with Client is established over HTTP/2 and Connection with Backend is established over HTTP/1.1 then we'll use `HTTPTranslationAdapter` to properly enable HTTP/2 and HTTP/1.1 Translation. If Connection with Client is established over HTTP/1.1 and Connection with Backend is established over HTTP/2 then we'll use `HTTPTranslationAdapter` to properly enable HTTP/1.1 and HTTP/2 Translation.

5. The request then reaches `HttpToHttp2ConnectionHandler` where we convert `HttpRequest` or `HttpContent` to HTTP/2 frames.

6. Then the request reaches `HTTP2ContentCompressor` and we check if the HTTP/2 Header frame contains `Content-Encoding`. If `Content-Encoding` is present and is supported by `HTTP2ContentCompressor` then we'll compress HTTP/2 Data Frames and send it to Backend.

7. Once we receive a response back from Backend, it'll be checked for `Content-Encoding` by `HTTP2ContentDecompressor`. If HTTP/2 Headers contains `Content-Encoding` and the `Content-Encoding` is supported by `HTTP2ContentDecompressor` then we'll decompress all HTTP/2 Data Frames and remove the `Content-Encoding` header. If HTTP/2 Headers does not contain `Content-Encoding` or `Content-Encoding` is not supported, we'll simply pass all HTTP/2 frames to `InboundHttp2ToHttpObjectAdapter`.

8. Once HTTP/2 frames arrive at `InboundHttp2ToHttpObjectAdapter`, we check HTTP/2 Headers. If they have `endOfStream` flag set to true when we will create `FullHttpResponse` else we will `HttpResponse` and set `Transfer-Encoding=CHUNKED` and pass it down to `DownstreamHandler`. In case of `HttpResponse`, we'll read all HTTP/2 Data Frames and convert it to `DefaultHttp2TranslatedHttpContent`. Once HTTP/2 Data sets `endOfStream` flag to true then we will convert it to `DefaultHttp2TranslatedHttpContent` followed by `DefaultHttp2TranslatedLastHttpContent`.

9. If `HTTPTranslationAdapter` was used for Translation, we'll use it.

10. Then the response reaches `DownstreamHandler` where we'll check if the Client was connected via HTTP/2, if yes then we'll check the mapping with Stream-ID (`x-http2-stream-id`) for `Accept-Encoding`. If mapping is found and content is compressible then we'll add `Content-Encoding` Header to the response so that later `HTTP2ContentCompressor` can compress it.

11. Then the response reaches `HttpToHttp2ConnectionHandler` where where we convert `HttpResponse` or `HttpContent` to HTTP/2 frames.

12. Then we finally send a response back to the client.