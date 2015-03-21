This is dynamic DNS server and client software.
Requirements:
* Operating system: Linux, FreeBSD
* DNS software: Bind

## Synopsis
Only authenticated clients are authorized to update particular zonefile. There's only one subdomain per client. DNS zone with serial number entry should end with comment string:
`; serial`
**White space after semicolon is important!**<br>
Client accounts are based on unix system accounts.