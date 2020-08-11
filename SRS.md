
# SOFTWARE REQUIREMENT SPECIFICATION FOR Hospital Review System


### Prepared by

Ankur Saha-1620753642

Ria Sarkar-1620576042

Afshaan Md. Shaan- 1620910642

Sadman Sakib- 1620676042


### Proposed to

Dr. Md. Musfique Anwar



## Table of Contents

### 1.	Introduction

1.1. Purpose

1.2	. Intended Audience

1.3	. Intended Use

1.4	. Product Scope

1.5	. Risk Definition

### 2. Overall Description

2.1. User Classes and Characteristics

2.2. User Needs

2.3. Operating Environment

2.4. Constraints

2.5. Assumptions and Dependencies

### 3. Requirements

3.1. Functional Requirements

3.2. Non-functional Requirements

3.3. Platforms


 
## SRS Outline

### 1.	 Introduction
### 1.1.	Purpose
•	The Software is for the automation of Hospital Review

•	It maintains two levels of users

(1) Admin Level

(2) User Level
•	Providing Doctors overview and review from other users.

•	User can provide their Opinion and review in front of audience.

•	Providing Doctors overview and review from other users.

•	Providing Nearby available doctor status and hospital location.

•	Providing Top Health News, Ranging depends on satisfaction level.


### 1.2.	Intended Audience
This Software Requirements document is intended for: 


	Developers who can review project’s capabilities and more easily understand where their efforts should be targeted to improve or add more features to it (design and code the application – it sets the guidelines for future development). 


	Project Admin can add their data in server and control the whole users.


	End Users (not allowed for below 18) of this application who wish to read and they can share their experience, also they can add a number like a score which ensure their satisfaction level.


### 1.3.	Intended Use

This web application is a platform where patient or attendant provide their satisfaction level in front every user. They can share their experience in a text message in review section.  So, people can get best available nearby doctors easily. Any unethical, unusual comment will be hidden by admin panel, admin panel will monitor every comment which will give a better experience to the users.

### 1.4.	Product Scope

 The product scope can be defined as the features and functions that characterize a product. In the case of a service, product scope focuses on the actual tasks and responsibilities of the personnel delivering the service, also focuses on how it works, how it is physically made and how it can be improved in future iterations.

Features and Function: 

•	It mainly has two features. One for admins(developer) and another one for users (patients and attendant).

•	It has Feedback mechanism, so that patients or users can give their feedback in a text message or they can rate in number.

•	24 X 7 availability. 


Actual Tasks and Responsibilities: 

•	Secure registration and profile management facilities for the patients and attendant.

•	Adequate searching mechanisms for easy and quick access to find out nearby hospitals and doctors.

•	Strategic data and graphs for hospitals about their services.

•	Maintaining database of regular user of different needs.

•	Secure access of confidential data (user’s details).

•	Administrators are responsible for internal affairs like add data in server and delete any irrelevant comment of the users. 
  

### 1.5.	Risk Definition

Risk in healthcare comprises the clinical and administrative systems, processes, and reports employed to detect, monitor, assess, mitigate, and prevent risks.



 
### 2.	Overall Description

### 2.1. 	User Classes and Characteristics

User: Admin

•	Functions: The Administrator is the super user and has complete control over all the activities that can be performed. The application notifies the administrator of all reviews and if their unethical issues then the administrator can reject them. 

	Approving/Reject Comment

	Add Data

	Manages the list of Hospital, Doctors, and their location


User: Users

•	Functions:  

	Login/ Signup

	Add/ Delete Comment (with Picture)

	Doctor’s review


User: Visitors

•	Functions:
  
	Signup

	Only View


User characteristics	

•	The user should be familiar with new web application.

•	The user should be familiar with the Internet.


### 2.2.	User Needs

User needs are the needs that a user has of a service, and which that service must satisfy for the user to get the right outcome for them.
Services designed around users and their needs:
are more likely to be used help more people get the right outcome for them - and so achieve their policy intent cost less to operate by reducing time and money spent on resolving problems


### 2.3.	Operating Environment

This website shall operate in all famous browsers, for a model we are taking Microsoft Internet Explorer versions 7.0, 8.0 and 9.0.


### 2.4.	Constraints

•	There is no maintainability of back up so availability will get affected. 

•	Limited to HTTP/HTTPS.

•	No multilingual support.


### 2.5.	Assumptions and Dependencies

It is assumed that alumni data will be made available for the project in some phase of its completion. Until then, test data will be used for providing the demo for the presentations. It is assumed that the user is familiar with an internet browser and also familiar with handling the keyboard and mouse.


