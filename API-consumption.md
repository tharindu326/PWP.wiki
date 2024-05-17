# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
<h4>Introduction</h4><p>The developed client application is designed to efficiently manage user data and access control within an organization. Built with modern web technologies, the application provides a streamlined interface for users and administrators to perform essential tasks such as user registration, updates, access requests, and viewing access logs and permissions. The goal was to create a secure, user-friendly system that simplifies the management of user data and access permissions using FacePass which uses computer vision to control access permissions.</p><h4>Key Features</h4><ol><li><p><strong>User Registration</strong>:</p><ul><li>Allows users to register by providing their name and selecting their permission level.</li><li>Captures the user's image via webcam for profile creation.</li></ul></li><li><p><strong>User Deletion</strong>:</p><ul><li>Enables administrators to delete users by specifying their user ID.</li><li>Ensures outdated or unauthorized users are removed from the system.</li></ul></li><li><p><strong>User Update</strong>:</p><ul><li>Allows administrators to update user details, including name and permission level.</li><li>Maintains up-to-date user information and permissions.</li></ul></li><li><p><strong>Access Request</strong>:</p><ul><li>Users can request access by providing their user ID and capturing their image.</li><li>Allows users to select the desired permission level for their access request.</li></ul></li><li><p><strong>View Access Logs</strong>:</p><ul><li>Administrators can view access attempt logs for specific users by entering their user ID.</li><li>Detailed logs include access request ID, timestamp, outcome, and associated permissions.</li></ul></li><li><p><strong>View User Permissions</strong>:</p><ul><li>Administrators can view the permission levels assigned to specific users.</li><li>Provides transparency and helps manage user access control.</li></ul></li><li><p><strong>View Access Requests</strong>:</p><ul><li>Administrators can view all access requests made by specific users.</li><li>Facilitates monitoring and managing access requests efficiently.</li></ul></li></ol><h4>Resources and Methods Accessed by the Client</h4><p>The following table summarizes the resources and methods accessed by the client application:</p>


Endpoint | HTTP Method | Description
-- | -- | --
/identities | POST | Registers a new user by capturing their image and details.
/identities/<int:user_id> | DELETE | Deletes an existing user by their user ID.
/identities/<int:user_id> | PUT | Updates details of an existing user.
/access_request/<int:user_id> | POST | Requests access for a user by capturing their image.
/identities/<int:user_id>/access-logs | GET | Retrieves access logs for a specific user.
/identities/<int:user_id>/permissions | GET | Retrieves permission levels assigned to a user.
/identities/<int:user_id>/requests | GET | Retrieves access requests made by a specific user.
/access-log/<int:log_id> | GET | Retrieves details of a specific access log.
/access-request/<int:access_request_id> | GET | Retrieves access logs for a specific access request.
/identities/<int:user_id> | GET | Retrieves the profile of an existing user by their user ID.
/identities/name/<name:user_name> | GET | Retrieves users by name.
/face_pass/tos | GET | Renders the terms of service HTML page.
/face_pass/link-relations | GET | Renders the link relations HTML page.
/face_pass/profile | GET | Renders the profile HTML page.


<h4>Why We Built This Client</h4><p>The need for this client application arose from the requirement to have a streamlined, secure, and efficient way to manage user data and access control within the organization. Traditional methods of user management were cumbersome and prone to errors, often lacking the necessary security measures. This application addresses these issues by providing:</p><ul><li><strong>Improved Security</strong>: With secure API endpoints and data validation, the application ensures only authorized users can perform sensitive operations.</li><li><strong>Enhanced Usability</strong>: The user-friendly interface makes it easy for users and administrators to perform tasks efficiently.</li><li><strong>Comprehensive Management</strong>: From registration to deletion and access requests, the application covers all aspects of user management.</li><li><strong>Transparency</strong>: Detailed logs and permission views ensure that administrators have full visibility over user actions and permissions.</li></ul><h4>Conclusion</h4><p>The developed client application is a powerful tool for managing user data and access control. Its secure, intuitive interface and comprehensive features make it an essential solution for any organization looking to streamline their user management processes. The application not only simplifies administrative tasks but also enhances security and compliance within the organization.</p>
---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

