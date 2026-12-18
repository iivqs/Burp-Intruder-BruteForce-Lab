# Burp Suite Intruder: Credential Brute Force

**Target:** testphp.vulnweb.com (intentionally vulnerable application)
**Tool:** Burp Suite Community Edition — Intruder
**Attack Type:** Sniper
**Vulnerability:** No account lockout / rate limiting on login endpoint

---

## Objective

Test whether the login endpoint at `testphp.vulnweb.com/login.php` is vulnerable to credential brute forcing by iterating through a list of common credentials with Burp Intruder.

---

## Methodology

### Step 1: Intercept the Login Request

Using Burp Suite Proxy, I intercepted the POST request sent when submitting the login form. The request targets `/userinfo.php` with credentials in the POST body.

With the request captured in HTTP History, I right-clicked and selected **Send to Intruder**.

![Intercept login request](01-intercept-request.png)

### Step 2: Configure the Intruder Attack

In Intruder, I set the attack type to **Sniper** and marked three payload positions, including the `uname` and `pass` values in the POST body. Sniper tests one position at a time with the same wordlist, so each field is tried independently.

![Configure Intruder payload position](02-send-to-intruder.png)

### Step 3: Set the Payload List

In the Payloads tab, I selected **Simple list** as the payload type and added a set of test credentials to iterate through.

![Configure payload list](03-configure-payloads.png)

### Step 4: Run the Attack and Identify the Hit

After launching the attack, I sorted results by **Response Length**. All failed attempts returned similar small response sizes. One request stood out: payload `test` in the `pass` position (request body `uname=test&pass=test`) returned **200 OK with 6,256 bytes**, while every failed attempt returned a **302 redirect of 258 bytes**. That indicates a successful login — the server returned the authenticated page instead of redirecting back to the login form.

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
