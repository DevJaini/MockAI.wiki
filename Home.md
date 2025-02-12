# MockAI: AI-Powered Job Interview Simulator

## Introduction

The AI-Powered Job Interview Simulator is a web-based platform designed to help job seekers prepare for interviews through an AI-driven mock interview system. The platform customizes interview questions based on the user’s resume and the specific job description, provides real-time feedback on speech and body language, and offers valuable insights to improve performance.

---

## Project Relevance

In today’s competitive job market, performing well in interviews is crucial. This project aims to bridge the gap by providing job seekers with an interactive and personalized interview preparation tool. By simulating realistic interviews with intelligent feedback, users can better understand their strengths and weaknesses before facing real-world interviews.

### Target Audience:
- **Job Seekers**: Individuals preparing for job interviews, especially those applying for technical roles, who need to improve their interview performance.
- **Career Coaches**: Professionals guiding individuals in interview preparation who can use the tool for mock interviews.
- **Recruitment Firms**: Organizations that could integrate the platform into their recruitment process to assess candidates before actual interviews.

### Goals:
- **Provide Personalized Mock Interviews**: To allow users to practice with interview questions tailored to their resumes and specific job roles.
- **Offer Detailed Performance Feedback**: Evaluate speech clarity, tone, confidence, and body language to help users identify areas for improvement.
- **Prepare Users for Real-World Interviews**: To increase the chances of job seekers excelling in their interviews with real-time analysis and post-interview feedback.

---

## Unique Features

- **Resume-Based Question Generation:** Custom interview questions based on the user’s resume and job description.
- **Live AI Video Interview:** AI conducts real-time video mock interviews, using speech recognition to assess responses.
- **Body Language & Gesture Analysis:** Uses MediaPipe to evaluate facial expressions and movements to assess the user’s confidence.
- **Performance Feedback:** Detailed insights on performance, highlighting strengths and areas for improvement.
- **Speech Analysis:** Analyzes speech clarity, tone, and confidence levels using AI models.

---

## UI Snapshots

We are still working on finalizing the UI design for the platform. However, we are actively working on the interface and will include updates and visual previews as they become available.

1. **Homepage**: A clean, minimal design with a brief introduction to the platform and a prominent "Start Interview" button.
2. **Upload Section**: Users can upload their resume and job description in an easy-to-follow section.
3. **Interview Page**: Features the live video mock interview with question prompts from the AI and a live video feed of the user for analysis.
4. **Feedback Section**: After the interview, a dashboard displaying performance metrics (speech clarity, body language, strengths, and areas of improvement).

---

## Technology Stack

- **Frontend:** React.js for the web interface.
- **Backend:** Python with FastAPI for efficient API handling.
- **AI/ML Models:** OpenAI GPT-4 for resume-based question generation.
- **Body Language Analysis:** MediaPipe for gesture and facial expression analysis.
- **Speech Processing:** pyttsx3 for speech-to-text and text-to-speech conversion.

---

## User Manual

1. **Homepage**:
   - When users first visit the platform, they will land on the homepage. This page includes a brief introduction to the AI-Powered Job Interview Simulator and its features.
   - **Start Interview Button**: A prominent "Start Interview" button on the homepage will guide users to the next steps in the interview process.

2. **Upload Resume and Job Description**:
   - The user can upload their resume and job description in PDF or DOCX format.
   - The AI will parse these documents to generate relevant interview questions.

3. **Start the Interview**:
   - After uploading, users click the “Start Interview” button.
   - The AI will initiate a video mock interview, displaying a question on the screen and prompting the user to respond.
   - Users can answer by speaking or typing, and the system will recognize speech via speech-to-text and analyze body language using face detection.

4. **Feedback and Review**:
   - Once the mock interview ends, users will receive feedback on their answers, speech quality, and body language.
   - The feedback will include suggestions for improvement, such as speaking more clearly or using more confident body language.

5. **Improve and Retake**:
   - Users can review their performance and retake the interview to improve their score.
   - They can also get detailed reports on speech analysis, tone, confidence levels, and gesture analysis.

---

## About the Developers

- **Jaini Shah** : Frontend Developer  
  Jaini is an IT master's student with a strong background in web development, focusing on React.js and JavaScript technologies. She is responsible for building the frontend of the platform, ensuring a smooth and intuitive user experience. Jaini handles the React.js coding and integrates the frontend with the backend API, allowing for seamless interaction with the AI-driven features.

- **Krutik Doshi** : UI/UX Designer and Documentation Specialist  
  Krutik is skilled in UI/UX design and is responsible for creating a user-friendly and visually appealing interface. His focus is on making the platform easy to navigate and accessible to all users. Krutik also plays a key role in project planning and documentation, ensuring that the project stays organized and all team members are aligned. He’s helping refine the UI and working on user manuals, developer notes, and other documentation.

- **Kathan Pathak** : AI/ML Specialist and Backend Developer  
  Kathan is the team’s AI/ML expert, responsible for setting up the backend architecture and integrating AI models. He has set up the FastAPI backend and initialized the OpenAI API client for generating custom interview questions based on resumes and job descriptions. Kathan is also working on integrating MediaPipe for facial expression analysis and pyttsx3 for text-to-speech functionalities, ensuring that the AI can evaluate speech and body language effectively.

We are graduate students pursuing computer science at Loyola Marymount University

---

## Developers' Notes

### Kathan Pathak:
- **Backend Setup and AI Integration**: Started setting up FastAPI for the backend and working on integrating the OpenAI API for generating interview questions based on resumes and job descriptions.

### Jaini Shah:
- **Frontend Development**: Developing the website interface using React.js, working on building the core structure for the resume upload and interview simulation features.

### Krutik Doshi:
- **UI/UX Design and Documentation**: Working on the user interface. Also working on the project documentation and planning. 

---

## Upcoming Updates

1. **UI Design Finalization**: We will continue developing and finalizing the user interface, focusing on the homepage, resume upload functionality, and the interview simulation page.

2. **Frontend Development**: Implement the frontend functionality for the "Start Interview" process, resume upload interface, and integration with the backend to pass the uploaded resume for question generation.

3. **Backend Development**: The FastAPI backend will be further developed to handle data flow between the frontend and AI systems. This includes refining the OpenAI API integration for question generation based on user resumes.

4. **Documentation and Planning**: Continue to refine project documentation, including detailed user manuals, developer notes, and defining the next steps for the following sprints.

---

## Future Development

1. **Improved Speech and Body Language Feedback**:  
   Once the initial body language and speech analysis features are integrated, we will work on refining them for more accurate and detailed feedback on users’ tone, pace, posture, and facial expressions.

2. **User Interface Enhancements**:  
   As we progress, we will continue refining the user interface, adding more interactive elements to improve the overall user experience. This includes better feedback visualizations and dynamic suggestions during the interview.

3. **Expanded Resume Input Options**:  
   We plan to add more flexibility to the resume input, allowing users to directly copy and paste their resume text or link their LinkedIn profiles for a smoother experience.

4. **AI Question Customization**:  
   Enhancing the AI’s ability to generate more personalized and job-specific questions based on deeper analysis of the uploaded resumes and job descriptions.

5. **Real-Time Feedback During Interviews**:  
   Introducing live, real-time feedback that can offer tips during the interview itself, such as suggesting improvements in speech or posture while the interview is happening.

---

Professor _**Amy Harry**_ is guiding the development of "MockAI," providing expertise and support to ensure the project’s success and alignment with academic goals.