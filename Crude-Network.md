This section introduce a very simple and basic net.

# 1) Prepare one certificate file
Each peer will communicate to each other, and this cert is use to wrap socket into SSL socket.  
Here, you have two way to generate your cert file.  

The following steps, please make sure your key and crt file is naming with `name.key` and `name.crt`.  
## 1.1） Self generate
```sh
# Generate key file
$ openssl genrsa -aes256 -out cert.key 2048
# Generate crt file
$ openssl x509 -req -days 365 -in CSR.csr -signkey cert.key -out cert.crt
```

## 1.2) Built-In function provide
Inside `atomic_p2p.utils.security.py` there is a function called `create_self_signed_cert`.  
Using this function, can help you create a key and crt file with RSA, 1024 bit.  
```python
>>> from atomic_p2p.utils.security import create_self_signed_cert as cssc
>>> cssc(cert_dir='.', cert_file='test_cert.crt', key_file='test_cert.key')
>>> ('test_cert.crt', 'test_cert.key')
```
