# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The Facial Recognition for Access Control API is a specialized component designed for identity verification and access management using facial recognition technology. This API is used as part of a larger security and access control ecosystem, integrating with physical access systems like electronic door locks and surveillance cameras.

The primary function of this API is to process and match facial images against a stored database to authenticate individuals for access control. It does not manage the entire access control system but focuses on the crucial aspect of identity verification through facial recognition. In a broader architecture, this API would interact with other systems that manage user permissions, access logs, and physical control of access points.

For example, in a smart building setup, this API could be integrated with an overarching building management system. It would provide the facial recognition capabilities required for access, while the building management system handles user permissions, access scheduling, and physical security protocols.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: 
Central to the API, user profiles contain facial data and associated access permissions. They are essential for matching and authenticating users.
The core processing unit is Facial Recognition Engine that analyzes and matches facial images with stored profiles.
These are access requests from external systems (like door scanners) to authenticate a user based on their facial image.
Each user profile has associated permissions defining their access rights, which are checked upon each access request.
Records of all access attempts, storing details like time, user identity, and outcome (granted/denied).
Each User Profile is linked to specific Access Permissions.
Access Requests are evaluated by the Facial Recognition Engine, which references User Profiles.
All access attempts are recorded in Access Logs, linked to respective User Profiles.

![diagram](diagram.png)
---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 

### Secure Building Entry System (Client Use Case)

**Functionality:**
The functionality of the app in case of a Secure Building Entry System on the client side is to harness the physical security of office entry points using facial recognition. The entry system could also be used to mark attendance or allow access to secure systems.

**Web API Usage:**
* Image Capture and API Interaction: The system captures an image of the face as the employee approaches the entry point. It sends the image to your Facial Recognition API.
* Processing and Authentication: The API process the image matching with pre-stored facial profiles in its respective database drawing the inferences that the employee is being identified.
* Access Control Response: Once the API analysis for processing is done, then the response needs to be sent back to the entry system. The indication received in response would signify if the person is an employee/known identity i.e., has been recognized and authorized to enter/ marked attending, or not.
* Security Enforcement: If API proves that the person is an employee, door opens or marked attending. In case of unknown identity, access is denied. Upon that, security can be alerted so they can remain careful enough to stop any attempts of illegitimate entry.

**_Automated Attendance Tracking (Service Use Case)_**

**Functionality:**
This is a back-end service designed to automate the attendance tracking of employees, interfacing directly with the Facial Recognition API.

**Web API Usage:**
* Receiving Authentication Notifications: Once an employee is authenticated at the office entry point by the API, this service is triggered and notification is forwarded to the attendance service.
* Attendance Logging: The service, upon receiving the notification, accesses the API's logs or uses its user verification data to confirm the employee's identity and time of entry.
* Automated Record-Keeping: The attendance tracking system then records this information in the company's attendance database. This process occurs without the need for manual attendance marking, thus streamlining the process and reducing human error.


## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: There are several notable facial recognition APIs in the market that offer functionalities comparable to your system. These APIs are widely used across various industries for their robustness, accuracy, and advanced features. Some of these include:

### Microsoft Azure Face API

* _Functionality:_ Microsoft Azure Face API is a cloud-based service that provides a wide range of facial recognition capabilities. It includes functions such as face detection, face recognition, and facial analysis. The API can detect faces in images and videos, and it offers features like finding similar faces, verification, identification, and grouping of faces.

* _Type:_ This API can be classified as a CRUD RESTful API, as it typically follows the principles of Representational State Transfer (REST) in its design. It uses HTTP methods for operations like face detection and recognition.

* _Example Client:_ An example client for this API could be a mobile app used for secure access to a building. When a user's face is captured at the entry point, the app can use the Azure Face API to verify the user's identity and grant access if recognized.

### Amazon Rekognition

* _Functionality:_ Amazon Rekognition is a cloud-based computer vision service that offers a wide range of facial recognition and analysis capabilities. It can detect and recognize faces in images and videos, perform face comparison for identity verification, estimate attributes like age and gender, and even detect facial landmarks and emotions. Additionally, it offers features like object and scene detection.

