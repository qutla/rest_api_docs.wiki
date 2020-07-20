For the below exmaples, assume:

> `apiKey` = dh37fgj492je<br/>
> `apiSecret` = werxhqb98rpaxn39848xrunpaw3489ruxnpa98w4rxn<br/>

**Protocol**

Authentication is based on the [Hawk Authentication Protocol](https://github.com/hapijs/hawk/blob/master/API.md#protocol-example). The following steps are performed in each request:

1. Organize "hawk.1.header", `unix epoch timestamp (in seconds)`, `generated nonce`, `http method`, `path`, `domain`, `port` sequentially with a new-line after each one (including the last line). Example:

```
hawk.1.header
1594864392
j4h3g2
GET
/resource/1?b=1&a=2
qutla.com
80

```

2. Put the organized data and `apiSecret` through the HMAC-SHA256 hashing algorithm to generate a `MAC`, this should produce:

```
4e768c2d9c6b5c1795cc612631e28b0b32820a17415b29d3a83e7808c576e423
```

3. Convert the `MAC` from HEX to BASE64 encoding, this should produce:

```
6R4rV5iE+NPoym+WwjeHzjAGXUtLNIxmo1vpMofpLAE=
```

4. Generate an HTTP header in the following format:<br/>
(id=`apiKey`, ts=`unix epoch timestamp (in seconds)`)

```
Authorization: Hawk id="dh37fgj492je", ts="1353832234", nonce="j4h3g2", mac="6R4rV5iE+NPoym+WwjeHzjAGXUtLNIxmo1vpMofpLAE="
```

The complete request should look like:

```
GET /resource/1?b=1&a=2 HTTP/1.1
Host: qutla.com:80
Authorization: Hawk id="dh37fgj492je", ts="1353832234", nonce="j4h3g2", mac="6R4rV5iE+NPoym+WwjeHzjAGXUtLNIxmo1vpMofpLAE="
```

**Language Libraries**

* [JavaScript](https://hapi.dev/module/hawk)
* [Python](https://pypi.org/project/requests-hawk)
* [PHP](https://github.com/shawm11/hawk-auth-php)
* [Objective C](https://github.com/PolisPolitics/hawk-objc)