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
