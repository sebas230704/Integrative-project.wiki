# Deliverable 1: Project Definition and Software Requirements Specification
## 1. Introduction
### 1.1. Purpose
This software aims to solve problems in event management, such as poor administration and conflicts between the client and the space supplier. But most importantly, the idea is to solve the problem of time, as this is one of the biggest issues when booking events. Therefore, this software would provide many spaces on a single page to make it easier to find the perfect place at the perfect time.

### 1.2. Scope
Eventix. This software will enable you to book and manage events such as weddings or sweet sixteen. It will solve the problem of poor event management and the long time that it would take to find a space. This software will create a friendly relationship between the client and the space provider, and it will also allow the space provider to be flexible because this page will contain a section where you can see what is negotiable and what is not (e.g. the price). This software would be free to use as a web page in all browsers.

### 1.3. Product Overview
1.3.1. Product Perspective
a) Our system establishes seamless connections with external components through various system interfaces. For instance, it interfaces with a payment processing system to ensure secure and reliable handling of transactions. By integrating with this external system, our platform enables users to make payments for their event reservations conveniently. This integration ensures that financial information is transmitted securely and that transactions are processed efficiently.

Furthermore, our system interfaces with a calendar system that optimizes event scheduling. This integration allows event organizers to efficiently manage dates and availability, ensuring a smooth planning process. Additionally, we've designed a user management system interface that effectively stores and manages customer information. This ensures that reservation and user data are handled in a structured and organized manner.

In line with collaboration, a dedicated supplier system interface is in place. This interface streamlines interactions with external service providers, allowing event organizers to seamlessly coordinate auxiliary services such as decorations and catering. Through these system interfaces, our platform becomes an integrated solution for event planning, offering users a comprehensive experience that covers various aspects of their events.

b) Our system will comprise a range of interactive features. These will encompass a 'join-in' portal, a registration gateway, a search and exploration tool for discovering diverse events, a calendar display for tracking reservations, a means of communicating with moderators, a gateway to the homepage, a profile viewing option, and a channel for communicating with suppliers. Additionally, our system will incorporate several sections offering insights into our company. Notably, we will introduce functionality for submitting and managing event booking requests. This feature may involve a form for event-specific details such as attendee count, food preferences, and more. To ensure security, we may also implement a dedicated pathway for online payments.

c) Our system interfaces with various hardware devices to provide a seamless user experience. Users can interact with our system through web browsers on phones and computers, using a standard web navigator. Additionally, our system is designed to support interactions with external hardware components, such as printers and credit card readers. For instance, it can interact with printers to generate and print event-related documents, such as confirmations or invoices. Furthermore, our system accommodates credit card readers for processing payments securely and efficiently. These hardware interfaces enhance the versatility of our platform, allowing users to manage events conveniently and conduct transactions with ease.

d) Our system interfaces with various software components to deliver an optimal user experience. The core of our software interactions is facilitated using APIs. These APIs serve as the primary conduits for seamless connections, enabling integration with external systems. For instance, our system harnesses APIs to establish a secure link with payment processing systems, ensuring reliable and efficient transaction handling.

Furthermore, we have implemented APIs to facilitate social media integration. This empowers users to effortlessly share their events across their preferred social platforms, extending the reach of our platform's offerings.

To efficiently manage and store data, our system leverages Django, a powerful framework that offers an Object-Relational Mapping (ORM) system. This ensures a robust connection to the database, enabling smooth operations such as event creation, reservation management, and user data storage.

In addition, our system extends its capabilities to external suppliers by providing dedicated APIs. These APIs allow suppliers to interact seamlessly with our platform, offering their services and managing event-related offerings.

e) Communication interfaces play a pivotal role in ensuring seamless interactions within our platform. At the heart of our communication system lies the use of HTTPS, a secure protocol that guarantees safe data transmission over the web. This fundamental layer of security underpins all interactions within our platform.

In addition, our system establishes essential communication links between various software components. These components include our software interfaces, such as APIs for social media integration and payments. These interfaces facilitate the exchange of data and commands, enabling our system to interact effectively with external services.

One of our primary objectives is to enhance communication between clients and suppliers. To achieve this, we are implementing real-time communication capabilities. This means that users can engage in live conversations with suppliers, fostering direct and efficient interactions. Additionally, when necessary, real-time communication with a moderator can be initiated to ensure smooth event coordination.

Furthermore, data interchange serves as a critical aspect of our communication framework. Recognizing that user engagement drives our platform, we ensure that information and actions taken by users are communicated seamlessly within our system. This enables us to maintain control and oversight of all activities on our platform.

