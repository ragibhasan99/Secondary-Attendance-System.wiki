# Chapter 1

## 1.1 PURPOSE
Students from different universities and job holders from working places must need to give attendance. But what if they forget to bring their RFID card or lose their card? Here, we find the need to make our app, which can be used to allow give attendance by using the OTP method. The purpose of this app is to provide a reliable and efficient attendance management solution by integrating RFID technology with an OTP-based backup. It ensures attendance accessibility for students without their RFID cards, enhances convenience by offering an alternative via a mobile app-generated 4-digit OTP, and improves accuracy through automated digital recording. The system promotes security by restricting OTP generation to authorized users and supports real-time integration for seamless updates to the central database. Additionally, it fosters inclusivity by ensuring no student is penalized for not carrying their RFID card, making it a robust and user-friendly solution for academic environments.

## 1.2 INTENDED AUDIENCE
Workers from different institutions and students from various universities.

## 1.3 INTENDED USE
To help the users secure their attendance if they forgot or lost RFID.

## 1.4 PRODUCT SCOPE
The system can be used for educational institutions, offices, factories and manufacturing units, hospital and clinics, transportation and logistics, retail and customer service centers etc. Mostly institution which depends on attendance system for work flow.

## 1.5 RISK DEFINITION
As every software system, our system has some risks too:

I. Cyberattacks and data breaches may happen if we fail to secure data properly.

II. We are making our system by assuming every user is honest, but there might be some people who can use this emergency attendance system by staying in their home and try to misuse the system by sending their known ones to take unfair attendance. In short, incorrect entries or abuse of the system by users may happen.

III. System may face unauthorized access if our controls are weak.

IV. legal penalties may happen if we fail to comply with data protection regulations.

V. Bugs or technical issues might prevent to secure the system.

# Chapter 2

## 2.1 User Classes and Characteristics

Users of the attendance system can categorized into two classes:

I. Students from any educational institution as they need to ensure proper attendance for grading.

II. Employee from any office which mainly depends on attendance system to ensure the office is functioning properly.

III. Also, the institution who will be implementing the software in their organization facility.

## 2.2 User Needs

Addressing user needs is the main goal of software designing. We have mentioned some of the user needs below:

 

I. User can easily ensure their due attendance without the hassle of running into different place.

II. User can request OTP code and type the OTP code into device to mark the attendance

III. Users should receive clear error messages for invalid or expired OTPs and successful attendance submission

IV. Users should feel confident that their personal data (email, attendance records) is securely stored and protected.

V. Users should have access to help documentation or a FAQ section to assist with common issues.

VI. Users should be able to access the system through mobile devices for convenience.

## 2.3 Operating Environment
The operating environment section of your Software Requirements Specification (SRS) outlines the conditions under which the system will function. Here are some key components to consider:

A.    Hardware Requirements:

Client Devices:

Minimum specifications for devices accessing the system (e.g.,     smartphones, tablets, desktops).

Supported operating systems (e.g., Windows, macOS, Android, iOS).

System Devices:

RFID Scanner with keypad that’s connected to system database.

Server Specifications:

Minimum and recommended specifications for the server hosting the application.

B.    Software Requirements:

Operating Systems:

Supported server operating systems (e.g., Linux distributions, Windows Server).

Supported client operating systems for the application.

Web Browsers:

Supported browsers for web access

Database Management System (DBMS):

Specific DBMS and their versions.

Frameworks and Libraries:

Any specific frameworks or libraries required for front-end and back-end development

Network Requirements:

Required internet for users to interact with the system.

## 2.4 Constraints
The constraints section outlines the limitations or restrictions that may impact the design, development, and deployment of the system. Here are some common types of constraints you might consider for your RFID attendance system:

I. Integration Limitations: Restrictions related to integrating with existing systems.

II. Performance Constraints: Requirements for response times and system performance, such as maximum allowable time for OTP generation and attendance marking.

III. Data Protection Laws: Compliance with regulations regarding the handling of personal data.

IV. User Load: Limitations on the number of concurrent users the system must support (e.g., peak attendance times).

V. Authentication Requirements: Specific security measures for user authentication, such as mandatory use of strong passwords or two-factor authentication.

VI. Data Encryption: Requirements for encrypting sensitive data (e.g., emails, attendance records) during transmission and storage.

VII. Development Budget: Limitations on the financial resources available for development, which may affect technology choices and feature implementations.

VIII. Maintenance Costs: Ongoing costs associated with hosting, maintenance, and support.

IX. Network Infrastructure: Limitations based on the available network infrastructure in schools or campuses, such as bandwidth limitations.

## 2.5 Assumptions
The assumptions section outlines the conditions that are believed to be true for the project to proceed successfully. Here are some common assumptions you might consider for your RFID attendance system:

I. It is assumed that all users (students and employ) will have access to a functional email account to receive OTPs.

II. Users are expected to have basic technological proficiency to navigate the application.

III. The existing RFID hardware and infrastructure will be compatible with the new software system.

IV. It is assumed  that users will have reliable internet access when using the application to request OTPs and mark attendance.

V. It is assumed that all necessary security measures (e.g., firewalls, secure servers) will be in place to protect user data.

VI. Key stakeholders (e.g., school administration, IT department) will be available for feedback and guidance throughout the development process.

VII. It is assumed that there will be a structured process for managing any changes to requirements or scope, with adequate documentation and approval mechanisms.

# Chapter 3

## 3.1 FUNCTIONAL REQUIREMENTS

Functional requirement address how to system will serve the user needs. Below, we have include user side usage of the system.

As a student,
I want to generate a 4-digit OTP via a mobile app and input it into the RFID scanner with a keypad, so that I can record my attendance even if I don’t have my RFID card.

Confirmation:

l Students who have lost or forgot RFID Card can request for OTP code.

l Students input the OTP in RFID scanner with keypad to register their attendance.

## 3.2 NON FUNCTIONAL REQUIREMENTS

i. The system shall respond to user requests (e.g., OTP generation, attendance marking) within 3 seconds under normal operating conditions.

ii. The system shall support at least 100-200 concurrent users without performance degradation.

iii. The system shall achieve 99.9% uptime during operational hours.

iv.  The system shall be able to recover from failures within 5 minutes.

v. The system shall implement encryption (e.g., TLS) for data transmission and storage.

vi. The system shall ensure that user authentication adheres to best practices, including password strength and two-factor authentication.

vii.  The system shall have an intuitive user interface that requires no more than 3 clicks for users to mark their attendance after receiving the OTP.

viii. The system shall be designed to allow for easy updates and maintenance without significant downtime.

ix. The system shall be compatible with major web browsers and their latest versions.

x. The system shall be accessible on both desktop and mobile devices.

The system shall comply with relevant data protection regulations regarding user data handling and privacy.

















