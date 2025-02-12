# AI-Powered Job Interview Simulator

## Introduction
The AI-Powered Job Interview Simulator is a web-based platform designed to help job seekers prepare for interviews through an AI-driven mock interview system. The platform customizes interview questions based on the user’s resume and the specific job description, provides real-time feedback on speech and body language, and offers valuable insights to improve performance.

## Project Relevance

### Target Audience:
- **Job Seekers**: Individuals preparing for job interviews, especially those applying for technical roles, who need to improve their interview performance.
- **Career Coaches**: Professionals guiding individuals in interview preparation who can use the tool for mock interviews.
- **Recruitment Firms**: Organizations that could integrate the platform into their recruitment process to assess candidates before actual interviews.

### Goals:
- **Provide Personalized Mock Interviews**: To allow users to practice with interview questions tailored to their resumes and specific job roles.
- **Offer Detailed Performance Feedback**: Evaluate speech clarity, tone, confidence, and body language to help users identify areas for improvement.
- **Prepare Users for Real-World Interviews**: To increase the chances of job seekers excelling in their interviews with real-time analysis and post-interview feedback.

### Local Context:
The project aims to support job seekers in today’s competitive job market by giving them tools to better prepare for interviews. The increasing reliance on online interviews makes the development of a tool to simulate real-time interviews even more relevant.

### Industry Relevance:
The increasing use of AI and video interviews in recruitment processes necessitates platforms that can simulate such scenarios. This project aligns with current trends in AI-driven recruitment tools and offers an innovative approach to preparing for such interviews. It is particularly relevant in sectors such as tech, consulting, and finance where interviews can be both technical and behavioral.


## Unique Features
- **Resume-Based Question Generation:** Custom interview questions based on the user’s resume and job description.
- **Live AI Video Interview:** AI conducts real-time video mock interviews, using speech recognition to assess responses.
- **Body Language & Gesture Analysis:** Uses MediaPipe to evaluate facial expressions and movements to assess the user’s confidence.
- **Performance Feedback:** Detailed insights on performance, highlighting strengths and areas for improvement.
- **Speech Analysis:** Analyzes speech clarity, tone, and confidence levels using AI models.

## UI Snapshots
Since you have limited time and don't have UI snapshots, you can focus on describing the website layout:
1. **Homepage**: A clean, minimal design with a brief introduction to the platform and a prominent "Start Interview" button.
2. **Upload Section**: Users can upload their resume and job description in an easy-to-follow section.
3. **Interview Page**: Features the live video mock interview with question prompts from the AI and a live video feed of the user for analysis.
4. **Feedback Section**: After the interview, a dashboard displaying performance metrics (speech clarity, body language, strengths, and areas of improvement).


## Technology Stack
- **Frontend:** React.js for the web interface.
- **Backend:** Python with FastAPI for efficient API handling.
- **AI/ML Models:** OpenAI GPT-4 for resume-based question generation.
- **Body Language Analysis:** MediaPipe for gesture and facial expression analysis.
- **Speech Processing:** pyttsx3 for speech-to-text and text-to-speech conversion.

## Detailed User Manual

1. **Create an Account/Login**:
   - To get started, users must create an account using their email address or a social login option.
   - Once logged in, they will be directed to the dashboard.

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
- **Jaini Shah**: Project Lead and Developer. Jaini is an IT master’s student with a focus on backend technologies and AI-driven solutions.

## Developers' Notes

### Kathan Pathak:
- **Backend Setup**: Successfully set up FastAPI as the backend for handling requests and managing the interview flow.
- **AI Integration**: Initialized OpenAI API client for interview question generation based on resumes and job descriptions.
- **Body Language & Speech**: Integrated MediaPipe for facial expression detection and started working on gesture analysis for confidence assessment. Implemented pyttsx3 for real-time speech-to-text and text-to-speech functionality.

### Jaini Shah:
- **Frontend Development**: Developed the website interface using React.js, focusing on creating a smooth user experience for both the resume upload and interview simulation.
- **JavaScript**: Writing the logic to communicate between the frontend and the FastAPI backend. Ensuring the responses from AI are presented in an engaging way.

### Krutik Doshi:
- **UI/UX Design**: Designing the user interface with a focus on simplicity, usability, and accessibility. Helping ensure the platform is intuitive for users to navigate.
- **Documentation**: Managing project documentation, including writing user manuals, developer notes, and planning upcoming updates.
- **Planning and Workflow**: Helping define project milestones, work allocation, and ensuring smooth communication between the team members.



## Upcoming Updates

1. **Beta Testing**: The platform will soon enter beta testing with real users to receive direct feedback on the UI/UX and AI performance.
2. **Enhanced Body Language Analysis**: More advanced body language analysis features, including posture detection, will be added to the system.
3. **Speech Feedback**: The system will be enhanced to provide more detailed feedback on speech clarity, tone, and pace.
4. **Live AI Feedback**: Integration of live feedback where the AI will provide real-time suggestions during the interview.

## Future Developments

1. **Mobile Web App**: Development of a mobile-compatible version of the platform to ensure accessibility from all devices.
2. **Multi-Language Support**: Adding multi-language capabilities to help non-English speakers prepare for interviews.
3. **Mock Technical Interviews**: Expansion to include coding or technical skill-based mock interviews with AI-generated coding questions.
4. **Interview Simulations for Multiple Job Roles**: The platform will expand to support different types of job roles, not just technical ones, to offer a broader range of mock interviews
