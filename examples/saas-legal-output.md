# /saas:legal — Sample Output

> **Product used for this example:** FormForge — a $49 form builder for Notion users

## Input Answers

1. **Company/product name:** FormForge (operated by Acme Tools LLC)
2. **Your location/jurisdiction:** United States, Delaware
3. **Product type:** SaaS app — web-based form builder that integrates with Notion
4. **Data you collect:** Email address, name, Notion workspace connection (OAuth), form submission data (which is user-generated content from the form creator's respondents), payment information (via Stripe)
5. **Third-party services:** Stripe for payments, Notion API for database integration, Vercel for hosting, PostHog for product analytics, Resend for transactional email
6. **Sell to EU users?** Yes
7. **Sell to California users?** Yes

---

## Generated Output

---

> **IMPORTANT DISCLAIMER:** These are template stubs for common legal document structures. They are NOT legal advice and NOT ready to use without review by a qualified attorney. Laws vary by jurisdiction and change frequently. Have a lawyer review all legal documents before publishing them on your product.

---

## DOCUMENT 1: PRIVACY POLICY

**Last Updated: [DATE — fill in before publishing]**

### 1. Introduction

FormForge is operated by Acme Tools LLC, a company registered in the State of Delaware, United States. This Privacy Policy describes how we collect, use, and protect your personal information when you use FormForge (the "Service").

This policy applies to all users of the Service, including form creators (our customers) and form respondents (people who fill out forms created with FormForge). If you are a form respondent, please note that the form creator is responsible for how they use the information you submit — this policy covers only how FormForge processes and stores that data.

### 2. Information We Collect

**Information you provide directly:**
- Name and email address (when creating a FormForge account)
- Payment information (processed by Stripe — we do not store credit card numbers)
- Notion workspace authorization (via OAuth — we access database schemas and write form responses)
- Form content you create (form fields, labels, logic rules, branding settings)
- Form submission data (responses submitted by people filling out your forms)

**Information collected automatically:**
- Usage data: pages visited, features used, forms created, submission counts (collected via PostHog)
- Device and browser information: browser type, operating system, screen resolution
- IP address and approximate location (country/region level)
- Cookies and similar technologies (see Section 7)

**Information from third parties:**
- Notion: workspace name and database schemas (accessed via Notion API with your explicit authorization)
- Stripe: payment confirmation and subscription status (we do not receive your full card number)

### 3. How We Use Your Information

We use your information for the following purposes:

- **To provide the Service:** Creating forms, connecting to your Notion databases, processing form submissions, storing form responses
- **To process payments:** Handling purchases and refunds via Stripe
- **To send transactional emails:** Account confirmation, password resets, payment receipts, and service notifications via Resend
- **To improve the Service:** Analyzing usage patterns to identify bugs, improve features, and understand how the product is used (via PostHog analytics)
- **To provide support:** Responding to your questions and troubleshooting issues
- **To comply with legal obligations:** Responding to lawful requests from authorities

We do not sell your personal information. We do not use your data for advertising. We do not send marketing emails unless you explicitly opt in.

### 4. Data Sharing and Third Parties

We share data with the following service providers, only to the extent necessary to operate the Service:

- **Stripe:** Payment information (name, email, payment method) — to process purchases and refunds — [Privacy Policy: https://stripe.com/privacy]
- **Notion:** Database schemas, form response data — to write submissions to your connected databases — [Privacy Policy: https://www.notion.so/privacy]
- **Vercel:** Application hosting — requests and IP addresses are processed through Vercel's infrastructure — [Privacy Policy: https://vercel.com/legal/privacy-policy]
- **PostHog:** Usage analytics data (anonymized where possible) — to understand how features are used — [Privacy Policy: https://posthog.com/privacy]
- **Resend:** Email address and name — to send transactional emails — [Privacy Policy: https://resend.com/legal/privacy-policy]

We may also share information if required by law, to protect our rights, or in connection with a merger or acquisition.

### 5. Data Retention

- **Account data:** Retained while your account is active and for 90 days after account deletion, after which it is permanently deleted
- **Form submission data:** Retained while your account is active. When you delete a form, associated submission data is deleted within 30 days. When you delete your account, all form and submission data is deleted within 90 days
- **Payment records:** Retained for 7 years as required for tax and accounting purposes
- **Analytics data:** Aggregated analytics data may be retained indefinitely. Individual-level analytics data is retained for 12 months

### 6. Your Rights

**If you are in the European Economic Area (GDPR):**
You have the right to:
- Access the personal data we hold about you
- Correct inaccurate personal data
- Delete your personal data ("right to be forgotten")
- Export your data in a portable format
- Object to processing of your personal data
- Restrict how we process your personal data
- Lodge a complaint with your local data protection supervisory authority

To exercise these rights, contact us at [FILL IN: privacy email address]. We will respond within 30 days.

**If you are in California (CCPA):**
You have the right to:
- Know what personal information we collect and how we use it
- Request deletion of your personal information
- Opt out of the sale of your personal information (note: we do not sell personal information)
- Not be discriminated against for exercising your privacy rights

To exercise these rights, contact us at [FILL IN: privacy email address].

### 7. Cookies

FormForge uses the following cookies:

- **Essential cookies:** Required for the Service to function (authentication, session management). Cannot be disabled.
- **Analytics cookies (PostHog):** Used to understand how features are used and to identify bugs. These can be disabled via your browser settings or our cookie preference center.

We do not use advertising cookies or third-party tracking cookies.

### 8. Security

We implement reasonable technical and organizational security measures to protect your personal data, including encryption in transit (TLS), secure authentication, and access controls for internal systems.

No system is 100% secure. While we take appropriate measures to protect your information, we cannot guarantee absolute security. If we become aware of a security breach that affects your personal data, we will notify you and relevant authorities as required by law.

### 9. Contact Information

For privacy-related inquiries:

- Email: [FILL IN: your privacy email address]
- Mailing address: [FILL IN: your business mailing address]

---

## DOCUMENT 2: TERMS OF SERVICE

**Last Updated: [DATE — fill in before publishing]**

### 1. Agreement to Terms

By accessing or using FormForge (the "Service"), you agree to be bound by these Terms of Service. If you do not agree to these terms, do not use the Service. Your continued use of the Service after any changes to these terms constitutes acceptance of those changes.

### 2. Description of Service

FormForge is a web-based form builder that integrates with Notion. It allows users to create forms that map to Notion database properties and automatically write form submissions as new entries in connected Notion databases. The Service includes a form builder, form hosting, Notion integration, and submission processing.

### 3. Account Terms

- You must be at least 18 years old to create a FormForge account
- You are responsible for maintaining the security of your account credentials
- You are responsible for all activity that occurs under your account
- One account per person unless you have purchased a plan that includes team accounts
- You must provide accurate and complete information when creating your account

### 4. Acceptable Use

You agree not to use FormForge to:

- Collect personal information from minors under 13 without verifiable parental consent (COPPA)
- Create forms that collect sensitive personal data (health records, Social Security numbers, financial account numbers) without appropriate legal basis and security measures
- Send spam or use forms for phishing, fraud, or deceptive purposes
- Distribute malware or malicious code through forms or form responses
- Violate any applicable law or regulation
- Reverse engineer, decompile, or attempt to extract the source code of the Service
- Resell or redistribute the Service without authorization
- Attempt to gain unauthorized access to other users' accounts or data
- Use the Service in a way that disrupts or degrades performance for other users

We reserve the right to suspend or terminate accounts that violate these terms.

### 5. Payment Terms

- Payment is processed by Stripe. By purchasing FormForge, you agree to Stripe's terms of service
- FormForge is sold as a one-time purchase with lifetime access to the plan you purchased
- "Lifetime access" means access for the commercial lifetime of the product (as long as FormForge is actively maintained and operated)
- Refund policy: [FILL IN — recommended: "30-day money-back guarantee. If you're not satisfied within 30 days of purchase, email us for a full refund. No questions asked."]

### 6. Intellectual Property

- FormForge, including its code, design, documentation, and branding, is the property of Acme Tools LLC
- You retain full ownership of all content you create using FormForge, including form designs and collected submission data
- We grant you a non-exclusive, non-transferable license to use the Service for its intended purpose
- Form respondents retain ownership of their submission data. As a form creator, you are responsible for how you use, store, and process respondent data

### 7. Disclaimers and Limitations of Liability

THE SERVICE IS PROVIDED "AS IS" AND "AS AVAILABLE" WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT.

FormForge relies on the Notion API to deliver form submissions. We are not responsible for Notion API outages, changes to the Notion API, or data loss caused by Notion's infrastructure.

IN NO EVENT SHALL ACME TOOLS LLC BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES ARISING FROM YOUR USE OF THE SERVICE. OUR TOTAL LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID FOR THE SERVICE.

### 8. Termination

- We may suspend or terminate your account if you violate these terms, with notice where practicable
- You may stop using the Service at any time
- Upon account termination, your form data and submission data will be retained for 90 days, after which it will be permanently deleted
- Your right to use the Service ends upon termination. Sections that by their nature should survive termination (including Intellectual Property, Disclaimers, and Limitations of Liability) will survive

### 9. Changes to Terms

We may update these Terms of Service from time to time. For material changes, we will provide at least 30 days' notice via email or a notice within the Service. Your continued use of the Service after the notice period constitutes acceptance of the updated terms.

### 10. Governing Law

These terms are governed by the laws of the State of Delaware, United States, without regard to conflict of law principles. Any disputes arising from these terms will be resolved in the courts of the State of Delaware.

### 11. Contact

For legal inquiries: [FILL IN: contact email for legal matters]

---

## DOCUMENT 3: COOKIE POLICY

### What Are Cookies

Cookies are small text files stored on your device when you visit a website. They help the site function properly, remember your preferences, and understand how you use the service.

### Cookies We Use

**Essential Cookies (Required)**
These cookies are necessary for FormForge to work. They handle authentication, session management, and security. They cannot be disabled without breaking the Service.

- `ff_session` — Maintains your login session
- `ff_csrf` — Protects against cross-site request forgery

**Analytics Cookies (Optional)**
We use PostHog to understand how features are used and to identify bugs. These cookies collect anonymized usage data. You can opt out of analytics cookies through our cookie preference banner or by configuring your browser to block third-party cookies.

- PostHog cookies — Track page views, feature usage, and session duration

### How to Control Cookies

You can control cookies through your browser settings. Most browsers allow you to block or delete cookies. Note that disabling essential cookies will prevent FormForge from functioning properly.

By using this site, you consent to our use of cookies as described here.

---

**Before publishing:**
1. Fill in all [FILL IN] placeholders with your actual information
2. Have a qualified attorney review, especially if you serve EU or California users
3. Update the "Last Updated" date when you publish
4. If you're using a cookie consent banner, ensure it actually blocks non-essential cookies until consent is given
5. Review annually or whenever your data practices change significantly
