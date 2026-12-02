# Using-Wireshark---analyzing-web-browser-artifacts-email-header-analysis
## AIM:
To use Wireshark to analyze web browser activities and inspect email headers from captured network traffic.
## Architecture Diagram:
```mermaid
flowchart TD
    A[User System] --> B[Web Browser]
    A --> C[Email Client]
    B --> D[Network Traffic]
    C --> D
    D --> E[Wireshark Capture Engine]
    E --> F[Protocol Decoders HTTP SMTP IMAP POP]
    F --> G[Browser Artifacts URLs Cookies Auth]
    F --> H[Email Headers Source IP Server Timestamps]
    G --> I[Findings and Reports]
    H --> I
```
## DESIGN STEPS:
### Step 1:
- Install Wireshark and ensure correct network adapter selection.
- Enable packet capturing for your active interface (Wi-Fi/Ethernet).

### Step 2:
**Web Browser Artifact Analysis**
- Open a browser and visit websites with login forms (use dummy credentials).
- In Wireshark, filter traffic with:
    - ```http``` for normal HTTP requests
    - ```http.cookie``` for cookies
    - ```http.authbasic``` for basic authentication
- Identify:
    - URLs visited
    - GET/POST requests
    - Cookies & session IDs
    - Credentials (if plaintext HTTP is used)
### Step 3:
- Capture email traffic by sending/receiving emails (dummy mail server or provided PCAP).
- Use filters:
    - ```smtp``` (Simple Mail Transfer Protocol)
    - ```pop``` / ```imap``` (for received mail)
- Inspect email headers:
    - Source IP
    - Mail server hostname
    - Timestamps
    - Possible forged headers
## PROGRAM:
```mermaid
flowchart TD
    A[Start Wireshark Capture] --> B[Generate Traffic: Web Browsing & Emails]
    B --> C[Apply Protocol Filters: HTTP/SMTP/IMAP/POP]
    C --> D[Extract Browser Artifacts: URLs, Cookies, Credentials]
    C --> E[Analyze Email Headers: Source, Server, Metadata]
    D --> F[Save Findings]
    E --> F[Save Findings]
    F --> G[Generate Digital Forensic Report]
```

## OUTPUT:
Captured Web Activity and Email Header Information
<img width="1237" height="1126" alt="Screenshot 2026-12-03 014814" src="https://github.com/user-attachments/assets/5a6d3602-c66c-4acb-ae38-2581773e7014" />

<img width="940" height="897" alt="Screenshot 2026-12-03 020926" src="https://github.com/user-attachments/assets/0972b12b-7027-4e3a-a51d-5b5af9e05b5f" />

<img width="1241" height="1098" alt="Screenshot 2026-12-03 020212" src="https://github.com/user-attachments/assets/65732579-0446-4dab-97a1-a19d843d949a" />
<img width="1227" height="1102" alt="Screenshot 2026-12-03 020108" src="https://github.com/user-attachments/assets/c2236833-9e4f-43c6-9455-46b4b9420384" />
<img width="942" height="681" alt="Screenshot 2026-12-03 020858" src="https://github.com/user-attachments/assets/586f8acd-fe17-46eb-a862-920f7894d075" />
<img width="1207" height="1091" alt="Screenshot 2026-12-03 014647" src="https://github.com/user-attachments/assets/2d444aef-668b-49fa-abdb-f8253cdd0f32" />

## RESULT:
Web browser artifacts and email headers were successfully analyzed using Wireshark.

