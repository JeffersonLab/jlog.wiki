# Troubleshooting Tips

## SocketException
If you see the following exception:

`java.net.SocketException: Software caused connection abort: recv failed`

It might be that your client certificate is expired.  Check the file in your ACE home directory with command:

`cat .elogcert | openssl x509 -noout -dates`

Alternatively an admin can check logbook server log for:

`Certificate Verification: Error (10): certificate has expired`

## NoClassDefFoundError

If you see the following error:

`java.lang.NoClassDefFoundError: javax/xml/bind/DatatypeConverter`

It might be due to version of Java used.  With Java 9 and Beyond JAXB (XML) is not included by default with Java.  You'll have to download it separately.  See:

[Stackoverflow.com](https://stackoverflow.com/questions/43574426/how-to-resolve-java-lang-noclassdeffounderror-javax-xml-bind-jaxbexception-in-j)