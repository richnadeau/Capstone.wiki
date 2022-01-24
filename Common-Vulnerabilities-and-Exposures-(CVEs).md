# Common Vulnerabilities and Exposures

## CVE-2021-27928 - MariaDB 10.2 /MySQL - 'wsrep_provider' OS Command Execution

These versions of MariaDB are vulnerable to remote code execution (eval injection). An untrusted search path leads to eval injection where a database super user can start to execute OS commands after the modification of vsrep_provider and wsrep_notify_cmd.

https://nvd.nist.gov/vuln/detail/CVE-2021-27928

https://www.exploit-db.com/exploits/49765

(W.I.P.)

# Buffer Overflow CVEs

## CVE-2019-12518 - Anviz CrossChex - Buffer Overflow (Metasploit)

Anviz CrossChex access control management software 4.3.8.0 and 4.3.12 is vulnerable to a buffer overflow vulnerability. CrossChex is a time and attendance & access control solution. There is a metasploit module for this buffer overflow vulnerability.

https://nvd.nist.gov/vuln/detail/CVE-2019-12518

https://www.exploit-db.com/exploits/48092