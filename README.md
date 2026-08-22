# Ultimate CORS Misconfiguration Scanner

An advanced, multi-threaded Python vulnerability assessment utility designed for penetration testers and bug bounty hunters. This scanner goes beyond basic origin reflection, aggressively testing web applications against over 30 different Cross-Origin Resource Sharing (CORS) attack scenarios and bypass techniques.

## 🚀 Key Features
* **Comprehensive Origin Bypasses:** Tests for 30+ techniques including Null origins, prefix/suffix matching flaws, special character injections, protocol downgrades, and subdomain trust vulnerabilities.
* **Deep Protocol Testing:** Automatically evaluates Preflight (OPTIONS) restrictions, WebSocket CORS handshakes, and Content-Type validation bypasses.
* **Cache Poisoning Detection:** Identifies responses vulnerable to CORS cache poisoning (e.g., missing `Vary: Origin` headers on cacheable responses).
* **Smart Analysis:** Distinguishes between wildcard origins, reflected origins, and dangerous credential allowance (`Access-Control-Allow-Credentials: true`).
* **Automated Reporting:** Generates clean, ANSI-colored terminal output and categorized `.txt` reports containing only verified vulnerabilities.

## 🛠️ Prerequisites
Ensure you have Python 3 installed along with the `requests` library:
\`\`\`bash
pip install requests
\`\`\`

## 💻 Usage
Run the script from your terminal against a single target or a list of URLs.

**Single Target Scan:**
\`\`\`bash
python3 Ultimate-cors.py -u https://target.com
\`\`\`

**Bulk Scan with Custom Threads and Output:**
\`\`\`bash
python3 Ultimate-cors.py -l urls.txt -t 20 -o cors-report.txt
\`\`\`

**Authenticated Scanning:**
\`\`\`bash
# Using a Bearer Token
python3 Ultimate-cors.py -u https://api.target.com --auth "Bearer token123"

# Using a Cookie
python3 Ultimate-cors.py -u https://target.com --cookie "session=abc"
\`\`\`

## ⚠️ Disclaimer
**For Educational and Authorized Testing Purposes Only.**
This tool is designed strictly for security professionals, researchers, and bug bounty hunters to identify vulnerabilities in systems they own or have explicit, written permission to test. The author is not responsible for any misuse, damage, or illegal activity caused by this tool.
