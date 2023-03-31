***
***

# Contents

[1. INTRODUCTION](#1-introduction)

  * [1.1 Purpose](#11-purpose)

  * [1.2 Scope of Project](#12-scope-of-project)
 
  * [1.3 Glossary](#13-glossary)

  * [1.4 Overview of the Document](#14-overview-of-the-document)

  * [1.5 Motivation](#15-motivation)

[2. SOFTWARE ARCHITECTURE](#2-software-architecture)

  * [2.1 Class Diagram](#21-class-diagram)

  * [2.2 Data Flow Diagram](#22-data-flow-diagram)

  * [2.3 Activity Diagram](#23-activity-diagram)

  * [2.4 Sequence Diagram](#24-sequence-diagram)

[3. USER INTERFACE DESIGN](#3-user-interface-design)

[4. REQUIREMENTS MATRIX](#4-requirements-matrix)

[5. REFERENCES](#5-references)


***
***
# 1. INTRODUCTION
* ## 1.1 Purpose
  The purpose of this document is to outline the design of a chatbot system that is intended to assist people by providing information and answering questions about Çankaya University in Turkish. It aims to provide a clear understanding of the system's architecture and design for the project manager and stakeholders, as well as technical guidance for the development team.

* ## 1.2 Scope of Project
  Turkish Chatbot System is an artificial intelligence chatbot that can understand and answer user questions in Turkish. It does this by converting Turkish sentences into machine-readable queries, searching for relevant information in a database, and providing responses in natural language. The main goal of the project is to create a web API that offers this natural language query service. Additionally, sample web or mobile interfaces will be developed to showcase the API's use. The overall aim is to offer a quick and easy way for users to access information about Çankaya University and enhance the university's ability to serve its community.
 
* ## 1.3 Glossary
  | TERM          | DEFINITION    |
  |:-------------:|:-------------|
  | Chatbot    | A computer program that uses NLP techniques to simulate and process human written conversation.       |
  | Artificial intelligence (AI) | The ability of a computer or machine to perform tasks that typically require human-like intelligence|
  | Machine learning (ML) |  A type of AI that involves training a computer or machine to improve its performance on a specific task through experience, without explicitly programming it. |
  | Natural language processing (NLP)   | A type of AI that involves the ability to understand, interpret, and generate human language       |

* ## 1.4 Overview of the Document
  The SDD begins with an introduction to the project, including a description of the project's purpose, scope, and motivation for this project.

  In the second part, various diagrams is used to illustrate the design and architecture of the chatbot system, as well as the relationships between different components and how they interact.

  Third part ​describes the user interface of the sample applications.

  Final section of the document includes a cross reference that links components and data structures to the requirements specified in the Software Requirements Specifications document.

* ## 1.5 Motivation

  The need for the chatbot system arises from the fact that Çankaya University is a large and complex institution with a wide range of programs, services, and activities, and it can be challenging for users to find the information they need or to navigate the various resources that are available. The chatbot system will provide a single, convenient point of access for users to get the information they need, and will be able to handle a wide range of queries and requests for information.

  The benefits of the chatbot system will be numerous. For students, faculty, and staff, the chatbot will provide a quick and easy way to get the information they need, reducing the time and effort required to find and access resources. For members of the general public, the chatbot will provide a convenient way to learn about the university and its programs, services, and activities, making it easier for them to engage with the university and its community. Overall, the chatbot system will be an important resource for anyone interested in Çankaya University and its programs, services, and activities, and will enhance the university's ability to serve its community.

# 2. SOFTWARE ARCHITECTURE
* ## 2.1 Class Diagram

<p align="center">
  <img width="600" height="800" src="https://user-images.githubusercontent.com/109507959/210112979-1882bc94-23b8-4b1e-bfcc-58e043db5566.PNG">
  <p align="center">Figure 1: Class Diagram</p>
</p>

* ## 2.2 Data Flow Diagram
<p align="center">
  <img src="https://user-images.githubusercontent.com/104909907/210856229-15d7a163-d4fa-4eb2-b45e-6b55207825b9.png">
  <p align="center">Figure 2: Data Flow Diagram</p>
</p>

* ## 2.3 Activity Diagram

<p align="center">
  <img src="https://user-images.githubusercontent.com/90690325/210865551-4a3861e7-fd50-417d-a122-d569765007d7.png">
  <p align="center">Figure 3: Activity Diagram</p>
</p>

* ## 2.4 Sequence Diagram

<p align="center">
  <img src="https://user-images.githubusercontent.com/115302406/210111288-f8ccb846-9552-4677-99a9-c652a86c6d62.png">
  <p align="center">Figure 4: Sequence Diagram</p>
</p>


# 3. USER INTERFACE DESIGN

<p align="center">
  <img src="https://user-images.githubusercontent.com/104909907/229211846-515ba843-5fc0-4e04-845a-174994fa7e90.jpeg">
  <p align="center">Figure 5: User Interface</p>
</p>


# 4. REQUIREMENTS MATRIX

<p align="center">
  <img src="https://user-images.githubusercontent.com/115302406/210867354-28b1ff92-1b29-4964-b132-a5d49778f4e7.png">
  <p align="center">Figure 6: Requirement Matrix</p>
</p>

# 5. REFERENCES