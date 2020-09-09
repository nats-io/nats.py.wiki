
### SSL: CERTIFICATE_VERIFY_FAILED error on OS X


```
$ python3.8 examples/nats-sub -s tls://demo.nats.io:4443
Error: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1108)
An open stream object is being garbage collected; call "stream.close()" explicitly.
```