![Untitled Diagram](https://github.com/tharindu326/PWP/assets/25040817/0daa2db2-87c8-4f2a-9384-fd808052010e)

<p>Here's a detailed table summarizing each use case and the corresponding API resources:</p>

Use Case | Description | API Resource
-- | -- | --
Register User | Allows users to register by providing their name, selecting their permission level, and capturing their image via webcam. | POST /identities
Delete User | Enables administrators to delete users by specifying their user ID. | DELETE /identities/<int:user_id>
Update User | Allows administrators to update user details, including name, permission level, and image. | PUT /identities/<int:user_id>
Request Access | Users can request access by providing their user ID, capturing their image, and selecting the desired permission level. | POST /access_request
View Access Logs | Administrators can view access attempt logs for specific users by entering their user ID. Detailed logs include access request ID, timestamp, outcome, and associated permissions. | GET /identities/<int:user_id>/access-logs
View User Permissions | Administrators can view the permission levels assigned to specific users. | GET /identities/<int:user_id>/permissions
View Access Requests | Administrators can view all access requests made by specific users. | GET /identities/<int:user_id>/requests
Retrieve User Profile | Administrators can retrieve user profiles by user ID. | GET /identities/<int:user_id>
Retrieve Users by Name | Administrators can retrieve users by name. | GET /identities/name/<name:user_name>
Read Terms of Service | The user can view the terms of service HTML page. | GET /face_pass/tos
Link Relations | The user can view the link relations HTML page. | GET /face_pass/link-relations
Read FacePass Profile Page | The user can view the profile HTML page. | GET /face_pass/profile

<p></p>


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>
---

![untitled_page](https://github.com/tharindu326/PWP/assets/25040817/873620aa-d1b0-4094-a235-8e3459bc9c9b)

![untitled_page](https://github.com/tharindu326/PWP/assets/25040817/1a2d7810-4bab-4ed5-98c8-855c55b331cc)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
It is a single page web application client. All screens can be accessed from any page.
![workflow_final](https://github.com/tharindu326/PWP/assets/25040817/8cff827b-2cbe-45bc-85b7-9eb234c2114f)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---
![Screenshot 2024-05-17 at 9 20 26 AM](https://github.com/tharindu326/PWP/assets/25040817/1b997dc4-81bf-4738-913d-7a31056fe08b)
![Screenshot 2024-05-17 at 9 20 19 AM](https://github.com/tharindu326/PWP/assets/25040817/5954efa4-3001-4cbd-b9e1-34f8b0a722da)
![Screenshot 2024-05-17 at 9 20 11 AM](https://github.com/tharindu326/PWP/assets/25040817/79c84512-8c05-4333-a326-18130f6e3c0d)
![Screenshot 2024-05-17 at 9 19 58 AM](https://github.com/tharindu326/PWP/assets/25040817/12c08f37-8bf1-489a-8fcf-0332db54edc7)
![Screenshot 2024-05-17 at 9 19 43 AM](https://github.com/tharindu326/PWP/assets/25040817/fd17bf91-45c7-4ca0-ab01-7a3871d8613b)
![Screenshot 2024-05-17 at 9 18 58 AM](https://github.com/tharindu326/PWP/assets/25040817/4ed729f7-e2ad-485b-a5d8-0e0f02d7c9e5)
---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: *Write your description here*

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| pytests update and test after integration | Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi) | 2h | 
| DL1,DL2,DL3,DL4 action points implementation and fixes|Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi)| 3h | 
| clean up pylint and generate utility functions outside app |Tharindu Muthukuda Walawwe (tharindu.MuthukudaWalawwe@student.oulu.fi)| 2h | 
|||| 
|||| 