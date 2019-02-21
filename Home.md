# Troubleshooting Tips

If you see the following exception:

`java.net.SocketException: Software caused connection abort: recv failed`

It might be that your client certificate is expired.  If so, the server will show:

`Certificate Verification: Error (10): certificate has expired`
