

# **Phishing Email Analysis — Hands-on Investigation**

---

## 🎯 **Objective**

Learn how to recognize phishing attempts by carefully examining a suspicious email.
You will identify warning signs such as fake sender details, mismatched URLs, urgent language, suspicious attachments, and header inconsistencies.

---

## 🛠 **Tools Required**

* Any email client or a downloaded `.eml` file
* Online Email Header Analyzer (MxToolbox, Google Header Tool)

---

# 🧭 **Step-by-Step Guide to Analyze a Phishing Email**

## **1️⃣ Obtain a Sample Phishing Email**

Use a publicly available phishing email OR the sample provided below.

---

## **2️⃣ Screenshot: Email View**

> *(Replace with your actual screenshot)*

```
![Phishing Email Screenshot](screenshots/email-view.png)
```

---

## **3️⃣ Analyze the Sender Address**

Look for:

* Misspellings
* Strange domains
* Extra numbers or characters
* Something “close but not exact”

Example: `support@paypa1.com` instead of `support@paypal.com`

---

## **4️⃣ Screenshot: Email Header View**

> *(Replace with your actual screenshot)*

```
![Email Header Screenshot](screenshots/header.png)
```

Upload the full email header to MxToolbox to check:

* SPF
* DKIM
* DMARC
* Source IP
* Return-Path

---

## **5️⃣ Hover Over Links**

> *(Replace with your actual screenshot)*

```
![Link Hover Screenshot](screenshots/mismatched-url.png)
```

Compare:

* The link text
* The real URL shown when hovering the mouse

---

## **6️⃣ Identify Suspicious Content**

Look for:

* Threatening tone
* Urgent deadlines
* Unexpected attachments
* Bad grammar or weird formatting

---

## **7️⃣ Summarize All Indicators**

Write down every red flag you observe.
This forms your final phishing analysis report.

---

---

# 📧 **Sample Phishing Email (For Practice)**

```
From: "PayPal Support" <support@paypa1-security.com>
To: user@example.com
Subject: Urgent: Your PayPal Account Will Be Suspended!

Dear Customer,

We have detected unusual login attempts on your PayPal account from a suspicious device. Your account will be permanently limited within 12 hours unless you verify your information.

Please click the link below to restore access:

https://paypal.com.secure-login-verification-alerts-userauth.com/verify

For your safety, failure to verify will result in account closure.

Thank you,
PayPal Security Team

Attachment: Account_Update.html
```

---

# 📝 **Phishing Email Analysis Report**

## **1. Sender Analysis**

* Display name appears legitimate, but the email address is suspicious:
  `support@paypa1-security.com`
* Uses number `1` instead of letter `l`.
* Not an official PayPal domain.

**✔ Spoofed sender → Phishing indicator**

---

## **2. Header Analysis (Using MxToolbox)**

* **SPF:** FAIL
* **DKIM:** Missing
* **DMARC:** FAIL
* **Return-Path:** `admin@randomserver.ru`
* **Source IP:** From an unrelated foreign server

**✔ Authentication failures + mismatched domains = Strong phishing evidence**

---

## **3. URL / Link Inspection**

Visible text:

```
https://paypal.com
```

Real URL (hover result):

```
https://paypal.com.secure-login-verification-alerts-userauth.com/verify
```

* A legitimate URL should end with **paypal.com**
* Here, “paypal.com” is just a subdomain of a malicious domain.

**✔ Mismatched URL = Phishing**

---

## **4. Attachment Review**

`Account_Update.html`

* HTML attachments often load fake login pages.
* PayPal never sends account update HTML files.

**✔ Suspicious attachment**

---

## **5. Language and Formatting Analysis**

Traits observed:

* Creates fear: “account will be permanently limited in 12 hours”
* Generic greeting: “Dear Customer”
* Slight grammar issues
* Unprofessional structure

**✔ Social engineering + poor quality → Phishing characteristics**

---

## **6. Final Verdict**

The email shows several phishing signs:

* Fake sender address
* Failed email authentication (SPF/DKIM/DMARC)
* Dangerous link with misleading text
* Suspicious HTML attachment
* Urgent threatening tone
* Grammar and formatting inconsistencies

### 🚨 **Conclusion: This is a phishing email designed to steal PayPal credentials.**

---

# 🎯 **Expected Learning Outcome**

By completing this task, you will understand:

* How phishing emails trick people
* How to inspect email headers
* How to analyze URLs safely
* How to recognize social engineering
* How to write a security analysis report

This builds skills used in:

* SOC Analysis
* Ethical Hacking
* Incident Response
* Cybersecurity Research

---

# 💬 **Interview Questions (With Simple Answers)**

### **1. What is phishing?**

A cyberattack where attackers pretend to be legitimate entities to steal sensitive information.

### **2. How do you identify a phishing email?**

By checking sender details, header results, link behavior, attachments, urgency, and grammar.

### **3. What is email spoofing?**

Faking the sender’s address to make an email look real.

### **4. Why are phishing emails dangerous?**

They capture login credentials, personal data, banking info, and install malware.

### **5. How can you verify sender authenticity?**

* Check SPF/DKIM/DMARC
* Check the official domain
* Contact the organization separately

### **6. What tools can analyze email headers?**

* MxToolbox
* Google Header Analyzer
* Microsoft Message Analyzer

### **7. What to do if you suspect a phishing email?**

* Don’t click anything
* Report it
* Delete it

### **8. How do attackers use social engineering?**

They manipulate emotions like fear, urgency, and trust to make victims act quickly.

---

# 🔑 **Key Concepts (Simplified)**

| Term                   | Meaning                                                |
| ---------------------- | ------------------------------------------------------ |
| **Phishing**           | Fake emails used to steal information                  |
| **Email Spoofing**     | Pretending to be someone else via a fake email address |
| **Header Analysis**    | Checking technical email details for authenticity      |
| **Social Engineering** | Manipulating people emotionally                        |
| **Threat Detection**   | Identifying suspicious or harmful elements             |

---

# 📌 **End of README.md**
