- [Command Line Checks](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#command-line-checks)
  - [Client Certificate Expiration](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#client-certificate-expiration)
  - [Client Certificate Authentication](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#client-certificate-authentication)
  - [Advanced TLS Debug](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#advanced-tls-debug)
- [Errors/Exceptions](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#errorsexceptions)
  - [UnsupportedClassVersionError](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#unsupportedclassversionerror)
  - [NoClassDefFoundError](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#noclassdeffounderror)
  - [ProtocolException](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#protocolexception)
  - [SocketException](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#socketexception)
---
## Command Line Checks
### Client Certificate Expiration
```
cat ~/.elogcert | openssl x509 -noout -dates
```

**Note**: An admin can check logbook server log for:

`Certificate Verification: Error (10): certificate has expired`

You can renew and download a certificate at: `https://logbooks.jlab.org/user/` **Username** `/certificates`

### Client Certificate Authentication
```
curl --cert ~/.elogcert https://logbooks.jlab.org/authtest/
```

### Advanced TLS Debug
```
openssl s_client -cert ~./.elogcert -connect logbooks.jlab.org:443
...
GET /authtest HTTP/1.1
```

## Errors/Exceptions
Watch logging output of JLog for exceptions.

### UnsupportedClassVersionError
If you see:

`java.lang.UnsupportedClassVersionError: ...has been compiled by a more recent version of the Java Runtime...`

You may be trying to use a version of the Java runtime that is older the jlog library was compiled with.

### NoClassDefFoundError
If you see:

`java.lang.NoClassDefFoundError: javax/xml/bind/DatatypeConverter`

This should only happen if you are using older version of jlog.  Use jlog 4.0.0 or newer or use Java 8 or earlier.

This error depends on the version of Java used.  With Java 9 and Beyond JAXB (XML) is not included by default with Java.  You'll have to download it separately.  See:

[Stackoverflow.com](https://stackoverflow.com/questions/43574426/how-to-resolve-java-lang-noclassdeffounderror-javax-xml-bind-jaxbexception-in-j)

Turns out that we only need the javax.xml.bind.DatatypeConverter class for base 64 decoding of certificates and Java 8 introduced a new Base64 utility class.   So we can break compatibility with older Java by using the new class or we can create two separate builds - one for pre-Java 8 and one for post-Java 8.  Or we can just leave it as is for now and you'll just need to download a new Jar file or use Java EE if using Java 11 (Java 9 and 10 can use flag --add-modules java.xml.bind since the module IS actually included, just disabled by default).   What we've done is starting with jlog 4.0.0 the javax.xml.bind dependency was dropped and replaced with Java 8 Base64 class dependency.

### ProtocolException
If you see:

`java.net.ProtocolException: Server rejected operation`

You may be trying to use a version of jlog older than version 5.1.0 to submit log entries to newer RHEL9 log server.

### SocketException
If you see:

`java.net.SocketException: Software caused connection abort: recv failed`

OR

`java.net.SocketException: Software caused connection abort: socket write error`

It might be that your client certificate is expired.  See: [Client Certificate Expiration](https://github.com/JeffersonLab/jlog/wiki/Troubleshooting#client-certificate-expiration)