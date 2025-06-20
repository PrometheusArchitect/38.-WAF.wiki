
### 🛡️ **Web Application Firewall (WAF) – Summary**

**1. What is it?**
Azure **Web Application Firewall (WAF)** protects your **web apps** from **common threats and vulnerabilities** (like those listed in [[OWASP Top 10](https://owasp.org/www-project-top-ten/)](https://owasp.org/www-project-top-ten/)).

**2. Protection Against:**

* SQL injection
* Cross-site scripting (XSS)
* Session hijacking
* Remote file inclusion
* Other common **web attacks**

**3. Where WAF Can Be Deployed:**

* **Azure Application Gateway** (layer 7 load balancer)
* **Azure Front Door** (global entry point with acceleration and protection)
* **Azure CDN** (content delivery + security)

**4. Key Features:**

* **Custom rules** – Define your own match conditions and actions.
* **Bot protection**, **Geo-filtering**, **Rate limiting**
* **Logging and monitoring** through Azure Monitor, Log Analytics.
* **Managed rulesets** maintained by Microsoft – updated regularly.

**5. Benefits:**

* Centralized protection for multiple web apps
* Scalable and integrated with Azure services
* Compliance support (e.g. PCI DSS)

