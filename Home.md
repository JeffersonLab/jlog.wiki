# Troubleshooting Tips

If you see the following exception:

`java.net.SocketException: Software caused connection abort: recv failed`

It might be that your client certificate is expired.  Check the file in your ACE home directory with command:

`cat .elogcert | openssl x509 -noout -dates`

Alternatively an admin can check logbook server log for:

`Certificate Verification: Error (10): certificate has expired`