f) Memory is a crucial component for ensuring the optimal functionality of our system. Considering that our system will be developed using Django, the recommended memory requirements are as follows:
● For a smooth operating system, it is advised to allocate a minimum of 2 GB to 4 GB of RAM. This range allows the system to handle multiple tasks and user interactions efficiently.
● In the case of a smaller-scale system, a minimum of 1 GB of RAM is sufficient.

g) User interactions with the system encompass a range of operations designed to enhance their experience. Users can perform operations such as registration, event search, event booking, communication with suppliers and moderators, form submission, sharing events on social media, rate events, and payment for their booked events.

Suppliers, on the other hand, possess operations that empower them to create new events, engage with fellow suppliers and clients, and promote their events on social media platforms.

To further facilitate effective management and user engagement, an administration panel will be provided. This panel will grant administrators the ability to efficiently create and delete events, monitor user interactions, and intervene if necessary. Additionally, administrators will have access to user chats, allowing them to maintain a safe and respectful environment. In situations where moderation is required, administrators will also have the capability to enforce necessary actions, such as banning users.

h) Ensuring broad accessibility is a priority for our system. The ability to seamlessly access our platform from both computers and mobile devices is paramount. Additionally, our website will be fully compatible with a range of web browsers, including Google Chrome, Microsoft Edge, Mozilla Firefox, and more.

To maximize inclusivity, our platform will primarily operate in English. This approach is designed to reach the widest possible audience and facilitate engagement across diverse user demographics. Our commitment to providing an adaptable and accessible experience underscores our dedication to user satisfaction.

### 1.3.2. Product functions
This system offers users the ability to seamlessly log in and sign up, granting access to a range of dynamic features for streamlined event management. Users can effortlessly book and manage diverse events. Facilitating enhanced communication between event organizers and suppliers, the platform ensures seamless coordination and customization. Additionally, there's a dedicated section where suppliers can engage additional services to elevate event quality. This comprehensive approach aims to provide efficient event coordination, effective communication, and enhanced event experiences. To have access to the majority of features of this website the user must join and define the role the user wants to play, such as organizer, supplier, etc.

### 1.3.3. User characteristics
Our system caters to a diverse user base. While accessible to all ages, it's likely to be most utilized by individuals over 20. We've designed an intuitive interface for both novice and tech-savvy users. Our platform's inclusivity extends to those with disabilities. Our aim is to provide valuable and accessible event booking for a broad spectrum of users.

### 1.3.4. Limitations
a) In Colombia there are a few regulations for sales, more specifically, online sales, that’s why we need to have all that in account in the moment of making the payment part of our platform.
b) Our system will be a web page, therefore, it won't have any important hardware limitations.
c) We anticipate two key interactions with external applications. The first arises when users wish to share their events on social media, necessitating interaction between our system and other platforms. The second critical interaction pertains to our payment section, which must seamlessly interact with banking systems. These interactions underscore the importance of effective communication and coordination with external applications to ensure a smooth user experience.
d) Our system will be equipped to handle concurrent operations efficiently. To illustrate, imagine one user engaging in a conversation with a supplier while another user is in the process of booking an event. Additionally, a user might be communicating with multiple suppliers simultaneously. Our well-defined architecture and processes ensure that these parallel operations seamlessly coexist, maintaining optimal functionality and user experience.
e) In our case, this page won’t have audit functions.
f) The control functions within our web page are integral components that facilitate a seamless event management experience. Suppliers will have the ability to hire personnel for their events and manage bookings associated with those events. Organizers, on the other hand, can efficiently book events while also having the flexibility to personalize certain aspects, such as event decorations. Furthermore, individuals seeking employment opportunities within the events industry will have their dedicated section, enabling them to showcase their skills and connect with potential employers among our suppliers.
g) We won’t need any signal handshake protocol.
h) In ensuring the quality and security of our system, we have implemented a clear security process that encompasses several aspects. Firstly, our platform integrates a secure payment system that adheres to industry standards, guaranteeing a safe transaction experience for users. Additionally, we prioritize data security by incorporating SSL certification, which encrypts communication between users and our platform.
To further emphasize transparency, we have dedicated sections for terms and privacy. These sections empower users to understand their rights and responsibilities before booking an event, fostering a trusted and informed user experience.
In extending quality assurance to our suppliers and external service providers, we're implementing a certification process. This process ensures that suppliers meet established standards, providing organizers with peace of mind when booking services, and giving suppliers confidence in hiring reliable service providers. By emphasizing security, transparency, and certification, we aim to create a platform that instills trust and delivers exceptional event experiences.
i) The criticality of the platform can emerge if the website encounters disruptions. Therefore, ensuring its continuous and effective operation becomes imperative. We need to vigilantly monitor the functionality of the website to promptly address any issues, aiming to maintain a seamless user experience.
j) In our scenario, the criticality of the platform can emerge if the website encounters disruptions. Therefore, ensuring its continuous and effective operation becomes imperative. We need to vigilantly monitor the functionality of the website to promptly address any issues, aiming to maintain a seamless user experience.
Our utmost priority is to ensure the security of transactions on our platform. To achieve this, we have devised a multi-layered approach to secure transactions between suppliers and clients. One key component of our strategy involves leveraging API integration to establish a secure connection between transactions and the banking process. This integration not only streamlines the payment process but also maintains a secure channel for the exchange of financial data.
Furthermore, the privacy and security of user information are paramount. To achieve this, we implement robust encryption measures to safeguard the personal and sensitive data of all users on our platform. This encryption extends to both data in transit and data at rest, ensuring that user information remains confidential and protected against unauthorized access.
In alignment with industry best practices, we also conduct regular security assessments and updates to stay ahead of potential threats. Our commitment to user data security drives us to adhere to stringent protocols and standards, enhancing the trust and
k) Our page doesn’t need to consider physical or mental considerations.

