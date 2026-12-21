# What can a port number tell you?

A browser used UDP 443. Someone on your team ruled out HTTPS. Would you sign off on that?

[Print the one-page worksheet](security-plus-port-decisions.pdf) for a study group or try the four tickets here. Give one reason for each choice before you open the answer.

### 1. DNS

A large DNS reply was cut short over UDP. Can the client retry the same query over TCP on port 53?

<details>
<summary>Check the DNS answer</summary>

**Yes.** The truncation flag tells the client that part of the response is missing. It can retry over TCP. A study card that says “DNS uses UDP” misses this case. [RFC 7766](https://www.rfc-editor.org/rfc/rfc7766.html)

</details>

### 2. LDAP

The log shows a directory session on TCP 389. Does that prove the password crossed the network in clear text?

<details>
<summary>Check the directory answer</summary>

**No.** An LDAP session can switch to TLS on the same connection. Check whether StartTLS succeeded before the client authenticated. [RFC 4513](https://www.rfc-editor.org/rfc/rfc4513.html)

</details>

### 3. HTTP/3

A teammate says web traffic always uses TCP. Does UDP 443 rule out HTTPS?

<details>
<summary>Check the browser answer</summary>

**No.** HTTP/3 uses QUIC over UDP. A browser can use UDP 443 for HTTPS, and other applications can use that port too. You need protocol evidence to identify the session. [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114.html)

</details>

### 4. IMAP

A mail client uses implicit TLS for IMAP on TCP 993. Should the TLS handshake begin before any IMAP commands?

<details>
<summary>Check the mail answer</summary>

**Yes.** The client starts TLS immediately after connecting. Compare that sequence with the LDAP example, where an application command can request the upgrade. [RFC 8314](https://www.rfc-editor.org/rfc/rfc8314.html)

</details>

[Take a free 10-question ports quiz](https://nextgencertprep.com/tools/common-ports-quiz/?utm_source=github&utm_medium=referral&utm_campaign=sy0_801_ports) or [return to the checklists](../README.md).

NextGenCertPrep prepared these practice scenarios with AI assistance. They are independent study material.
