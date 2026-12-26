---
name: Request for API access
about: Request for access to api.sunnah.com
title: 'Request for API access: Noor – Islamic AI Assistant
labels: ''
assignees: ''

---

* **Please tell us about yourself (include an email address):**
  My name is Asif Rahman, and I am the developer of Noor, an Islamic AI assistant currently under development in Bangladesh.
Email address: asif007rahman@gmail.com


* **Your purpose in using this API:**
 I am developing Noor, an Islamic AI assistant designed to help users explore Islamic knowledge through reliable and properly referenced Quran and Hadith sources.

I would like to integrate the Sunnah.com API into Noor to retrieve authentic Hadith information from recognised collections, including Sahih al-Bukhari, Sahih Muslim and other available collections.

The application aims to:

Retrieve Arabic and English Hadith texts.

Display collection names, book names and Hadith numbers.

Include available scholarly grading information and its attribution.

Provide accurate source references so users can verify the original Hadith.

Use retrieved Hadith evidence to support AI-generated answers.

Prevent the AI from inventing Hadith texts, references or authenticity grades.

The API will be accessed through our Node.js backend. API credentials will remain securely on the server and will not be exposed to the frontend or application users.

Noor is currently in development and testing. Our priority is to provide users with reliable Islamic information and transparent source attribution.



* **API rate limits:**

   * **Maximum requests per second: 1
   * **Maximum requests per day: 1,000

These limits should be sufficient for initial development, testing and a small number of users. We are happy to follow any rate limits recommended by your team.

* **Is your use case better served by having an offline dump of hadith data or programmatic API access?**
 Programmatic API access would be our preferred option because Noor needs to retrieve Hadith records dynamically based on users' questions.

However, we would also be interested in an authorised offline dataset if it is available and permitted for our intended use.



* **What are the languages in which would you like hadith data?**
 Arabic and English.

Arabic is essential as the original Hadith language, while English is required to make the content accessible to English-speaking users.



* **What programming language will your API client be in?**
 TypeScript / JavaScript (Node.js with Express).
