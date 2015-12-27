# Is James already proxying HTTPS requests?
If James is unable to act as an HTTPS proxy, it will print the following:
```
Not proxying HTTPS, missing key or certificate
```
If that message isn't printed, then James is already proxying HTTPs requests properly (or PR [#28](https://github.com/uxebu/james/pull/28) isn't merged in yet).

# James isn't "doing the HTTPS", what do I do?
Two different ssl-related files are required: a "CA" key, and a "CA" certificate. For details why, see Hoxy's details [here](http://greim.github.io/hoxy/#intercept-https) and [here](http://greim.github.io/hoxy/#https-proxying).

Assuming `openssl` on your machine, run the following:
```
openssl genrsa -out root-ca.key.pem 2048
openssl req -x509 -new -nodes -key root-ca.key.pem -days 1024 -out root-ca.crt.pem -subj "/O=ACME Signing Authority Inc/CN=example.com"
```
Put `root-ca.key.pem` and `root-ca.crt.pem` in the same directory as the `James` executable. Have `root-ca.crt.pem` imported into each device/browser that proxies through James.