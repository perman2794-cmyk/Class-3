<div align="center">
  <h1>Class 3: Cybersecurity Fundamentals</h1>
  <p><i>Comprehensive Summary of Modules 3, 4, 5 & 6</i></p>
</div>

---

### $\textsf{\color{royalblue}{\textbf{Module 3: Information Gathering and Vulnerability Analysis}}}$
This is the **Reconnaissance** phase. It focuses on identifying the target and finding its weak spots before launching an attack.

* **Footprinting:** Collecting data from public sources (Social Media, WHOIS, DNS) to map the target's digital footprint.
* **Scanning:** Using tools like `Nmap` to identify open ports, active services, and operating systems.
* **Vulnerability Assessment:** Utilizing scanners like `Nessus` or `OpenVAS` to cross-reference discovered services with known security flaws (**CVEs**).

---

### $\textsf{\color{crimson}{\textbf{Module 4: Social Engineering Attacks}}}$
Instead of attacking software, this module focuses on the **Human Element**, often considered the weakest link in security.

* **Phishing:** Crafting deceptive emails or messages to steal credentials or deliver malware.
* **Pretexting:** Creating a fabricated scenario to trick an employee into revealing sensitive information.
* **Baiting & Tailgating:** Using physical or digital "hooks" (like a malware-loaded USB drive) or following authorized personnel into secure areas.

---

### $\textsf{\color{seagreen}{\textbf{Module 5: Exploitation of Wired and Wireless Networks}}}$
This module covers techniques used to breach the infrastructure that carries data.

* **Wired Attacks:** Techniques like **ARP Spoofing**, **MAC Flooding**, and **Man-in-the-Middle (MitM)** attacks to intercept traffic on a local network.
* **Wireless Attacks:** Cracking `WEP`/`WPA`/`WPA2` encryption, setting up **Evil Twin** access points, and exploiting vulnerabilities in `WPS`.
* **Protocol Analysis:** Using sniffers like `Wireshark` to capture and analyze unencrypted data packets.

---

### $\textsf{\color{darkorange}{\textbf{Module 6: Exploiting Application-Based Vulnerabilities}}}$
This shifts focus to the software layer, specifically web applications and local programs.

* **Injection Attacks:** Most notably **SQL Injection (SQLi)**, where malicious code is inserted into input fields to manipulate a database.
* **Broken Authentication:** Exploiting weak session management or password policies to impersonate users.
* **Cross-Site Scripting (XSS):** Injecting malicious scripts into web pages viewed by other users to steal session cookies or deface sites.
