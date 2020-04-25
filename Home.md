![Wireframe](https://github.com/Team2-lyfestyle/lyfestyle/blob/master/diagrams/wireframe.png)

<a href="https://ibb.co/PcvxnKZ"><img src="https://i.ibb.co/wSFyXVN/Lyfestyle-ER-Diagram-1.png" alt="Lyfestyle-ER-Diagram-1" border="0"></a>
*** 

## 1. Introduction
### The purpose of this document is to provide a detailed description of the mobile app lyfestyle. Lyfestyle is social media app designed and geared towards fitness users. Users will have the ability to create posts that varies from photos or blog posts and also have the ability to discover new workouts depending on fitness levels.

## 2. Requirements
### Functional Requirements

 **ID:FR1 - _User Signup_**
  - Description: User has the ability to create a user profile by signing up.
  - Rationale: In order for the user to register. 
  - Dependency: None

 **ID:FR2 - _User Login_**
  - Description: The user can login to access their account.
  - Rationale: In order for the user to login.
  - Dependency: FR1

 **ID:FR3 - _Create Posts_**
  - Description: Creating posts will redirect user to add post page.
  - Rationale: To create posts pertaining to the user.
  - Dependency: FR1, FR2

 **ID:FR4 - _Create Tips_**
  - Description: Creating blog will redirect user to add tips page. 
  - Rationale: To create blogs pertaining to the user.
  - Dependency: FR1, FR2

 **ID:FR5 - _News Feed_**
  - Description: The home (news feed) should receive the posts the user has posted or sees from other users and display them to the user.
  -  Rationale: Allow the users to see the posts 
  - Dependency: FR1, FR3

 **ID:FR6 - _Training_**
  - Description: The training should contain the types of workouts for the users and display them to the user depending on the users fitness level.
  -  Rationale: Allow the users to see the different types of trainings.
  - Dependency: FR1

 **ID:FR7 - _Messaging_**
  - Description: The messaging screen should allow users to message other users.
  -  Rationale: Allow the users message one another.
  - Dependency: FR1

 **ID:FR8 - _Search_**
  - Description: The search screen should allow users to search for other users, training, and nutrition posts.
  -  Rationale: Allow the users to search for training, nutrition, and other users.
  - Dependency: FR1

 **ID:FR9 - _Profile_**
  - Description: The profile screen should allow users to see their posts and personal information. It should also allow editing of personal information
  -  Rationale: Allow the users to see the posts they have posted.
  - Dependency: FR1, FR5


### Nonfunctional Requirements

 **ID:NFR1 - _Accessibility_**
  - Description: The mobile application will be user-friendly and accommodating to users with visual and physical disabilities.

 **ID:NFR2 - _Availability_**
  - Description: The application is completely functional at all times as long as the user has an internet connection. All updates to the application will be continuously integrated and will not result in downtime.

 **ID:NFR3 - _Efficiency_**
  - Description: All user input is processed instantaneously. Resources from the database will be loaded asynchronously and will depend solely on the user's internet speed.

 **ID:NFR4 - _Reliability_**
  - Description: The application will be dependent solely on Firebase.

 **ID:NFR5 - _Maintainability_**
  - Description: The code base will utilize best software engineering practices. The application will be designed to be extensible. 

 **ID:NFR6 - _Interoperability_**
  - Description: The mobile application will be completely functional on both iOS and Android.

 **ID:NFR7 - _Confidentiality_**
  - Description: All sensitive user data will be accessible only to authorized users. Authorization will be controlled through Firebase.
