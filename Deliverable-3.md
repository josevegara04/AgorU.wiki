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

| ID | Historia de Usuario | Criterios de Aceptación | Estado | Responsable |
|----|----------------------|--------------------------|---------|--------------|
| US01 | Como estudiante, quiero registrarme en AgorU para acceder a la plataforma. | El sistema valida correo institucional y guarda los datos correctamente. | Completada | Miguel Montoya |
| US02 | Como estudiante, quiero buscar materias por nombre o código para ver reseñas. | La búsqueda retorna resultados relevantes con menos de 3 s de respuesta. |  Completada | Agarcía05 |
| US03 | Como estudiante, quiero dejar una reseña sobre una materia que cursé. | La reseña incluye comentario, calificación y semestre cursado. |  Completada | Agarcía05 |
| **US04** | **Como estudiante, quiero acceder a materiales de estudio compartidos por otros usuarios.** | **El sistema permite subir, visualizar y descargar archivos relacionados con una materia.** |  Pendiente | **Jose Vegara** |
| US05 | Como usuario, quiero iniciar sesión con mis credenciales para acceder a mis reseñas. | El sistema autentica y redirige al dashboard personal. |  Completada | Jose Vegara |
| US06 | Como usuario, quiero cerrar sesión de manera segura. | El sistema invalida el token de sesión y redirige al inicio. | ✅ Completada | Jose Vegara |
| US07 | Como estudiante, quiero comentar o responder reseñas de otros usuarios. | Los comentarios se muestran ordenados por fecha y asociados a la reseña correspondiente. |  Completada | Samu López |

