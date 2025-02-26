# MockAI: AI-Powered Job Interview Simulator

## Introduction

MockAI is a web-based platform designed to help job seekers prepare for interviews through an AI-driven mock interview system. The platform customizes interview questions based on the user’s resume and the specific job description, provides real-time feedback on speech and body language, and offers valuable insights to improve performance.

---

## Project Relevance

In today’s competitive job market, performing well in interviews is crucial. This project aims to bridge the gap by providing job seekers with an interactive and personalized interview preparation tool. By simulating realistic interviews with intelligent feedback, users can better understand their strengths and weaknesses before facing real-world interviews.

Target Audience:
- **Job Seekers**: Individuals preparing for job interviews, especially those applying for technical roles, who need to improve their interview performance.
- **Career Coaches**: Professionals guiding individuals in interview preparation who can use the tool for mock interviews.
- **Recruitment Firms**: Organizations that could integrate the platform into their recruitment process to assess candidates before actual interviews.

Goals:
- **Provide Personalized Mock Interviews**: To allow users to practice with interview questions tailored to their resumes and specific job roles.
- **Offer Detailed Performance Feedback**: Evaluate speech clarity, tone, confidence, and body language to help users identify areas for improvement.
- **Prepare Users for Real-World Interviews**: To increase the chances of job seekers excelling in their interviews with real-time analysis and post-interview feedback.

---

Here's a well-structured **Social Impact** section for your **MockAI GitHub Wiki**:  

---

# **Social Impact**  

- **Bridging Employment Gaps:** Helping job seekers—especially fresh graduates, career switchers, and individuals from underprivileged backgrounds—improve their confidence and performance. This leads to **better hiring outcomes** and reduces employment disparities.  

- **Increasing Accessibility:** Users can practice **anytime, anywhere**, making it ideal for those in **rural areas** or with **limited mobility** who may not have access to career coaching services.  

- **Reducing Job Search Stress:**Interviews can be stressful, leading to **anxiety and poor performance**. MockAI provides a **judgment-free, low-pressure** environment where users can practice as many times as needed, boosting confidence and mental well-being.  

---

## Unique Features

- **Resume-Based Question Generation:** Custom interview questions based on the user’s resume and job description.
- **Live AI Video Interview:** AI conducts real-time video mock interviews, using speech recognition to assess responses.
- **Body Language & Gesture Analysis:** Uses MediaPipe to evaluate facial expressions and movements to assess the user’s confidence.
- **Performance Feedback:** Detailed insights on performance, highlighting strengths and areas for improvement.
- **Speech Analysis:** Analyzes speech clarity, tone, and confidence levels using AI models.
- **Interview Simulation with Timed Sessions:** Practice under real interview conditions to build confidence.

---

## UI Snapshots

Signup Page:
<img width="1677" alt="Screen Shot 2025-02-26 at 11 42 15 AM" src="https://github.com/user-attachments/assets/79174269-35f9-4142-a375-9361bfff1b35" />

Login Page: 
<img width="543" alt="Screen Shot 2025-02-26 at 11 42 45 AM" src="https://github.com/user-attachments/assets/5d2bfcd2-9596-415c-ac99-2065cf8595c8" />

Forgot Password Pages:
<img width="521" alt="Screen Shot 2025-02-26 at 11 43 21 AM" src="https://github.com/user-attachments/assets/9ea02d83-9572-452d-8345-f90e313e5587" />
<img width="479" alt="Screen Shot 2025-02-26 at 11 43 45 AM" src="https://github.com/user-attachments/assets/2c3027c9-76ee-49a5-8016-e6b79ca06304" />
<img width="473" alt="Screen Shot 2025-02-26 at 11 44 02 AM" src="https://github.com/user-attachments/assets/ea2264d3-1289-4d7a-9076-4e68262fbbd8" />

Home Page:
<img width="1722" alt="Screen Shot 2025-02-26 at 11 44 33 AM" src="https://github.com/user-attachments/assets/20327988-5276-4a49-b698-cc547f27546b" />
<img width="1712" alt="Screen Shot 2025-02-26 at 11 45 02 AM" src="https://github.com/user-attachments/assets/62ddfcdf-4129-48cd-8884-c445cf404e2c" />

Profile Update Pages:
<img width="546" alt="Screen Shot 2025-02-26 at 11 45 45 AM" src="https://github.com/user-attachments/assets/9dbc943e-a2c7-4563-b53f-0b579eee2112" />
<img width="682" alt="Screen Shot 2025-02-26 at 11 45 55 AM" src="https://github.com/user-attachments/assets/7b843b3d-420a-4a08-bca9-740d43ff89c2" />

