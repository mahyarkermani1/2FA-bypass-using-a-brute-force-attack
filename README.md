# Auto2FA - PortSwigger Lab Brute Forcer

```
   ____   ____      _   _    ____                 
  |  _ \ | __ )    | | | |  / ___|   ___   _ __  
  | | | ||  _ \    | |_| | | |      / _ \ | '_ \ 
  | |_| || |_) |   |  _  | | |___  |  __/ | | | |
  |____/ |____/    |_| |_|  \____|  \___| |_| |_|

        🔑 Auto2FA - PortSwigger Lab Brute Forcer
```


## 1. The PortSwigger Challenge

**Overview:**
This project tackles a web security challenge from PortSwigger Labs, specifically **[2FA bypass using a brute-force attack](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack "2FA bypass using a brute-force attack")**. The goal is to simulate an attack against a website's two-factor authentication (2FA) system by automating the process of guessing the 2FA code.

**Challenge Context:**
PortSwigger describes this lab as an expert-level scenario where a valid username and password are already known, but the 2FA verification code is not. The code is typically a simple 4 or 6-digit number. Without proper brute-force protection, guessing the correct code is trivial.

Many websites attempt to mitigate brute-force attacks by:

* Logging out a user after a certain number of failed 2FA attempts.
* Rate-limiting code submissions.

However, these protections are often **bypassable** with automation. Advanced attackers can leverage:

* Macros in **Burp Intruder**
* **Turbo Intruder extension**
* Custom scripts that handle multi-step login processes automatically

**Lab Vulnerability:**
In this lab, the 2FA system is vulnerable to brute-force attacks. The system allows repeated attempts to submit 2FA codes without properly locking the account or implementing rate-limiting. Additionally, the 2FA code may reset periodically, requiring the attacker to restart the attack if the code changes during the process.

**Lab Objective:**

* Brute-force the 2FA code for the user **Carlos** using the credentials `carlos:montoya`.
* Access the user's account page to complete the challenge.



## 2. Tool Introduction

**Auto2FA** is a Python-based automation tool designed specifically for this PortSwigger lab. It simulates a multi-step login process including:

1. Logging in with a known username and password.
2. Extracting session cookies and CSRF tokens from HTML responses.
3. Automating the submission of 2FA codes (0000–9999).
4. Handling session rotation and repeated 2FA attempts.

**Key Advantages:**

* Fully automated and configurable.
* Supports HTTP, HTTPS, and SOCKS5 proxies.
* Works with multiple threads for faster brute-force attempts.
* Optional colorful logging for better readability.



## 3. Installation Method

**Step 1: Clone the repository**

```bash
git clone https://github.com/mahyarkermani1/Auto2FA.git
cd Auto2FA
```

**Step 2: Install dependencies**

```bash
pip install -r requirements.txt
```

**Requirements File: `requirements.txt`**

```
requests
beautifulsoup4
colorama
```

**Step 3: Run the tool**

```bash
python3 brute.py -d https://target.web-security-academy.net -u carlos -p montoya
```



## 4. Feature Introduction

| Feature              | Description                                                                       |
| -------------------- | --------------------------------------------------------------------------------- |
| `-d / --domain`      | Target domain URL. Example: `https://example.web-security-academy.net`            |
| `-u / --username`    | Username for login                                                                |
| `-p / --password`    | Password for login                                                                |
| `-x / --proxy`       | Optional HTTP/HTTPS/SOCKS5 proxy. Example: `socks5://127.0.0.1:1080`              |
| `-c / --colorful`    | Enable colorful logs (disabled by default)                                        |
| `-v / --verbose`     | Verbose mode. Shows step-by-step login progress including session and CSRF values |
| `-ka / --keep-alive` | Keeps brute-forcing until success, even if 2FA code resets mid-attempt            |
| `-t / --threads`     | Number of threads performing the brute-force simultaneously (default 10)          |
| Ctrl+C Handler       | Stops all threads immediately on user interruption                                |

**Logging Details:**

* Default logs show only the latest tried 2FA code and its HTTP status.
* In verbose mode, all session, CSRF, and intermediate responses are displayed.

**Safety Measures:**

* Automatically exits if **10 consecutive request timeouts** occur.
* Supports session rotation for 2FA reset scenarios.



## 5. Examples

**Basic Usage**

```bash
python3 brute.py -d https://target.web-security-academy.net -u carlos -p montoya
```

* Default 10 threads, no colorful logs, stops after one brute-force cycle.

**Verbose Mode with Proxy**

```bash
python3 brute.py -d https://target.web-security-academy.net -u carlos -p montoya -x http://127.0.0.1:8080 -v
```

* All login steps, session IDs, and CSRF tokens displayed in real-time.

**Colorful Output & Keep-Alive**

```bash
python3 brute.py -d https://target.web-security-academy.net -u carlos -p montoya -c -ka
```

* Continues brute-forcing if 2FA resets during attack, using colorful logs for better readability.

**High Thread Count**

```bash
python3 brute.py -d https://target.web-security-academy.net -u carlos -p montoya -t 20
```

* Launches 20 simultaneous threads to attempt codes faster.



## 6. Images

**Gallery of Tool Usage and Workflow**


| Verbose Logging | Proxy Enabled | Success Cracked |
|----------------|-------------|----------------|
| <img src="gallery/verbose.png" width="300"/> | <img src="gallery/proxy.png" width="300"/> | <img src="gallery/success.png" width="300"/> |

