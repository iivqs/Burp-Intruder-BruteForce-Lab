# Burp Suite Intruder: Credential Brute Force

**Target:** testphp.vulnweb.com (intentionally vulnerable application)
**Tool:** Burp Suite Community Edition — Intruder
**Attack Type:** Sniper
**Vulnerability:** No account lockout / rate limiting on login endpoint

---

## Objective

Test whether the login endpoint at `testphp.vulnweb.com/login.php` is vulnerable to credential brute forcing by iterating through a list of passwords with Burp Intruder.

---

## Methodology

### Step 1: Intercept the Login Request

Using Burp Suite Proxy, I intercepted the POST request sent when submitting the login form. The request targets `/userinfo.php` with credentials in the POST body.

With the request captured in HTTP History, I right-clicked and selected **Send to Intruder**.

![Intercept login request](01-intercept-request.png)

### Step 2: Configure the Intruder Attack

In Intruder, I set the attack type to **Sniper** and marked the `uname` parameter value as the payload position — this is the field that will be iterated through the wordlist.

![Configure Intruder payload position](02-send-to-intruder.png)

### Step 3: Set the Payload List

In the Payloads tab, I selected **Simple list** as the payload type and added a set of test credentials to iterate through.

![Configure payload list](03-configure-payloads.png)

### Step 4: Run the Attack and Identify the Hit

After launching the attack, I sorted results by **Response Length**. All failed attempts returned similar small response sizes. One payload returned a significantly larger response (~4898 bytes vs ~208 bytes for failures), indicating a successful login — the server returned actual page content instead of an error redirect.

![Intruder results — one hit stands out](04-attack-results.png)

---

## Key Observation

The difference in response length is the detection signal. Failed logins return a short redirect response. A successful login returns the full authenticated page — much larger. No CAPTCHA, no lockout, no rate limiting was in place.

---

## Remediation

To prevent brute force attacks on login endpoints:

1. **Account lockout** — lock the account after N failed attempts
2. **Rate limiting** — throttle repeated requests from the same IP
3. **CAPTCHA** — add a challenge after failed attempts
4. **Multi-factor authentication** — even a compromised password isn't enough

---

*Conducted on testphp.vulnweb.com — an intentionally vulnerable application maintained by Acunetix for security testing and education. Unauthorized testing is illegal.*