* _Type:_ Amazon Rekognition can be classified as a pure RESTful API. It follows REST principles for interactions and uses HTTP methods for operations such as face detection, recognition, and analysis.

* _Example Client:_ An example client for Amazon Rekognition could be a security system for a retail store. When a person enters the store, cameras capture their face, and the Rekognition API is used to identify the person (if known) and monitor their actions within the store for security and customer experience purposes.

### Google Cloud Vision API

* _Functionality:_ Google Cloud Vision API is a cloud-based service that offers a wide range of image analysis capabilities, including facial recognition. It can detect faces in images, extract facial features, and analyze facial attributes such as emotion and gender. However, it does not provide facial recognition for identifying individuals for privacy reasons.

* _Type:_ Google Cloud Vision API can be classified as a pure RESTful API. It follows REST principles for interactions and uses HTTP methods for various image analysis operations.

* _Example Client:_ An example client for Google Cloud Vision API could be a social media platform that uses the API to detect and analyze faces in user-uploaded photos, providing users with features like automatic tagging and emotion analysis.

### IBM Watson Visual Recognition

* _Functionality:_ IBM Watson Visual Recognition is a cloud-based service that utilizes deep learning algorithms to analyze images and recognize scenes, objects, text, and other content. While it offers various image analysis capabilities, including face detection, it is known for its broader image recognition capabilities beyond facial recognition.

* _Type:_ IBM Watson Visual Recognition can be classified as a pure RESTful API, as it typically follows REST principles in its design and uses HTTP methods for image analysis operations.

* _Example Client:_ An example client for IBM Watson Visual Recognition could be a mobile app used for visual product search. Users can take a picture of a product, and the app uses the API to recognize the product and provide information or shopping links.

### Kairos Facial Recognition API

* _Functionality:_ Kairos offers a facial recognition API that can detect human faces in photos and images. It provides information on facial features as coordinates on the image. While it offers facial detection and verification capabilities, it also includes features like emotion analysis and digital identity verification.

* _Type:_ Kairos Facial Recognition API is likely a pure RESTful API, as it follows typical REST principles in its design. It uses HTTP methods for various operations, including facial detection and verification.

* _Example Client:_ An example client for Kairos Facial Recognition API could be a mobile app used for identity verification during user registration. The app captures a user's face and uses the API to verify their identity and grant access to the platform.

### OpenCV Facial Recognition

* _Functionality:_ OpenCV (Open Source Computer Vision) is a popular computer vision library known for its wide range of image processing and computer vision capabilities. While it's not a cloud-based service like the others, it provides tools for facial recognition and analysis. OpenCV can detect faces in images and videos, and it includes various facial recognition algorithms and tools.

* _Type:_ OpenCV can be classified as a library for computer vision and image processing. It provides a collection of functions and tools for face detection and recognition, but it's not a traditional API with remote endpoints like the cloud-based services.

* _Example Client:_ An example client for OpenCV could be a research project or a software application developed by computer vision researchers. They can use OpenCV's facial recognition capabilities to experiment with different face detection and recognition algorithms and build custom applications.

---


## Resources allocation
|             **Task**             |                               **Student**                               | **Estimated time** |
|:--------------------------------:|:-----------------------------------------------------------------------:|:------------------:|
|     Research on project idea     | Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi), shafin Salim (shafin.salim@student.oulu.fi)  |       1 hour       | 
| Design and plan the project idea | Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi), shafin Salim (shafin.salim@student.oulu.fi) |       1.5 hour       | 
|       Update the overview        | Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi)  |       30 min       | 
|   Main concepts and relations    | Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi)  |       40 min       | 
|             API use cases             | Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi), shafin Salim (shafin.salim@student.oulu.fi)  |       1.5 hr       |
|          Research on related works         | Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi), shafin Salim (shafin.salim@student.oulu.fi) |       2 hour       |