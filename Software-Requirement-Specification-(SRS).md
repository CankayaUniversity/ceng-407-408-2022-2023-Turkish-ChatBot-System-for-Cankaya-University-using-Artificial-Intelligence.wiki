***
***

# Contents

[1. INTRODUCTION](#1-introduction)

  * [1.1 Purpose](#11-purpose)

  * [1.2 Scope of Project](#12-scope-of-project)

  * [1.3 Overview of the Document](#13-overview-of-the-document)

  * [1.4 Glossary](#14-glossary)

[2. OVERALL DESCRIPTION](#2-overall-description)

  * [2.1 Product Perspective](#21-product-perspective)

    > [2.1.1 Development Methodology](#211-development-methodology)

  * [2.2 User Characteristic](#22-user-characteristic)

    > [2.2.1 Participants](#221-participants)

  * [2.3 Assumptions and Dependencies](#23-assumptions-and-dependencies)

[3. REQUIREMENTS SPECIFICATION](#3-requirements-specification)

  * [3.1 External Interface Requirements](#31-external-interface-requirements)

    > [3.1.1 User Interfaces](#311-user-interfaces)

    > [3.1.2 Hardware Interfaces](#312-hardware-interfaces)

    > [3.1.3 Software Interfaces](#313-software-interfaces)

    > [3.1.4 Communications Interfaces](#314-communications-interfaces)

  * [3.2 Functional Requirements](#32-functional-requirements)

  * [3.3 Performance Requirement](#33-performance-requirement)

  * [3.4 Software System Attributes](#34-software-system-attributes)

    > [3.4.1 Portability](#341-portability)

    > [3.4.2 Performance](#342-performance)

    > [3.4.3 Usability](#343-usability)

    > [3.4.4 Adaptability](#344-adaptability)

    > [3.4.5 Scalability](#345-scalability)

    > [3.4.6 Data Integrity](#346-data-integrity)
	
 * [3.5 Safety Requirement](#35-safety-requirement)

[4. REFERENCES](#4-references)

***
***
# 1. INTRODUCTION

This Software Requirements Specifications document outlines the functional and non-functional requirements for the Turkish Chatbot System, how participants interact with system ,as well as the constraints, assumptions, and dependencies that will affect its design and implementation. It is intended to serve as a guide for the development of the chatbot and ensure that the final product meets the needs of the stakeholders.

* ## 1.1 Purpose

  The purpose of the Turkish Chatbot System is to provide a natural language processing (NLP) based computer program that can simulate and   process human written conversation in Turkish language, in order to assist users of Çankaya University and improve their experience.

  The Chatbot will be able to understand and respond to Turkish language inputs, enabling users to communicate with it in a natural and intuitive way. By leveraging the latest advances in NLP, the Chatbot will be able to provide accurate and relevant responses to user queries, helping them to find the information they need and providing support for their activities at the university.

  The Chatbot will be designed to be user-friendly and accessible, with a clear and intuitive interface that allows users to easily interact with it. It will be available on a variety of platforms, including mobile devices and desktop computers, making it easy for users to access and use the Chatbot wherever they are.

  Overall, the Turkish Chatbot System is intended to provide a valuable tool for Çankaya University users, improving their experience and helping them to quickly and easily find the information they need.

* ## 1.2 Scope of Project

  The scope of this project is to develop a chatbot system that will assist people by providing information and answering questions related to Çankaya University in the Turkish language.It will be used by people interested in the university, such as students, faculty, staff, and members of the general public and will be a valuable resource for anyone interested in the university and its programs, services, and activities. It will provide a convenient and user-friendly way such as website or mobile app for users to get the information they need and will enhance the university's ability to serve its community.

  The project will also include the necessary testing and evaluation of the Chatbot to ensure that it meets the specified requirements and performs as intended. This will involve a combination of automated testing and manual testing, using a variety of test cases and scenarios to verify the functionality and accuracy of the Chatbot.
The project will be completed in a timely and cost-effective manner, within the constraints and assumptions outlined in the SRS document. The end result will be a functional and user-friendly Turkish chatbot system for Çankaya University. The actors in this System are the people and organizations who will interact with the Turkish Chatbot System. These are:

  The Chatbot: The chatbot system is the main actor in the project, as it is the computer program that will simulate and process human written conversation in the Turkish language. The chatbot system will be accessed by users through a user-friendly interface, such as a website or mobile app.
  
  Users: The users of the chatbot system are the people who will access and use the chatbot to ask questions and get answers about the university. Users may include students, faculty, staff, and members of the general public.
 
  The university: The university is an actor in the project, as it is the institution that will benefit from the chatbot system. The university will provide the content and information that the chatbot will use to answer users' questions.

  Other systems and technologies: The chatbot system may need to be integrated with other systems or technologies used by the university, such as databases or websites. These systems and technologies may be considered actors in the project, as they will interact with the chatbot system to provide information and support its functionality.

* ## 1.3 Overview of the Document

  The first part of the SRS Document provides an overview of the project, including its purpose, goals, objectives, and stakeholders. It also describes the scope of the chatbot system and the constraints and assumptions that will guide its development. The glossary section offers a list of terms and defintions that are relevant to the project. This can help ensure that all stakeholders and members of the development team have a common understanding of the key concepts and terminology used in the SRS document.

  The second part of the SRS Document furnishes important information about the chatbot system and its development, and help to ensure that the chatbot is developed and implemented in a way that meets the needs of the university and its users.

  The third part of the SRS Document provides a comprehensive and detailed description of the Turkish Chatbot including its features, performance, requirements and implementation plans. This part is a clear and detailed description of what the software must do and how it must do it. This helps the development team understand exactly what is expected of the software and ensures that they are working towards meeting those expectations.

* ## 1.4 Glossary
| TERM          | DEFINITION    |
|:-------------:|:-------------|
| Natural Language Processing (NLP)    | The branch of artificial intelligence that focuses on the interactions between computers and humans using natural language. |
| Chatbot    | A computer program that uses NLP techniques to simulate and process human written conversation.       |
| User interface | The means by which users interact with a computer program or system.  |
| Stakeholder | A person or group that has an interest in or is affected by the outcome of a project.  |
| Data set |  A collection of data used to train a machine learning model, such as the chatbot |
| User interface (UI) | The portion of a software application that is visible and interactive to the user  |
| End users | Individuals who will use the chatbot to access information about the university, including students, staff, and members of the general public.  |
| Agile |  Software development approaches that employ continual planning, learning, improvement, team collaboration, evolutionary development, and early delivery. |
| Software Development Kit (SDK) | It is an installable package which consists of several software development tools.  |
|  |   |
|  |   |

# 2. OVERALL DESCRIPTION

* ## 2.1 Product Perspective

  The product perspective for the Turkish Chatbot System for Çankaya University describes the stand-alone nature of the chatbot system and the ways in which it will be accessed and used by users. The chatbot will be developed and maintained as a standalone system, with its own user interface and natural language processing capabilities. Users will be able to access the chatbot through a variety of methods, including web-based interfaces, mobile apps, and voice-activated assistants.

  In terms of development and maintenance, the chatbot will be built using state-of-the-art natural language processing and machine learning technologies. This will enable the chatbot to understand a wide range of user queries and provide accurate and relevant answers in Turkish. The chatbot will also be regularly updated with new information and features to ensure that it remains accurate and up-to-date.

  The chatbot will also be integrated with the university's existing systems and technologies. For example, the chatbot will be able to access information from the university's website and databases to provide users with the most up-to-date and accurate information possible. This integration will also allow the chatbot to provide personalized recommendations and advice to users based on their individual needs and interests.

  > ### 2.1.1 Development Methodology

  The development methodology for the Turkish Chatbot System for Çankaya University will be based on a combination of agile software development methodologies and cutting-edge natural language processing and machine learning technologies. This approach will allow the development team to quickly and efficiently build and iterate on the chatbot, ensuring that it is able to meet the needs of users and provide accurate and relevant answers in Turkish.

  Regarding specific tools and technologies, the development team will use a range of software development tools and libraries to build and maintain the chatbot. This may include tools for natural language processing, machine learning, and data management, as well as tools for building user interfaces and integrating the chatbot with the university's existing systems and technologies.
The development process will follow a series of defined steps, beginning with the identification and analysis of user needs and requirements. This will involve gathering information from users, stakeholders, and subject matter experts to understand the types of questions and information that the chatbot will need to provide. This information will be used to define the scope and functionality of the chatbot, as well as to identify any potential challenges or limitations that may need to be addressed.

  Once the user needs and requirements have been defined, the development team will begin building the chatbot. This will involve designing and implementing the chatbot's user interface, natural language processing capabilities, and machine learning algorithms. The chatbot will also be trained on a dataset of frequently asked questions and answers to ensure that it can provide accurate and relevant responses to user queries.

  Throughout the development process, the chatbot will be regularly tested and refined to ensure that it is meeting the needs of users and providing accurate and relevant answers. This may involve conducting user testing to evaluate the chatbot's performance and gather feedback from users, as well as conducting internal testing to identify and address any issues or bugs.

  Once the chatbot has been developed and tested, it will be ready for deployment. This will involve integrating the chatbot with the university's existing systems and technologies, and making it available to users through a variety of channels, including web-based interfaces, mobile apps, and voice-activated assistants. The chatbot will then be regularly maintained and updated to ensure that it remains accurate and up-to-date.
      
     

* ## 2.2 User Characteristic

  The user characteristics for the Turkish Chatbot System for Çankaya University will include a wide range of individuals, including current and prospective students, faculty, staff, and members of the general public. These users may have varying backgrounds, skills, and experiences, but they will all have an interest in obtaining information about the university and its programs and services.
Some of the specific user characteristics that may be relevant to the chatbot system include:
Students: Current and prospective students at Çankaya University will be a primary target audience for the chatbot. These users will likely have a range of backgrounds and experiences, and may be seeking information on a wide range of topics, including departments, courses, internships, scholarships, and registration fees.

  Faculty: Faculty members at Çankaya University will also be able to use the chatbot to access information and resources related to their work. This may include information on departmental policies and procedures, research opportunities, and teaching resources.
Staff: Staff members at Çankaya University, including administrative and support staff, will be able to use the chatbot to access information and resources relevant to their roles. This may include information on human resources policies, IT support, and other resources and services available to staff.

  General public: Members of the general public who are interested in Çankaya University may also use the chatbot to access information about the university and its programs and services. This may include information on admissions, programs, events, and other aspects of the university.
Overall, the user characteristics for the Turkish Chatbot System for Çankaya University will be diverse and varied, reflecting the wide range of individuals who may use the chatbot to access information about the university.

  > ### 2.2.1 Participants

  Advisor: responsible for overseeing the development and deployment of the chatbot, including coordinating the work of the project team and ensuring that the project stays on track and within budget.
  
  Developers: responsible for designing, implementing and , documenting the chatbot, including selecting the appropriate NLP technology and appropriate method training the chatbot on the data set provided by Çankaya University and responsible for testing the chatbot to ensure that it functions correctly and provides accurate and up-to-date information to users.

  Çankaya University stakeholders: responsible for providing the data set for the chatbot and reviewing the chatbot's performance to ensure that it meets the university's needs and expectations.
End users: individuals who will use the chatbot to access information about the university, including students, staff, and members of the general public.

* ## 2.3 Assumptions and Dependencies

  Assumptions:
  
  *  The chatbot will be trained on a comprehensive and accurate data set provided by Çankaya University.

  *  The chatbot will be able to understand and respond to user questions in Turkish using NLP and language model technology.

  *  The chatbot will be accessible to users via a user-friendly interface, such as a website or mobile application.

  *  The chatbot will be able to provide accurate and up-to-date information to users in a timely manner.


  Dependencies:

  *  The chatbot's performance and accuracy will depend on the quality of the data set provided by Çankaya University.

  *  The chatbot's ability to understand and respond to user questions in Turkish will depend on the effectiveness of the NLP and language model technology used.

  *  The chatbot's usability and user satisfaction will depend on the design of the user interface.
  *  The chatbot's success will depend on its ability to meet the needs and expectations of Çankaya University stakeholders and end users.

# 3. REQUIREMENTS SPECIFICATION

* ## 3.1 External Interface Requirements

  > ### 3.1.1 User Interfaces

  This chatbot system can be worked on both android app and web browser. The user enters the question s/he wants to enter in the reserved textbox area and reads it from the chat screen reserved for reading the questions s/he wrote, and answers received from the artificial intelligence.

  > ### 3.1.2 Hardware Interfaces

  The product can work on a smartphone, a laptop, a computer or a tablet which can be connected to internet using wireless or wired network connection.

  > ### 3.1.3 Software Interfaces

  Programming language Python, HTML, CSS, JavaScript are mainly used during the development process of the platform. Android version 4.1 or higher software development kits (SDKs) will be used.


  > ### 3.1.4 Communications Interfaces

  The system may lead the users to another pages, that belongs to Çankaya University server in order to provide more knowledge relevant to the question of the user. 

* ## 3.2 Functional Requirements

  ![Use case diagram (2)](https://user-images.githubusercontent.com/115302406/206778020-f4c17285-9eee-48f6-8046-cdd8d7192a41.png)

  **Use Case Name:** ChatBot System Use Case

  **Use Case Number:** UC01

  **Primary Actor:** User

  **Secondary Actor:** AI

  **Use Case Description (Overview):**

  UC01 use case describes the process of a user, such as a parent, student, or staff member of the       Çankaya University, asking a question to the chatbot system. The AI receives the question and returns an answer to the user. After providing a response, the AI asks the user if they are satisfied with the answer or if they require further clarification. Depending on the response of the user, the AI adjusts its behavior accordingly in order to provide the most accurate and helpful information. This process allows for an interactive and personalized experience for the user, ensuring that their needs are met, and their questions are answered to the best of the AI's abilities.

  **Postconditions:** The user has an answer to the question.
  
  **Basic Flow:**
    
  - 1.1.  A user enters to the webpage of Çankaya University.
     
  - 1.2. The user sees a textbox on the webpage where they can ask a question to the AI.
  
  - 1.3.  The user asks a question to the AI by typing the question to reserved textbox space and    hits the “submit” button.
  
  -  1.4.  The AI receives the question and processes it semantically, using its natural language understanding capabilities to interpret the user's intent.
   
  - 1.5.  The AI generates an appropriate response to the user's question, which includes a text-based answer. <A1>
 
  - 1.6.  The AI asks the user if the answer satisfies the question.
  
  - 1.7.  The user answers the questions by clicking “yes” or “no” button. <A2> <A3>

  - 1.8. The AI continues to interact with the user and provide answers to their questions until they are satisfied or choose to end the conversation.

    - <A1 – The AI may provide a link to give more information related to the relevant topic. >

    - <A2 – The user clicks “yes” button. Then AI asks the satisfaction rate of the user on a scale of 1 to 5. >

    - <A3 – The user clicks “no” button. The AI prompts the user to ask another question or to provide further clarification on their original question. >

* ## 3.3 Performance Requirement

The minimum requirements required to use the Turkish Chatbot System, which was developed specifically for Çankaya University, in the most effective way are as follows:

**Web:** To use it on the web, it is sufficient to enter the Çankaya University website.

**Android:** Android 4.1 and higher


* ## 3.4 Software System Attributes

  > ### 3.4.1 Portability

The Turkish Chatbot System for Çankaya University is available 24/7 at www.cankaya.edu.tr.

  > ### 3.4.2 Performance

The Turkish chatbot system, which belongs to Çankaya University, is designed to answer questions about Çankaya University.

The chatbot must be able to correctly understand the question its user is asking.

The chatbot should be able to correctly interpret the sentence written by the user, even if there is a typo or expression disorder in the sentence.

It should return the most appropriate answer to the question asked to its user.

It is expected that the answer to the question asked will be returned in approximately 5-7 seconds.

  > ### 3.4.3 Usability

With the use of Çankaya University chatbot, you can easily start communication by typing the answers to all the questions you want to learn about Çankaya University in the chat section of the website.

  > ### 3.4.4 Adaptability

In the Turkish chatbot system, users can access what they are wondering about Çankaya University with the help of a chatbot, within the scope of updating the dataset so that they can answer the questions of Çankaya University with up-to-date information.

  > ### 3.4.5 Scalability

While calculating the scability of the application, a server planning will be made according to the traffic received by the site and the potential number that can use the site. As a result of this calculation, the most optimal result will be preferred and the application will be implemented.

  > ### 3.4.6 Data Integrity

One of the most basic goals is for the chatbot to correctly understand the question from its user.

Thus, the preprocessing part of nlp projects covers an important part.

* ## 3.5 Security Requirement

Security, which is the most important part of any software, is also of great importance for the chatbot system.

Like any software, the chatbot system may have security vulnerabilities.

As we discuss chatbot security, we'll begin the review with these questions:

1. What environment is used to build the chatbot?

2. Where is the chatbot hosted?

3. What are the security features of technology on which the chatbot is built?

The AI-based Turkish chatbot system developed specifically for Çankaya University does not authorize the user within itself, that is, it does not request any login before communicating with the chatbot, so there is no need for security scanning such as authentication and authorization that may occur.

There are many options for hosting chatbots, from public cloud to private cloud and on-premises (on-premises / on-premises). Special investigations will be made for these cases as well.

Using a Web Application Firewall (WAF) can protect websites from malicious traffic and malicious requests. It can help prevent bad bots from injecting malicious code into chatbot's iframe.

Starting a new chat every time, the user refreshes the page and assigning different session IDs can provide security in the privacy area.
The most important point is that there should be no security vulnerability on the basis of the platform on which the Turkish chatbot will be integrated.


# 4.REFERENCES

[1] IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.

[2] LIDDY, Elizabeth D. Natural language processing. 2001.

[3] https://botpress.com/blog/chatbot-security
***
***
[If you want to see our detailed Literature Review, you can click on here! ]()
***
***
