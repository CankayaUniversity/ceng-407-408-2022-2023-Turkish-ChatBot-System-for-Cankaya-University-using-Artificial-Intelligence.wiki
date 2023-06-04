***
***

# Contents

[1. INTRODUCTION](#1-introduction)

  * [1.1 Version Control](#11-version-control)

  * [1.2 Overview](#12-overview)

  * [1.3 Scope of the Document](#13-scope-of-the-document)

  * [1.4 Terminology](#14-terminology)

[2. FEATURES TO BE TESTED](#2-features-to-be-tested)

  * [2.1 Understanding Questions](#21-understanding-questions)

  * [2.2 Answering to the User](#22-answering-to-the-user)

  * [2.3 Responding in Time](#23-responding-in-time)

  * [2.4 User Satisfaction](#22-user-satisfaction)
 
  * [2.5 Working on Different Environments](#24-working-on-different-environments)

  * [2.6 Availability](#25-availability)

[3. FEATURES NOT TO BE TESTED](#3-features-not-to-be-tested)

[4. ITEM PASS/FAIL CRITERIA](#4-item-pass-fail-criteria)

  * [4.1  Exit Criteria](#41-exit-criteria)

[5. REFERENCES](#5-references)

[6. TEST DESIGN SPECIFICATIONS](#6-test-design-specifications)

  * [6.1 Understanding Questions](#61-understanding-questions)

    * [6.1.1 Subparts of Features to Be Tested](#611-subparts-of-features-to-be-tested)

        * [6.1.1.1 Understanding All Questions](#6111-understanding-all-questions)

        * [6.1.1.2 Understanding Despite Typos or Expression Disorder](#6112-understanding-despite-typos-or-expression-disorder)

    * [6.1.2 Test Cases](#612-test-cases)

  * [6.2 Answering to the User](#62-understanding-questions)

    > [6.2.1 Subparts of Features to Be Tested](#621-subparts-of-features-to-be-tested)

     > [6.2.1.1 Accuracy of Answers](#6211-accuracy-of-answers)

     > [6.2.1.2 Answer Changing](#6212-answer-changing)

    > [6.2.2 Test Cases](#622-test-cases)

  * [6.3 Responding in Time](#63-understanding-questions)

    > [6.3.1 Subparts of Features to Be Tested](#631-subparts-of-features-to-be-tested)

     > [6.3.1.1 Response Time](#6311-response-time)

    > [6.3.2 Test Cases](#632-test-cases)

  * [6.4 User Satisfaction](#64-understanding-questions)

    > [6.4.1 Subparts of Features to Be Tested](#641-subparts-of-features-to-be-tested)

     > [6.4.1.1 Sending Satisfaction Survey to the User](#6411-sending-satisfaction-survey-to-the-user)

    > [6.4.2 Test Cases](#642-test-cases)

  * [6.5 Working on Different Environments](#65-working-on-different-environments)

    > [6.5.1 Subparts of Features to Be Tested](#651-subparts-of-features-to-be-tested)

     > [6.5.1.1 Working on Web Browser](#6511-working-on-web-browser)

     > [6.5.1.2 Working on Devices](#6511-working-on-devices)

    > [6.5.2 Test Cases](#652-test-cases)

   * [6.6 Availability](#66-Availability)

    > [6.6.1 Subparts of Features to Be Tested](#661-subparts-of-features-to-be-tested)

     > [6.6.1.1 Availability to the User](#6611-availability-to-the-user)

     > [6.6.1.2 Availability by Time](#6611-availability-by-time)

     > [6.6.1.3 Load Managemen](#6611-load-management)

    > [6.6.2 Test Cases](#662-test-cases)

[7. DETAIL TEST CASES](#7-detail-test-cases)

[8. TEST RESULTS](#8-test-results)

[9. CONCLUSION](#8-conclusion)

***
***
# 1. INTRODUCTION

* ## 1.1 Version Control

| Version No | Description of Changes | Date        |
|------------|-----------------------|-------------|
| 1.0        | First Version         | April 6, 2023 |

* ## 1.2 Overview

Turkish Chatbot System For Çankaya University Using Artificial Intelligence that can provide users with information about the internship for the Computer Engineering Department. This chatbot will be based on frequently asked questions and will be able to process questions and answers in Turkish. The SRS document contained a description of the system's use case. The system will be tested according to these features in different scenarios.

* ## 1.3 Scope of the Document

The SRS document outlines the test plan for the system, which includes the use cases, requirements matrix, and design specifications. The upcoming sections will detail how the test cases will be carried out and what criteria will be used to evaluate their success

* ## 1.4 Terminology

| Acronym | Definition                        |
|---------|----------------------------------|
| SRS     | Software System Requirements     |
| SDD     | Software Design Document         |


# 2. FEATURES TO BE TESTED

The Features to be Tested section of this test plan outlines the specific criterias that will be used to evaluate the functionality and performance of Turkish Chatbot System for Çankaya University. In order to ensure that the chatbot meets expectations, a number of features will be tested. Each feature will be evaluated using a set of predefined test cases that will assess the chatbot's performance and identify any issues or areas for improvement. The goal of these tests is to ensure that the chatbot is functioning correctly, providing helpful information, and meeting the needs of its users. 

* ## 2.1 Understanding Questions
  The Turkish Chatbot for Çankaya University domain must be able to understand all Turkish questions asked. Even if the user asks multiple questions in one message or a typo has been made or variations in expressions. Understanding all kinds of Turkish questions is expected although questions are not related to Çankaya University domain.

* ## 2.2 Answering to the User
  The system must meet user requests by answering questions asked. It also can provide necessary links when necessary. After every “User Satisfaction Survey”, the system must check its responses.

* ## 2.3 Responding in Time
  The chatbot system must respond in a specific time domain since users may get bored or may think the chatbot will not answer due to systematic or network problems. 

* ## 2.4 User Satisfaction
  At the end of every conversation, the chatbot shall ask if the user is satisfied with the answer. If the user specifies that s/he is happy with the answer, the system will assume the answer was correct and meet the user's needs. If the user specifies that s/he is not happy with the answer, the system must answer with an updated response next time.

* ## 2.5 Working on Different Environments
  The chatbot system must work on different environments and devices since diversity on daily use technology devices and platforms are quite common.

* ## 2.6 Availability
  The system does not require any kind of information from its users. So, it provides service to all kinds of stakeholders like students, university staff and parents. Moreover, the system works 24/7 for service. So, users may ask questions everytime they want.

# 3. FEATURES NOT TO BE TESTED

Stress Testing: Performance of the chatbot under stressful conditions, such as a sudden surge in user traffic or unexpected server downtime will not be tested. So, behavior of the chatbot under different stress conditions such as how it behaves and whether it is able to recover quickly and continue providing a good user experience will not be determined.

Load Testing: The chatbot will not be examined under high loads of user requests. The system could have been tested with a large number of simultaneous user requests to determine how it responds and whether it is able to handle the load without crashing or experiencing performance issues.

Capacity Testing: The ability of chatbot to handle a high volume of user requests over an extended period of time will not be evaluated as well. The maximum capacity of the chatbot and whether it can maintain its performance over time without degrading or slowing down will not be determined.

Stability Testing: The stability of the chatbot under different conditions, such as varying user traffic or network connectivity issues will not be tested.  

Endurance Testing: The chatbot's performance will not be tested over an extended period of time, such as 24 or 48 hours. The system will not be tested to determine whether it can maintain its performance and stability over an extended period of use without experiencing any issues.

# 4.ITEM PASS/FAIL CRITERIA
In order for the project to be successful, it is expected to give an accurate and explanatory answer to the questions to be asked for the internship programs of the computer engineering department of Çankaya University.

* ## 4.1 Exit Criteria
* 100% of the test cases are executed.
* 95% of the test cases passed.
* All High and Medium Priority test cases passed.

# 5.REFERENCES

[1] [Software Requirement Specification (SRS)](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Turkish-ChatBot-System-for-Cankaya-University-using-Artificial-Intelligence/wiki/Software-Requirement-Specification-(SRS))

[2] [Software Design Document (SDD)](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Turkish-ChatBot-System-for-Cankaya-University-using-Artificial-Intelligence/wiki/Software-Design-Document-(SDD))

# 6.TEST DESIGN SPECIFICATIONS

* ## 6.1 Understanding Questions
>### 6.1.1 Subparts of Features to Be Tested
>#### 6.1.1.1 Understanding All Questions

Chatbot must be able to understand and answer all questions asked although questions are from different domains. To test this, a set of questions will be asked at the same time, and the chatbot's ability to respond to each question will be evaluated.

>#### 6.1.1.2 Understanding Despite Typos or Expression Disorder

Whether the chatbot is able to understand user questions despite typos or expression disorders will be tested. For that purpose, a set of questions will be asked with intentional typos or expression disorders, such as misspelled words or incorrect grammar. 

>### 6.1.2 Test Cases

In this section, Understanding Questions feature related test cases are listed.

| TC ID  | Requirements                                                                                         | Priority | Scenario Description                                     |
|--------|------------------------------------------------------------------------------------------------------|----------|----------------------------------------------------------|
| UQ_AQ  | The chatbot must be able to correctly understand the question its user is asking.                 | High     | The chatbot can understand all questions from different domains. |
| UQ_DT  | The chatbot should be able to correctly interpret the sentence written by the user, even if there is a typo or expression disorder in the sentence. | High     | The chatbot understands questions with typos.                   |


* ## 6.2 Answering to the User
>### 6.2.1 Subparts of Features to Be Tested
>#### 6.2.1.1 Accuracy of Answers

The system should provide correct answers to its users. Also, answers shall be up-to-date. So, this test case will evaluate whether the chatbot is providing accurate answers to user questions. To test this, a variety of questions can be asked of the chatbot and the responses can be compared to known correct answers. Any discrepancies or inaccuracies in the chatbot's responses should be documented and addressed.

>#### 6.2.1.2 Answer Changing

This test case will evaluate whether the chatbot is able to adjust its response if a user indicates that they are not satisfied with the initial answer. To test this, the chatbot can be asked a question and if the user indicates that they are not satisfied with the response, the chatbot should be able to provide a revised answer that better addresses the user's needs when the same question is asked.

>### 6.2.2 Test Cases

| TC ID  | Requirements                                                                                                    | Priority | Scenario Description                                            |
|--------|-----------------------------------------------------------------------------------------------------------------|----------|-----------------------------------------------------------------|
| AU_AA  | Chatbot must provide links related to provided answers.                                                        | High     | The chatbot must provide correct answers to users.                |
| AU_AC  | Chatbot must change its answers depending on user satisfaction.                                                | Medium   | The chatbot must adjust answers depending on the inputs given to the system. |


* ## 6.3 Responding in Time
>### 6.3.1 Subparts of Features to Be Tested
>#### 6.3.1.1 Response Time

This test case will evaluate the chatbot's response time, which refers to the amount of time it takes for the chatbot to provide a response after a user has asked a question. In the SRS document, it is specified as the chatbot system should respond in 7 seconds. To test this, a variety of questions will be asked to the chatbot and the time it takes for the chatbot to respond will be recorded. Any issues or delays in response time will be documented and addressed. 

>### 6.3.2 Test Cases

| TC ID  | Requirements                                                                                  | Priority | Scenario Description                                                         |
|--------|-----------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------|
| T_RT   | Chatbot must answer the asked questions in 7 seconds at most.                                | Medium   | After a user asks a question, the chatbot shall answer it under 7 seconds.      |


* ## 6.4 User Satisfaction
>### 6.4.1 Subparts of Features to Be Tested
>#### 6.4.1.1 Sending Satisfaction Survey to the User

The chatbot system will send a survey at the end of every conversation. To check if the chatbot system sends a survey, multiple conversations will be examined.

>### 6.4.2 Test Cases

| TC ID  | Requirements                                                                                                      | Priority | Scenario Description                                                         |
|--------|-------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------|
| US_SS  | After every conversation chatbot shall send a satisfaction survey to the user.                                  | High     | Chatbot must arrange its answer if the user specified s/he is not happy with responses. |


* ## 6.5 Working on Different Environments
>### 6.5.1 Subparts of Features to Be Tested
>#### 6.5.1.1 Working on Web Browser

The chatbot system shall work on web browsers. 

>#### 6.5.1.2 Working on Devices

The chatbot system shall work on different kinds of devices such as smartphones, laptops, computers and tablets. 

>### 6.5.2 Test Cases

| TC ID  | Requirements                                                                                                             | Priority | Scenario Description                                                                   |
|--------|--------------------------------------------------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------|
| W_WB   | The chatbot system must work on a web browser.                                                                           | High     | The chatbot system will be worked on different web browsers.                            |
| W_WD   | The chatbot system must be able to work on a smartphone, a laptop, a computer or a tablet which is connected to the internet using wireless or wired network connection. | High     | The chatbot system will be worked on different devices.                                 |

* ## 6.6 Availability
>### 6.6.1 Subparts of Features to Be Tested
>#### 6.6.1.1 Availability to the User

The chatbot system should be accessible to all users who wonder about Çankaya University.

>#### 6.6.1.2 Availability by Time

The chatbot system should be accessible 24 hours a day.

>#### 6.6.1.3 Load Management

The chatbot needs to be capable of managing several conversations at once.

>### 6.6.2 Test Cases

| TC ID  | Requirements                                                                                         | Priority | Scenario Description                                                         |
|--------|------------------------------------------------------------------------------------------------------|----------|------------------------------------------------------------------------------|
| A_AU   | Chatbot system shall require no status such as a student or a professor.                           | Low      | Chatbot system can be used by all types of users.                             |
| A_AT   | Chatbot must be available for 24 hours every day.                                                  | High     | Chatbot shall be tested during the day.                                       |
| A_LM   | The chatbot must be able to handle multiple conversations simultaneously.                           | High     | The system shall manage conversations with more than one user at the same time. |


# 7.DETAIL TEST CASES

| TC ID  | UQ_UA                                                    |
|--------|---------------------------------------------------------|
| Purpose                  | The user's question must be understood correctly by the chatbot. |
| Requirements             | The chatbot must be able to correctly understand the question its user is asking. |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                | - [A01] Connect to the web application.
 || - [A02] Submit the question.
 || - [V01] Wait for the answer.                               |
| Cleanup                  | Close the web application.                              |

| TC ID | UQ_DT                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | Understanding questions with typo or expression mistake. |
| Requirements             | The chatbot should be able to correctly interpret the sentence written by the user, even if there is a typo or expression disorder in the sentence. |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                | [A01] Connect to the web app.
| | [A02] Submit question.
| | [V01] Wait for the answer.                                  |
| Cleanup                  | Close the web application.                              |

| TC ID | AU_AA                                                   |
|-------|---------------------------------------------------------|
| Purpose                  | The chatbot should send a link to the user's question. |
| Requirements             | Chatbot must provide links related to provided answers. |
| Priority                 | Medium                                                  |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               | UQ_UA, UQ_DT                                            |
| Setup                    | Web application must be provided.                       |
| Procedure                | [A01] Connect to the web application.
| | [A02] Submit question.
| | [A03] Get the answer to the question asked.                |
| Cleanup                  | Close the web application.                              |

| TC ID | AU_AC                                                   |
|-------|---------------------------------------------------------|
| Purpose                  | The chatbot shall update its answers.                  |
| Requirements             | Chatbot must change its answers depending on user satisfaction. |
| Priority                 | Medium                                                  |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               | UQ_UA, UQ_DT                                            |
| Setup                    | Web application must be provided.                       |
| Procedure                | [A01] Connect to the web application.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| | [A04] Get the answer to the question asked.
| | [A05] Answer satisfaction survey.
| | [A06] Open a new conversation with chatbot.
| | [A07] Ask the same question.
| | [A08] Wait for an answer.
| | [V01] Get the answer.
| | [V02] Check response.                                     |
| Cleanup                  | Close the web application.                              |

| TC ID | T_RT                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | Answering questions within 7 seconds.                  |
| Requirements             | Chatbot must answer the asked questions in 7 seconds at most. |
| Priority                 | Medium                                                  |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web application must be provided.                       |
| Procedure                | [A01] Connect to the web app.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| | [V01] Check response time.                                |
| Cleanup                  | Close the web application.                              |

| TC ID | US_SS                                                   |
|-------|---------------------------------------------------------|
| Purpose                  | Getting feedback.                                       |
| Requirements             | After every conversation chatbot shall send a satisfaction survey to the user. Chatbot must arrange its answer if the user specified s/he is not happy with responses. |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                |  [A01] Connect to the web app.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| Cleanup                  | [A04] Get the answer to the question asked.
| | [A05] Answer satisfaction survey.
| | [A06] Open a new conversation with chatbot.
| | [A07] Ask the same question.
| | [A08] Wait for an answer.
| | [V] Get the answer.                                        |

| TC ID | W_WB                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | Users can access the Çankaya University Chatbot System. |
| Requirements             | Chatbot system must work on web browser.               |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                | 
| [A01] Connect to the web application.                     |
| Cleanup                  | Close the web application.                              |

| TC ID | W_WD                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | Increasing accessibility.                              |
| Requirements             | The chatbot system must be able to work on a smartphone, a laptop, a computer or a tablet which is connected to the internet using wireless or wired network connection. |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                | [A01] Connect to the web app.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| | [A04] Get the answer to the question asked.
| Cleanup                  | Close the web application.                              |

| TC ID | A_AU                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | Providing chatbot to all kinds of users.                |
| Requirements             | Chatbot system shall require no status such as a student or a professor. |
| Priority                 | Low                                                     |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                | [A01] Connect to the web app.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| | [A04] Get the answer to the question asked.
| Cleanup                  | Close the web application.                              |

| TC ID | A_AT                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | Providing flexibility on a time basis.                  |
| Requirements             | Chatbot must be available for 24 hours every day.       |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                | [A01] Connect to the web app.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| | [A04] Get the answer to the question asked.
| Cleanup                  | Close the web application.                              |

| TC ID | A_AT                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | Providing flexibility on a time basis.                  |
| Requirements             | Chatbot must be available for 24 hours every day.       |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web app must be provided.                               |
| Procedure                | [A01] Connect to the web app.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| | [A04] Get the answer to the question asked.
| Cleanup                  | Close the web application.                              |

| TC ID | A_LM                                                    |
|-------|---------------------------------------------------------|
| Purpose                  | The chatbot needs to be capable of managing several conversations at once. |
| Requirements             | The chatbot must be able to handle multiple conversations simultaneously. |
| Priority                 | High                                                    |
| Estimated Time Needed    | Under 10 seconds                                       |
| Dependency               |                                                         |
| Setup                    | Web application must be provided.                       |
| Procedure                | [A01] Start a conversation with chatbot with multiple devices at the same time.
| | [A02] Submit question.
| | [A03] Wait for the answer.
| | [A04] Get the answer to the question asked.
| Cleanup                  | Close the web application.                              |

# 8.TEST RESULTS

Quality Rating Scale:
The Quality Rating Scale is a method used to evaluate the quality of the answers provided by the chatbot. This scale allows for a more detailed assessment by considering specific criteria that contribute to the overall quality of the responses. Each criterion can be assigned a rating based on the following scale: 

- Poor: The chatbot's answers are significantly deficient in terms of accuracy, relevance, clarity, completeness, or helpfulness.
- Fair: The chatbot's answers have some shortcomings but also demonstrate certain aspects of accuracy, relevance, clarity, completeness, or helpfulness.
- Good: The chatbot's answers generally meet the expected standards in terms of accuracy, relevance, clarity, completeness, and helpfulness.
- Excellent: The chatbot's answers consistently surpass expectations, exhibiting high levels of accuracy, relevance, clarity, completeness, and helpfulness.

| User Question                              | Chatbot Answer (BERT)                                             | Duration | QRS       |
|-------------------------------------------|-----------------------------------------------------------------|----------|-----------|
| Staj kaç gün?                             | Staj süreleri ardışık 20 iş günüdür                               | 10 sec   | Excellent |
| Öğrenci kaydını nasıl sildiririm          | OİM’e başvurarak.                                                 | 10 sec   | Good      |
| Lisans sertifikamı kim imzalar?           | Rektör ve ilgili dekan/müdür tarafından imzalanır.                 | 10 sec   | Excellent |
| BB harf notu nedir?                       | 80-84 puana karşılık gelir.                                       | 10 sec   | Excellent |
| Matematik bölümü var mı?                  | Matematik bölümü %50 burslu kontenjan sayısı 12’dir.               | 10 sec   | Fair      |
| Hazırlık kaç yıl                          | Hazırlık eğitimi 1 yıldır                                          | 10 sec   | Excellent |
| Kütüphane hafta içi çalışma saati         | Kütüphane hafta içi çalışma saatleri 09.15-19.00 arasındadır.       | 10 sec   | Excellent |
| Kütüphane kaça kadar açık?                | Kütüphaneler resmi tatillerde kapalıdır.                           | 10 sec   | Fair      |
| Kütüphane saatleri nedir                  | Kütüphane hafta sonu çalışma saatleri 10.00-17.00 arasındadır      | 10 sec   | Good      |
| Yurtta tek kişilik oda fiyatı nedir        | 23 adet tek kişilik oda bulunmaktadır                              | 10 sec   | Fair      |
| bilgisayar mühendisliği telefon numarası  | ceng.cankaya.edu.tr                                               | 10 sec   | Good      |
| sınav evrakları kaç yıl saklanır          | beş yıl süreyle                                                   | 10 sec   | Excellent |
| eğitim ücreti nedir                       | eğitim ücretleri kayıt yaptırmadan önce ödenir                     | 10 sec   | Fair      |
| eğitim ücreti ne kadardır                 | ders kayıtları için öğrenci öğrenim ücretini ödemelidir            | 10 sec   | Fair      |
| ücret yıllık kaç tl                       | 55.445 tl’dir                                                     | 10 sec   | Excellent |
| servisler ücretli mi                      | Çankaya üniversitesi servisleri ücretsizdir                        | 10 sec   | Excellent |
| servis güzergahları nelerdir              | [Link](https://www.cankaya.edu.tr/duyuru/servis.php)               | 10 sec   | Good      |
| üni eğitim dili ne                        | Eğitim dili ingilizcedir                                           | 10 sec   | Excellent |
| not ortalamam 2.0 indirim alır mıyım       | öğrencinin                                                        | 10 sec   | Poor      |

# 9. CONCLUSION

Based on the application of the Quality Rating Scale (QRS) to evaluate the answers provided by the chatbot, the overall performance can be summarized as follows: 

Out of the 18 responses evaluated, the chatbot received the rating of "Excellent" in 9 cases. This indicates that the chatbot consistently provided exceptional answers, surpassing expectations and demonstrating a high level of performance. 

Additionally, the chatbot received the rating of "Good" in 4 cases, suggesting that it generally met the expected standards in terms of the evaluated criteria. While there may have been some minor areas for improvement, the chatbot's responses were generally of good quality. 

Furthermore, the chatbot received the rating of "Fair" in 4 cases, indicating that there were noticeable shortcomings in some aspects of the answers. These responses may have exhibited some deficiencies, highlighting the need for further refinement. 

Lastly, the chatbot received the rating of "Poor" in 1 case, signifying a significant deficiency in the quality of the answer. Immediate attention and improvement are required in this area. 

Overall, the chatbot demonstrated a commendable performance, achieving a majority of "Excellent" and "Good" ratings. However, the presence of some "Fair" and "Poor" ratings suggests areas that need further enhancement. By identifying the strengths and weaknesses revealed by the Quality Rating Scale, efforts can be directed towards addressing the shortcomings and improving the chatbot's performance. This will ensure that users receive high-quality responses, enhancing their overall experience with the chatbot.



