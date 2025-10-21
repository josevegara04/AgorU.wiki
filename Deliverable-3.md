# 1. Architecture and Data
## 1.1. Deployment Diagrama
> <img width="1005" height="609" alt="image" src="https://github.com/user-attachments/assets/cafc6382-a09a-4a78-af4c-de8a3db982fb" />

* In this latest version of the Deployment Diagram, we added a new node called Google Cloud. This new feature allows to explain how does the server communicate with the gemini-2.5-flash-lite AI model from Google. The server has an internal artifact called GeminiService.js that handles API calls to Google services to use the ai model.