### How HTTP Compression and Decompression Works:
#### Connection using HTTP/2
--------------------
When a new HTTP/2 Stream arrives, we lookup at HTTP/2 Headers for `Content-Encoding` and `Accept-Encoding` Headers. 

If `Content-Encoding` is present then we call `HTTP2ContentDecompressor` and see if `Content-Encoding` is supported. If `Content-Encoding` is supported, we'll initialize the Decompressor based on `Content-Encoding` and Decompress all HTTP/2 Data Frames. Once Decompression is completed, we pass the data to `InboundHttp2ToHttpObjectAdapter` for further processing of the request.

If `Accept-Encoding` is present then we check if `Accept-Encoding` is supported. If `Accept-Encoding` is supported then we map the Stream-ID and `Accept-Encoding` and forward the request for further processing. Once we receive the response back, we look up at the map with Stream-ID and initialize the Compressor based on `Accept-Encoding` and compress all HTTP/2 Data Frames. Once Compression is completed, we pass the data to `InboundHttp2ToHttpObjectAdapter` for further processing of the response.

--------------------



