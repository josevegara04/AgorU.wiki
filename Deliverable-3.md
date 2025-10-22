# 1. Architecture and Data
## 1.1. Deployment Diagram
> <img width="1005" height="609" alt="image" src="https://github.com/user-attachments/assets/cafc6382-a09a-4a78-af4c-de8a3db982fb" />

* In this latest version of the Deployment Diagram, we added a new node called Google Cloud. This new feature allows to explain how does the server communicate with the gemini-2.5-flash-lite AI model from Google. The server has an internal artifact called GeminiService.js that handles API calls to Google services to use the ai model.

## 1.2. Component Diagram
<img width="981" height="461" alt="image" src="https://github.com/user-attachments/assets/65460377-ff90-415d-9377-6a465bbfef5d" />

* This diagram shows the modular organization of AgorU.
The React Frontend allows Students and Admins to interact with the platform through HTTPS/JSON requests.
The Node.js + Express backend handles authentication, user management, course data, reviews, and materials.
It connects securely to the SQL database on Clever Cloud using MySQL over TLS.
Additionally, the backend integrates the Gemini API, which summarizes user reviews to improve content readability and feedback insights.

## 1.3. Data Model
![Imagen de WhatsApp 2025-10-21 a las 15 41 39_a24242f7](https://github.com/user-attachments/assets/6f3dbd64-1cf8-42d3-8edd-888f56c05981)

* This diagram defines the logical structure of AgorU.
The User class generalizes into Admin, Student, and Professor, each with specific responsibilities.
Subject, Review, and Material represent the academic entities that interact within the system.
This model shows how users relate to subjects, publish reviews, and share materials.

# 2. Corporate Image
## Logo
<img width="561" height="494" alt="image" src="https://github.com/user-attachments/assets/218f1436-97ba-47fe-a72c-026f981351a2" />
## The slogan 
* “Your voice guides the way”
## Color palette
<img width="879" height="192" alt="image" src="https://github.com/user-attachments/assets/39f9656d-adf4-4c81-9f29-fd07cf7fb7d7" />
## Screenshots of the main interfaces
<img width="1365" height="604" alt="image" src="https://github.com/user-attachments/assets/d06dd8e0-5717-4bcc-af13-8503bdc00a20" />
<img width="1365" height="605" alt="image" src="https://github.com/user-attachments/assets/72ef9302-0165-4108-9c2f-f9f8f905dbe8" />

# 4. Usability and Acceptance Testing Plan
## 4.1. Test Objective
Analyze the user's experience and interaction to determine if the application is simple, intuitive, and user-friendly. Evaluate how easily users can navigate, find features, and complete tasks like posting or commenting, as well as their satisfaction, clarity of design, and ease of learning. The goal is to ensure a smooth and efficient user experience. 

## 4.2. User Context
The target users are undergraduate university students aged 18–23, with moderate experience using digital tools like online learning platforms and academic or social forums.  

Participants will be presented with an online environment that represents a university academic forum. In this space, they will be able to access different sections organized by subject (e.g., "Calculus I," "Programming," "Logic"), view other students' posts, comment, react, or upload study materials. 

## 4.3. Assigned Tasks
During the simulation, users will be asked to perform typical user actions, such as: 
* Register a new user 
* Log in  
* Check the subjects list  
* Check the published reviews from a subject 
* Make a review about a subject 
* React to a published review 
* Log out

## 4.4. Test Recording and Tools 
The test will be recorded using screen capture software (OBS Studio) to collect visual evidence of user interactions. 
Observers will also take notes about user reactions, time to complete tasks, and any errors or confusions detected during the test. 
Additionally, a Google Form will be used to collect responses to the pre-test and post-test questions, and the backend will store activity logs to track navigation patterns and task completion. 

## 4.5. Pre-Test Questions 
* Have you ever used an online forum or discussion board before? 
* Which platforms or apps do you usually use to share study materials or interact with classmates? 
* What do you expect from a forum designed for university students? 
* What kind of features would make a student forum most useful for you? 

## 4.6. Post-Test Questions 
* How easy was it to complete the assigned tasks? (1–5) 
* How intuitive did the system feel during use? (1–5) 
* How visually clear and organized did you find the interface? (1–5) 
* What part of the system did you find most useful? 
* Which part did you find confusing or difficult to use, and why? 
* What improvements would you suggest for the forum’s design or functionality? 
* How likely are you to use this forum again for your studies? (1–5)

## 4.7. Results and Analysis 
After conducting the usability tests, the following findings are summarized: 

* Task Success Rate: All participants successfully completed the assigned tasks, with no critical errors. 
* Average completion time per task: 
* Register: 13 seconds 
* Log in: 8 seconds 
* View Subjects 4 seconds 
* Write a review: 4 seconds 
* React to a review: 2 seconds 
* Log out: 3 seconds 
* Errors, Difficulties, or Suggestions: No errors were observed during the tests, but it is suggested to increase the content on the homepage. 
* Analysis: It shows that the main tasks are completed quickly and efficiently, indicating a good level of usability. However, the observations and comments highlight opportunities for improvement in visual organization, which could enhance user satisfaction.

## 4.8. Comments and Conclusions 
Overall, the test results will allow the team to understand how real students interact with the platform and what parts need improvement. 
If users find the interface easy to use and the navigation clear, it will confirm that the MVP meets the basic usability goals. 
Based on user comments, the team will focus on improving visual organization, button labeling, and review posting flow to make the experience smoother for future releases. 


# 5. Project Management

## 5.1 Backlog

| ID | User Story | Acceptance Criteria | Status |
|----|-------------|---------------------|---------|
| US01 | As a student, I want to register on AgorU to access the platform. | The system validates the institutional email and saves the data correctly. | Completed |
| US02 | As a student, I want to search for subjects by name or code to view reviews. | The search returns relevant results in less than 3 seconds. |  Completed |
| US03 | As a student, I want to post a review about a subject I have taken. | The review includes a comment, rating, and the semester when it was taken. |  Completed |
| **US04** | **As a student, I want to access study materials shared by other users.** | **The system allows uploading, viewing, and downloading files related to a subject.** |  Pending |
| US05 | As a user, I want to log in with my credentials to access my reviews. | The system authenticates the user and redirects to the personal dashboard. | Completed |
| US06 | As a user, I want to log out securely. | The system invalidates the session token and redirects to the home page. |  Completed |
| US07 | As a student, I want to comment on or reply to other users’ reviews. | Comments are displayed in chronological order and linked to their corresponding review. |  Completed |

## 5.2 Weekly Meetings 


| Team Member | What did you do last week? | What will you do this week? | Obstacles |
|--------------|----------------------------|------------------------------|------------|
| **Jose Vega Ramirez** | Met with the team to review the progress on the AI implementation and discuss design improvements for the platform. | Perform functional tests of the AI feature together with Miguel, and refine the product interface for a better user experience. |  |
| **Samuel López Gómez** | Participated in the team meeting to review the AI integration and overall project status. | Review feedback from Deliverable #2 to improve the updated diagrams and assist Alejandro García and Alejandro Flórez with the Usability and Acceptance Testing Plan. |  |
| **Alejandro García Cortes** | Joined the meeting to analyze the progress of the AI implementation and validate pending adjustments. | Work with Alejandro Flórez to design and document the Usability and Acceptance Testing Plan. |  |
| **Miguel Montoya Areiza** | Collaborated in the review meeting and helped plan the next steps for implementing the AI. | Conduct AI testing and integration alongside Jose Vega, and refine the product’s visual design elements. |  |
| **Alejandro Flórez Cadavid** | Took part in the meeting to align on the AI implementation process and the remaining project goals. | Develop the Usability and Acceptance Testing Plan together with Alejandro García and ensure consistency with project objectives. | |

## 5.3. Retrospective

* What should we continue doing? 
Continue holding meetings to divide responsibilities.
* What should we start doing? 
Focus on ensuring that the minimum viable product meets the expectations we aim for.
* What should we stop doing? 
Lack of communication when problems arise.

# 6. Sprint Review
During this sprint, the *AgorU* team presented the MVP of the platform, designed to provide a space where students can share reviews about the courses they have taken, helping others make better academic decisions.  
The project combines collaboration, technology, and innovation through a simple interface and an artificial intelligence feature that analyzes comments to offer clearer and more useful insights.  
The pitch was presented by **Jose Vega Ramírez**, who explained the project’s vision and the value it brings to the university community.

* New design and new implementation(AI with Gemini)
<img width="1365" height="604" alt="image" src="https://github.com/user-attachments/assets/aea25957-a066-4c31-ae0f-cdd3e9b5e1d2" />
<img width="1365" height="604" alt="image" src="https://github.com/user-attachments/assets/df7eebdf-dbc0-4107-b6f4-453ba4eea9f7" />
