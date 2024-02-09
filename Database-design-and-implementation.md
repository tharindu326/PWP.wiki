# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
||||||| 
||||||| 
||||||| 

:pencil2: *Do not forget to include a diagram presenting the relations*


UserProfile Model

- Name: UserProfile
- Description: Represents a user's profile in the system, including their personal details and facial recognition data.

| Name              | Type           | Restrictions               | Description                                         | Characteristics    | Links                                        |
|-------------------|----------------|----------------------------|-----------------------------------------------------|--------------------|----------------------------------------------|
| id                | Integer        | None                       | The primary key for the user profile                | Unique, Autoincrement | Primary Key           |
| name              | String(50)     | Maximum length of 50       | The name of the user                                | None               | None                                         |
| facial_data       | LargeBinary    | None                       | Binary data for the user's facial recognition       | None               | None                                         |
| access_permissions| Relationship   | None                       | Links to AccessPermission model                     | None               | Foreign Key to AccessPermission.user_profile_id |
| access_requests   | Relationship   | None                       | Links to AccessRequest model                        | None               | Foreign Key to AccessRequest.user_profile_id |

AccessPermission Model

- Name: AccessPermission
- Description: Stores access permission levels assigned to user profiles.

| Name               | Type        | Restrictions               | Description                                       | Characteristics    | Links                                      |
|--------------------|-------------|----------------------------|---------------------------------------------------|--------------------|--------------------------------------------|
| id                 | Integer     | None                       | The primary key for the access permission         | Unique, Autoincrement | Primary Key           |
| user_profile_id    | Integer     | None                       | Foreign key to the UserProfile model              | None               | Foreign Key to UserProfile.id              |
| permission_level   | String(50)  | Maximum length of 50       | The level of permission granted                   | None               | None                                       |

AccessRequest Model

- Name: AccessRequest
- Description: Records each access request made by a user, including the outcome and timestamp.

| Name               | Type        | Restrictions                 | Description                                       | Characteristics    | Links                                      |
|--------------------|-------------|------------------------------|---------------------------------------------------|--------------------|--------------------------------------------|
| id                 | Integer     | None                         | The primary key for the access request            | Unique, Autoincrement | Primary Key           |
| user_profile_id    | Integer     | None                         | Foreign key to the UserProfile model              | None               | Foreign Key to UserProfile.id              |
| timestamp          | DateTime    | None                         | The date and time when the access request was made | Default (current timestamp) | None           |
| outcome            | String(50)  | Maximum length of 50         | The outcome of the access request                 | None               | None                                       |
| access_logs        | Relationship | None                        | Links to AccessLog model                          | None               | Foreign Key to AccessLog.access_request_id |

AccessLog Model

- Name: AccessLog
- Description: Keeps a log of details associated with access requests.

| Name                | Type         | Restrictions               | Description                                       | Characteristics    | Links                                      |
|---------------------|--------------|----------------------------|---------------------------------------------------|--------------------|--------------------------------------------|
| id                  | Integer      | None                       | The primary key for the access log                | Unique, Autoincrement | Primary Key           |
| access_request_id   | Integer      | None                       | Foreign key to the AccessRequest model            | None               | Foreign Key to AccessRequest.id            |
| details             | String(255)  | Maximum length of 255      | Descriptive details about the access log          | None               | None                                       |

Diagram

For the visual diagram, you can use online tools like dbdesigner.net, Lucidchart, or dbdiagram.io to create an ER (Entity-Relationship) diagram that visualizes the relationships between these models. Remember to:

1. Represent each model as an entity with its attributes.
2. Use lines to connect entities where foreign keys define relationships.
3. Indicate primary keys, unique constraints, and foreign key relationships.
4. Include the attributes' types and any special characteristics (like default values or restrictions).

Once you have created the diagram with the given tools, you'll have a visual representation of your database schema that matches the information provided in your models.


---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 