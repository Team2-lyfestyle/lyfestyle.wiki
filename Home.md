![Wireframe](https://github.com/Team2-lyfestyle/lyfestyle/blob/master/diagrams/wireframe.png)

<a href="https://ibb.co/4VsnK8X"><img src="https://i.ibb.co/z48TQXB/UML-Class-UML-Class.png" alt="UML-Class-UML-Class" border="0"></a>

<a href="https://ibb.co/vDy6w9W"><img src="https://i.ibb.co/zN9Tndg/Lyfestyle-ER-Diagram-2.png" alt="Lyfestyle-ER-Diagram-2" border="0"></a>
*** 

## 1. Introduction
### The purpose of this document is to provide a detailed description of the mobile app lyfestyle. Lyfestyle is a social media app designed and geared towards fitness users. Users will have the ability to create posts that will document their fitness journey and also have the ability to discover new workouts while they're at it.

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
  - Description: Creating posts will redirect the user to the post page.
  - Rationale: To create posts pertaining to the user.
  - Dependency: FR1, FR2

 **ID:FR4 - _News Feed_**
  - Description: The home (news feed) should receive the posts the user has posted or sees from other users and display them to the user.
  -  Rationale: Allow the users to see the posts 
  - Dependency: FR1, FR3

 **ID:FR5 - _Training_**
  - Description: The training should contain the types of workouts for the users and display them to the user. 
  -  Rationale: Allow users to see different types of training.
  - Dependency: FR1

 **ID:FR6 - _Messaging_**
  - Description: The messaging screen should allow users to message other users.
  -  Rationale: Allow the users message one another.
  - Dependency: FR1

 **ID:FR7 - Explore/Search**
  - Description: The search screen should allow users to search for other users.
  -  Rationale: Allow the users to search for other users to befriend them.
  - Dependency: FR1

 **ID:FR8 - _Profile_**
  - Description: The profile screen should allow users to see their posts and personal information. It should also allow editing of personal information.
  -  Rationale: Allow the users to see the posts they have posted.
  - Dependency: FR1, FR4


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
  - Description: The codebase will utilize the best software engineering practices. The application will be designed to be extensible. 

 **ID:NFR6 - _Interoperability_**
  - Description: The mobile application will be completely functional on both iOS and Android.

 **ID:NFR7 - _Confidentiality_**
  - Description: All sensitive user data will be accessible only to authorized users. The authorization will be controlled through Firebase.
