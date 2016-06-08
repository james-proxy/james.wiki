# Is James already proxying HTTPS requests?
If you look at the footer, there's a section that will show you the state of the proxy:

![](http://imgur.com/cqXrJ5A.png) shows that HTTPS is not working

![](http://i.imgur.com/5XxEtL9.png) means that everything is OK, including HTTPS


# James isn't "doing the HTTPS", what do I do?
Two different ssl-related files are required: a "CA" key, and a "CA" certificate. For details why, see Hoxy's details [here](http://greim.github.io/hoxy/#intercept-https) and [here](http://greim.github.io/hoxy/#https-proxying).

Assuming `openssl` on your machine, run the following:
```
openssl genrsa -out root-ca.key.pem 2048
openssl req -x509 -new -nodes -key root-ca.key.pem -days 1024 -out root-ca.crt.pem -subj "/O=James Proxy Signing Authority"
```
Import `root-ca.crt.pem` into each device/browser that proxies through James. Additionally, put the files in James' `config` directory. This directory is different for each OS:
* Linux: `$HOME/.config/james/`
* Mac: `$HOME/Library/Application Support/James/`
* Windows: `%AppData%\james`