# Common Vulnerabilities and Exposures

## CVE-2021-27928 - MariaDB 10.2 /MySQL - 'wsrep_provider' OS Command Execution

These versions of MariaDB are vulnerable to remote code execution (eval injection). An untrusted search path leads to eval injection where a database super user can start to execute OS commands after the modification of vsrep_provider and wsrep_notify_cmd.

https://nvd.nist.gov/vuln/detail/CVE-2021-27928

https://www.exploit-db.com/exploits/49765

(W.I.P.)

# Buffer Overflow CVEs

## CVE-2019-12518 - Anviz CrossChex - Buffer Overflow (Metasploit)

Anviz CrossChex access control management software 4.3.8.0 and 4.3.12 is vulnerable to a buffer overflow vulnerability. CrossChex is a time and attendance & access control solution. There is a metasploit module for this buffer overflow vulnerability.

Could not get install to work properly as it needed a legitimate email to install.

https://nvd.nist.gov/vuln/detail/CVE-2019-12518

https://www.exploit-db.com/exploits/48092

## Free MP3 CD Ripper 2.8

This vulnerable freeware application is currently vulnerable to buffer overflow. It says it is not compatible with Windows 10 but I was able to install it onto there. Need to test exploit still.

https://www.exploit-db.com/exploits/49087