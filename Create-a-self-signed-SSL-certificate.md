__This tutorial is designed for use on Arch Linux, but it will probably work on other systems too!__

* Generate a 2048 rsa private key (use any passphrase)
```
openssl genrsa -des3 -out server.key 2048
```
* Create a certificate-signing request
```
openssl req -new -key server.key -out server.csr
```
* Enter your stuff into the dialog
* Remove the passphrase
```
cp server.key server.key.org
openssl rsa -in server.key.org -out server.key
```
* Define a validity-duration
```
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```
* Copy `server.crt` and `server.key` into the aaurbs directory

_Source: [digitalocean.com](https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-on-arch-linux)_