Since the application is a web-based application there is a need for the internet browser. It will be assumed that the users will possess decent internet connectivity.


### 3. Requirements

### 3.1.	Functional Requirements:

### 1.	Sign in:

As a User

I want to sign into a hospital review system

So that, I can create an account in the Hospital Review System.

### Confirmation/Acceptance:

o	Users need to give a username and password.

o	Users also need to confirm the password.

o	If the password is wrong, a message will appear with “Password mismatched”.

### 2.	Login:

As a User

I want to log into a Hospital Review System

So that, I can Access my reviews I can add or delete my reviews from the system.

### Confirmation/Acceptance:

o	Users need to input username and password

o	If the password is wrong, a message will appear with “Password mismatched”.

### 3.	Search Hospital:

As a User

I want to search Hospital

So that, I can find a best hospital easily.

### Confirmation/Acceptance:

o	User can search in multiple ways.

o	User can choose any option and will get an input keyword option to search the way he/she chooses.

o	The hospital list will appear with the hospital information and also availability.

### 4.	Add Hospital:

As a User

I want to add hospital

So that, I can store the hospital information that can be useful for others.

### Confirmation/Acceptance:

o	User can add hospital information(approval needed from admin).

o	The Hospital information will contain hospital name, address, Established date, ICU seat available or not, Number of Cabin, Registered Number(if known), number of Doctors and departments.

o	The hospital id will automatically be generated by the system.


### 5.	Report Hospital:

As a User

I want to report hospital

So that, I can delete request to admin (if this not available) that can be useful for others.

### Confirmation/Acceptance:

o	User can delete hospital information(approval needed from admin).

### 6.	Edit Hospital:

As a User

I want to change hospital information.

So that, others will be benefitted it after publishing.

### Confirmation/Acceptance:

User can edit hospital information(approval needed from admin).


### 7.	Available Hospital List (in a selected area):

As a User

I want to check the hospital list in an area

So that, I can know the list of hospital information which near to me or in my selected location. 

### Confirmation/Acceptance:

Hospital list function will show all the nearest hospital with hospital information on a list.

### 8.	invite Member:

As a User

I want to invite my friends

So that, other people can access the hospital management system.

### Confirmation/Acceptance:

•	User can invite a member with the member email and phone number.

•	The invited member id will automatically be generated by the system when he/she signed up.

### 9.	Report Member:

As a User

I want to report against any users

So that, I can report if it goes against community standard.

### Confirmation/Acceptance:

•	User can report a member and they can give a comment why users want to report.

### 10.	profile

As a User

I want to edit my information.

So that, I can change my verified number, or name (for 3 times).

### Confirmation/Acceptance:

•	profile option will help to maintain the system easily.

•	This function will store user’s information.

### 11.	feedback

As a User

I want an about option

So that, I can give suggestion and I want to share my thoughts.

### Confirmation/Acceptance:

•	This function will send suggestion, opinion, problems, thought from users about the system.

•	There will be an email address for users support.

### 12.	About

As a User

I want an about option

So that, I can show information about this system and collaborators.

### Confirmation/Acceptance:

•	This function will show some information about the system and the collaborators of this system.

### 13.	Logout

As a User

I want to log out.

So that, I can secure my account.

### Confirmation/Acceptance:

•	Users can logout just pressing the log out button.


### 3.2. Nonfunctional requirements


1.	Availability Requirement:

The system is available100% for the user and is used24 hrs a day and 365days a year. The system shall be operational 24 hours a day and 7 days a week.

 2.	Efficiency Requirement:

If the system fails, the system will be recovered back up within a short time.

3.	Accuracy:

The system should accurately provide real-time information taking into consideration various concurrency issues. The system shall provide 100% access reliability.

4.	Performance Requirement:

The information is refreshed depending upon whether some update shave occurred or not in the application. The system shall respond to the member in not less than two seconds from the time of the request submittal. The system shall be allowed to take more time when doing large processing jobs. Responses to view information shall take no longer than 5seconds to appear on the screen.

 5.	Reliability Requirement:

The system has to be 100% reliable due to the importance of data and the damages that can be caused by incorrect or incomplete data. The system will run 7 days a week, 24 hours a day.


### 3.3. Platforms

   ### 3.3.1. Frontend

•	HTML

•	CSS

•	Java-script (j-query & ajax)

•	Bootstrap


  ### 3.3.2. Backend

•	PHP(Laravel)

•	MySQL
	