### 1.4. Definitions
API: Application Programming Interfaces. Mechanisms that enable two software components to communicate with each other using a set of definitions and protocols.
Database: Is an organized collection of structured information, or data, typically stored in a system.
Django: is a high-level python framework that encourages rapid development and clean, programmatic design.
HTTPS: Is a secure way to send data between a web server and a browser. It’s important to know that the s t the end of the word means “secure”.
Interface: A shared boundary across which two or more separate components of a computer system exchange information.
## 2. References
a) Our vision in matter of input/output format reduces to simple forms in which users can submit their data, such as personal information, or if pertinent, professional information regarding event management; and for output, we are looking for easy ways for users to find the information provided by other users, such as event locations and other. We are open to carry out user surveys to receive feedback on issues that can be fixed on the application.
b) This platform is developed in response to the growing demand for an efficient solution for the organization and management of events. Background on previous solutions and the deficiencies that are sought to be resolved can be found in this report issued on August 14, 2023
c) The platform addresses the difficulty of coordinating events efficiently, including managing invitations, confirmations, vendors, and communication with attendees. It also seeks to overcome the complexity of manually tracking event details and the lack of a unified system for event management.
d) The source code and system files should be saved in a git project with the project name. In addition, license documents, terms of use and a compilation file to run the program must be included.

## 3. Specific requirements
### 3.1. External interfaces
a) Forms
b) Gathering information from users
c) Written directly by the user’s keyboard
d) Timing: Any time we need to collect data (creating an account, posting an event, etc)
e) Data formats: Text and numbers
f) Relationships to other inputs/outputs: Later they are going to be displayed for other users to fetch them.

### 3.2. Functions
User Registration: Users must be able to register on the platform by providing basic information such as name, email address and password.
Login: Users must be able to log into their accounts using their credentials.
Event Creation: Organizers should be able to create new events by providing details like event name, date, time, location, and a brief description.
Event Search: Users should be able to search for events based on various criteria such as location, date, and event type.
Event Booking: Users should be able to book tickets for events they are interested in attending.
Supplier Interaction: Event organizers should be able to interact with suppliers to discuss event details and negotiate terms.
Payment Processing: The platform should support secure payment processing for event bookings.
User Profile: Users should have the ability to view and edit their profiles, including personal information and event history.
Communication: Users should be able to communicate with each other and with suppliers through the platform.
Event Management: Organizers should be able to manage their events, including sending invitations and tracking RSVPs.
Supplier Services: Suppliers should be able to offer additional services for events, such as catering or decorations.
Event Promotion: Users should be able to promote their events on social media platforms.
User Reviews: Users should be able to leave reviews and ratings for events and suppliers.
### 3.3. Performance requirements
a) Response Time: The system should respond to user actions within 2 seconds to provide a smooth user experience.
b) Scalability: The system should be able to handle a large number of users and events simultaneously.
c) Availability: The system should be available 24/7 with minimal downtime for maintenance.
d) Security: The platform should ensure the security of user data and financial transactions.

### 3.4. Logical database requirements
a) The system should have a relational database to store user profiles, event details, bookings, messages, and reviews.
b) The database should be designed to efficiently retrieve and update data for various platform functions.
c) Data should be securely stored and encrypted to protect user privacy.

### 3.5. Software system attributes
a) Reliability: The system should be highly reliable, with minimal downtime and data loss.
b) Security: The platform should implement strong security measures to protect user data and financial transactions.
c) Usability: The user interface should be intuitive and user-friendly, catering to a diverse user base.
d) Performance: The system should perform efficiently, providing quick response times and scalability.
e) Maintainability: The system should be easy to maintain and update as needed.
f) Scalability: The platform should be designed to scale to accommodate a growing user base and increasing event volume.
g) Flexibility: The system should be flexible to accommodate changes and new features in the future.