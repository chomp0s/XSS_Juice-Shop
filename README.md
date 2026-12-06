# 🛡️ Cross-Site Scripting (XSS) Assessment

This repository contains the results of a security assessment focused on Cross-Site Scripting (XSS) vulnerabilities within the OWASP Juice Shop application. Two distinct vectors were tested: the Search Bar (DOM-based) and the Customer Feedback form (Stored).

## 🎯 Target Information

*   **Target URL:** `http://localhost:3000`
*   **Application:** OWASP Juice Shop
*   **Vulnerable Endpoints Tested:** `GET /#/search?q=` & `POST /api/Feedbacks/`
*   **Tools Used:** [Burp Suite](https://portswigger.net/burp) (Interception) & [Chrome DevTools](https://developer.chrome.com/docs/devtools/) (DOM Analysis)

## 🛠️ The Test

The objective was to determine if the application is vulnerable to script injection in the search bar and the feedback form. We tested two scenarios using Burp Suite and browser tools.
