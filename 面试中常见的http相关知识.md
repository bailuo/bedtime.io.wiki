## 面试中常见的http相关知识

#### HttpCode
1. 200 OK
2. 204 无内容
3. 304 未修改（缓存策略）
4. 302 资源跳转，重定向
5. 401 无权限
6. 403 forbidden
7. 404 not found
8. 413 实体过大（常见于提交过大表单信息）
9. 5xx 服务器故障

#### HttpHeaders
1. content-length 内容长度: 当客户端需要根据长度去做相应处理时需要
2. cache-control:  是否使用缓存机制，如果不适用，值为no-cache
3. connection: websocket对应upgrade, http1.1 对应keep-alive
4. if-modified-since/If-unmodified-since: 缓存测策略中使用.If-modified-since中的值来源于上一个last-modified返回值。当服务端接收到if-modified-since头时会进行检查，如果发现没有更改则会返回304
5. If-none-match: 当服务端在返回数据时携带Etag标签，其值是根据内容作出的哈希值。这个值会在下一个请求中的if-none-match字段中携带返回，如果服务端发现内容没有变化，会返回304。需要注意的是last-modifed优先级要高于ETag优先级
6. referer: 访问的前一个页面，可以在埋点以及出于安全的考虑时使用


#### Https
HTTPS = HTTP + TLS
相比HTTP,HTTPS主要有以下几个不同
1. https在正式传输内容前要有一个秘钥的交换和沟通过程。这个过程可以简略的描述为Alice向Bob发送请求，请求中携带了Alice生成的一个随机数ARandom. Bob将生成的随机数BRandom返回给Alice。Bob生成一对秘钥(BPrivateKey, BPublicKey)，并且将其中的公钥BPublicKey, 以及证书下发给Alice。Alice验证证书，使用RSA生成pre-master secret, 再利用Bob提供的公钥BPublicKey将这个pre-master secret加密发送给Bob。这个时候，Bob利用BRandom, ARandom,pre-master secret生成真正的master secret。到此为止Bob和Alice都有了生成master secret的能力，之后就是将内容通过同步加密的方式传输内容
2. https需要证书，但是因为免费的证书很少，所以这是一笔开销。如果使用自定义的证书的话，还需要对方认可
3. 普通的http是80端口，而 https则使用443端口

#### Http2
1. 多路复用,传统http每个request使用一个连接通道，而http2允许多个request使用同一个通道。
2. 服务端推送

#### POST和GET
1. GET 请求可以用于缓存，POST不能
2. GET请求参数在url当中，POST在Body当中。GET是一个packet，POST是两个packet，因此GET效率相对高一点
3. GET更容易被攻击。
4. GET有长度限制，POST没有

Reference：
https://xz.aliyun.com/t/1039