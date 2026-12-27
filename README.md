# phishing-triage-case-study
**Analyst:** Melina Hourai\
**Date:** 12/27/26\
**Note:** Practice case using a fictional company and sample email

## 1. Summary
In this example, Jordan, who works at a company called Maplewood, received an email on 12/22/26 at 09:14:00 from “Maplewood Payroll” threatening a delay in Jordan’s pay if he does not disclose his bank details before 5pm today. This email is a phishing example.

## 2. Email details
From: “Maplewood Payroll” <payroll@maplewood-hr.example>\
Reply-To: payroll.update@freemail.example\
To: jordan@maplewood.example\
Date: Tue, 22 Dec 2026 09:14:00 -0800\
Subject: Action needed today: confirm your bank details\
Link: hxxp://maplewood-hr.example.verify-pay[.]example/login\
SPF / DKIM / DMARC: All three pass

## 3. Findings
- The email uses a domain that’s different from the company’s (maplewood.example is changed to maplewood-hr.example)
- The link sends Jordan to “verify-pay[.]example” which is not a company site, so if Jordan entered his bank details, it would go straight to the attacker
- The SPF, DKIM, and DMARC pass, however, this is not safe because it is the attacker’s domain.
- A reply would go to “payroll.update@freemail.example” which is an outside email address, most likely making it go to the attacker
- The email has a sense of urgency when it uses words like “Action needed today” and “your pay will be delayed” to encourage Jordan to quickly follow the email’s instructions.

## 4. Verdict and Severity
**Verdict:** Phishing\
**Severity:** High\
**Reason:** Email includes a fake domain, fake link, and fake reply-to making it very easy for the attacker to obtain Jordan’s bank details.

## 5. Response
As the employee, Jordan should not click on any links or reply, and report this email to the security team to stop the email from spreading and block it. As for the security team, they should search everyone’s mailboxes for this email and remove them, block the sender’s and link’s domain, help other workers in the company that have interacted with the email, and warn the rest of the staff about the fake email.

## 6. What I learned
From this phishing email practice, I learned how similar real and fake domains can look, which has made me more attentive to other emails I may come across. I also learned what SPF, DKIM, and DMARC are, how to find them in an email, what it means when they pass or fail, and that even if they pass, they can still be dangerous. Finally, I learned how a security team takes action to stop an attacker.

## 7. Appendix: Raw email
X-Training-Sample: FICTIONAL PRACTICE EMAIL - made-up company and domains\
Return-Path: <payroll@maplewood-hr.example>\
Received: from mail.maplewood-hr.example (198.51.100.27)\
        by mx.maplewood.example; Tue, 22 Dec 2026 09:14:06 -0800\
Received-SPF: pass (mx.maplewood.example: domain of\
        payroll@maplewood-hr.example designates 198.51.100.27\
        as permitted sender) client-ip=198.51.100.27;\
Authentication-Results: mx.maplewood.example;\
        spf=pass smtp.mailfrom=payroll@maplewood-hr.example;\
        dkim=pass header.d=maplewood-hr.example;\
        dmarc=pass header.from=maplewood-hr.example\
From: "Maplewood Payroll" <payroll@maplewood-hr.example>\
Reply-To: payroll.update@freemail.example\
To: jordan@maplewood.example\
Date: Tue, 22 Dec 2026 09:14:00 -0800\
Subject: Action needed today: confirm your bank details

Hi Jordan,

Payroll closes at 5 PM today. Confirm your bank details or your
pay will be delayed.

  hxxp://maplewood-hr.example.verify-pay[.]example/login

