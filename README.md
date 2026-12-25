# Network and Web Application Security Lab

Practical security exercises on my own devices and a locally hosted, deliberately vulnerable application.

## Tools
Wireshark, OWASP ZAP, OWASP WebGoat 2026.5, Java 25, Windows

## Network security
- Configured firewall settings.
- Used a WPA3-Personal hotspot as the lab network.
- Captured and filtered network traffic in Wireshark.

## Web application security
- Ran WebGoat locally (Java 25) and recorded it with OWASP ZAP through Microsoft Edge.
- Reviewed ZAP alerts that applied to WebGoat, excluding background browser traffic (32 alerts in the whole session).
- **SQL injection:** completed the WebGoat exercise, returning records outside the intended lookup.
- **Reflected XSS:** completed the WebGoat exercise, showing unencoded input executing in the browser.
- **SQL practice:** read and updated records to understand the impact on confidentiality and integrity.
- **CSRF:** reviewed ZAP's missing anti-CSRF token alert (medium). This was not verified manually.

## Mitigations
| Vulnerability | Mitigation |
|---|---|
| SQL injection | Parameterised queries and least-privilege database accounts |
| Reflected XSS | Context-appropriate output encoding, plus a Content Security Policy |
| CSRF | Server-side anti-CSRF token validation and SameSite cookies |

## Screenshots
![ZAP start screen](screenshots/zap-start.png)

![WebGoat running locally](screenshots/webgoat-intro.png)

![SQL injection result (sensitive values hidden)](screenshots/sql-injection.png)

![Reflected XSS lesson completed](screenshots/reflected-xss.png)

![SQL practice: update](screenshots/sql-update.png)

![SQL practice: read](screenshots/sql-read.png)

## Scope and ethics
All testing was carried out on systems I own or run locally. Do not test systems without permission.