Resume Uploading Page:
<img width="739" alt="Screen Shot 2025-02-26 at 11 46 16 AM" src="https://github.com/user-attachments/assets/fde6cd79-ba25-4bac-93d4-2babdcfb90d4" />

Interview Session Page:
<img width="1725" alt="Screen Shot 2025-02-26 at 11 47 30 AM" src="https://github.com/user-attachments/assets/dc01de9b-349a-476e-971a-0dce4169501b" />

Performance Feedback Page:
<img width="1714" alt="Screen Shot 2025-02-26 at 11 48 20 AM" src="https://github.com/user-attachments/assets/61f675e6-d701-4dfd-bc99-5163a016463b" />

---

## Technology Stack

- **Frontend:** React.js for the web interface and MediaRecorder API for in-browser audio recording.
- **Backend:** Python with FastAPI for efficient API handling.
- **AI/ML Models:** OpenAI GPT-4 for resume-based question generation.
- **Body Language Analysis:** MediaPipe for gesture and facial expression analysis.
- **Speech Processing:** OpenAI Whisper API (speech-to-text transcription) and pyttsx3 (text-to-speech synthesis).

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

---


**1. Homepage**  
- When users first visit the platform, they land on the **homepage**, which provides an introduction to the **AI-Powered Job Interview Simulator** and its features.  
- The homepage includes two buttons:  
  - **Login** – For returning users to access their accounts.  
  - **Sign Up** – For new users to create an account.  

**2. Signup & Login Page**  
- **Signup Process**:  
  - Users create an account by entering their **name, email, and password**.  
- **Login Process**:  
  - Registered users can log in using their **email and password**.  
- Once logged in, users are redirected to the **dashboard**, where they can begin the interview process.  

**3. Start Interview**  
- After logging in, users return to the homepage, where they can now access the **"Start Interview"** button.  
- Clicking this button takes users to the resume and job description upload page.  

**4. Upload Resume and Job Description**  
- Users upload their **resume** and **job description** in **PDF or DOCX format**.  
- The AI analyzes these documents to generate **customized interview questions** based on the user’s experience and job role.  

**5. Begin Mock Interview**  
- Users click **“Start Interview”**, and the AI initiates a **video mock interview**.  
- The system displays questions on the screen and prompts the user to respond.  
- Users can answer then system will:  
  - Recognize speech using **speech-to-text technology**.  
  - Analyze **body language and facial expressions** using face detection.  

**6. Feedback and Review**  
- After the interview, users receive **detailed feedback**, including:  
  - **Answer Quality** – AI-generated insights on relevance and clarity.  
  - **Speech Analysis** – Evaluation of tone, clarity, and confidence.  
  - **Body Language Assessment** – Insights on posture, eye contact, and expressions.  
- The system provides **personalized improvement suggestions** to help users enhance their interview skills.  

---

This structure ensures the **correct flow**, where users land on the homepage, then **sign up/login** before starting the interview process. Let me know if you need any changes! 🚀😊

## About the Developers

- **Jaini Shah** : Frontend Developer  
  Jaini is an master's student with a strong background in web development, focusing on React.js and JavaScript technologies. She is responsible for building the frontend of the platform, and integrates the frontend with the backend API.

- **Krutik Doshi** : UI/UX Designer and Documentation Specialist  
  Krutik is skilled in UI/UX design and is responsible for creating a user-friendly and visually appealing interface. Krutik handles project planning and documentation, ensuring that the project stays organized and all team members are aligned.

- **Kathan Pathak** : AI/ML Specialist and Backend Developer  
  Kathan is the team’s AI/ML expert, responsible for setting up the backend architecture and integrating AI models.

We are graduate students pursuing computer science at Loyola Marymount University

---

## Developers' Notes

Jaini Shah:
- **Frontend Development**: Developing the website interface using React.js, working on building the core structure for the resume upload and interview simulation features.

Krutik Doshi:
- **UI/UX Design and Documentation**: Working on the user interface. Also working on the project documentation and planning. 

Kathan Pathak:
- **Backend Setup and AI Integration**: Started setting up FastAPI for the backend and working on integrating the OpenAI API for generating interview questions based on resumes and job descriptions.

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

---

Professor _**Emi Harry**_ is guiding the development of "MockAI," providing expertise and support to ensure the project’s success and alignment with academic goals.