# StudyMate AI – Smart Study Management System

### AI-Powered Academic Task Management Assistant

## 1. Project Overview

StudyMate AI is an AI-powered Smart Study Management System designed to help students organise their academic activities, manage study tasks and improve their productivity.

The project uses automation and artificial intelligence to provide students with a conversational study assistant through Telegram. Instead of manually maintaining a study planner, students can interact with StudyMate AI by sending messages to a Telegram bot.

The system uses Google Gemini AI to understand student messages, identify study-related task information and generate natural-language responses. When a student requests a new study task, the extracted information is automatically stored in Google Sheets for easy access and management.

The main goal of StudyMate AI is to simplify academic planning, reduce the effort required to organise study activities and help students maintain a structured approach to learning.

## 2. Problem Statement

Students often find it difficult to manage multiple subjects, assignments, examination preparations and study deadlines simultaneously.

Traditional methods of maintaining study schedules, such as handwritten planners and manually updated spreadsheets, require continuous effort and may become difficult to maintain.

Some common challenges faced by students include:

- Difficulty organising study activities across multiple subjects.
- Forgetting important assignments and deadlines.
- Lack of a centralised system for recording study tasks.
- Difficulty maintaining a consistent study routine.
- Time-consuming manual task management.
- Lack of an interactive assistant for academic organisation.

StudyMate AI aims to address these challenges through an AI-powered conversational system that makes academic task management easier and more accessible.

## 3. Project Objectives

The primary objectives of StudyMate AI are:

1. To develop an intelligent academic assistant using artificial intelligence.
2. To provide an easy-to-use interface through Telegram.
3. To allow students to create and organise study tasks using natural-language messages.
4. To automatically extract relevant task information from student messages.
5. To store academic tasks in Google Sheets.
6. To maintain task details such as subject, topic, due date, priority and progress.
7. To provide friendly and interactive responses to students.
8. To reduce the manual effort involved in maintaining a study planner.

## 4. Key Features

### 4.1 AI-Powered Conversational Assistant

StudyMate AI uses Google Gemini AI to understand messages sent by students through Telegram.

Students can communicate with the assistant using natural language instead of following complicated commands for ordinary conversations.

### 4.2 Telegram Bot Integration

The system provides a Telegram-based interface through which students can interact with StudyMate AI.

Students can send messages directly to the bot without opening a separate web application.

### 4.3 Study Task Creation

Students can request the assistant to add academic activities to their study planner.

For example:

"Add a task to study Python functions and practise 10 programs. Set the priority to High and the due date to 8 December 2026."

The AI Agent processes the message and extracts the relevant task information.

### 4.4 Intelligent Information Extraction

The AI Agent identifies and organises the following information:

- Student Name
- Subject
- Topic
- Task Description
- Due Date
- Status
- Priority
- Progress

Default values are assigned for fields such as status, priority and progress when appropriate.

### 4.5 Automatic Google Sheets Integration

Once a study task is processed through the workflow, its structured information is automatically stored in Google Sheets.

This provides a centralised record of the student's academic tasks.

### 4.6 Interactive Responses

StudyMate AI can respond to general messages and greetings using natural-language responses, making interaction more user-friendly.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| Google Gemini AI | Natural-language understanding and AI responses |
| Telegram Bot API | Student interaction interface |
| Google Sheets | Study task storage and management |
| Structured Output Parser | Organising AI-generated task information |

## 6. System Architecture

StudyMate AI follows an automation-based architecture in which different services communicate through an n8n workflow.

The major components include:

**1. Telegram Trigger**

Receives messages sent by students through the Telegram bot and starts the automation workflow.

**2. AI Agent**

Processes the incoming message using Google Gemini AI. It understands the student's request and extracts the required information.

**3. Structured Output Parser**

Organises the AI Agent's response into predefined fields so that task information can be processed consistently.

**4. IF Node**

Checks the incoming request and determines which workflow branch should be executed.

**5. Google Sheets Integration**

Stores the extracted study task details in the connected spreadsheet when the request follows the task-creation branch.

**6. Telegram Response Node**

Sends a response back to the student through Telegram for messages handled by the conversational branch.

## 7. Workflow Explanation

The basic workflow of StudyMate AI operates as follows:

1. A student sends a message to the StudyMate AI Telegram bot.
2. The Telegram Trigger receives the message.
3. The AI Agent processes the message using Google Gemini AI.
4. The Structured Output Parser organises the generated information.
5. The IF Node checks whether the message follows the task-creation condition.
6. If the condition is true, the extracted task details are sent to Google Sheets.
7. If the condition is false, the workflow sends an AI-generated response through Telegram.

This automated process connects artificial intelligence, messaging and cloud-based data storage in a single workflow.

## 8. Example Use Case

A student wants to prepare for an upcoming Python examination.

The student sends the following message:

"Add task: Study Python functions and practise 10 programs. Priority: High. Due date: 8 December 2026."

StudyMate AI processes the message and extracts the information into structured fields.

The task is then stored in Google Sheets with details such as:

- Subject: Python Programming
- Topic: Functions
- Task: Study functions and practise 10 programs.
- Due Date: 8 December 2026
- Status: Pending
- Priority: High
- Progress: 0%

This allows the student to maintain a digital record of study activities.

## 9. Advantages

- Simple and accessible Telegram-based interface.
- AI-powered natural-language interaction.
- Automated study task organisation.
- Reduced manual data entry.
- Centralised task storage using Google Sheets.
- Easy integration of multiple online services.
- Flexible workflow automation.
- Can be extended with additional academic management features.

## 10. Future Enhancements

The system can be extended with additional features to make it a more comprehensive academic management platform.

Possible enhancements include:

- Student identification and personalised profiles.
- Viewing pending and completed study tasks.
- Updating task status and completion progress.
- Automated assignment deadline reminders.
- Daily and weekly study progress reports.
- Personalised study timetable generation.
- Subject-wise academic performance tracking.
- Improved task recognition and natural-language commands.

## 11. Installation and Setup

The project can be recreated using the following services:

**Prerequisites:**
- An n8n account or self-hosted n8n instance.
- A Telegram account.
- A Telegram bot created using BotFather.
- A Google Gemini API key.
- A Google account with access to Google Sheets.

**Basic Setup:**

1. Create a Telegram bot using BotFather.
2. Configure Telegram credentials in n8n.
3. Obtain a Google Gemini API key.
4. Configure the Gemini Chat Model in the AI Agent.
5. Create a Google spreadsheet for storing study tasks.
6. Configure Google Sheets credentials in n8n.
7. Import the exported StudyMate AI workflow JSON into n8n.
8. Configure the required credentials and connections.
9. Test the workflow using Telegram messages.

Note: API keys, bot tokens and other private credentials must be configured separately. They should never be published in the GitHub repository.

## 12. Project Repository Contents

The GitHub repository contains the project documentation, exported n8n workflow and screenshots demonstrating the implementation.

- `README.md` – Project documentation.
- `StudyMate-AI-Workflow.json` – Exported n8n workflow.
- `screenshots/` – Project screenshots.

## 13. Conclusion

StudyMate AI demonstrates how artificial intelligence and workflow automation can be combined to solve a practical problem faced by students.

By integrating Telegram, Google Gemini AI, n8n and Google Sheets, the project provides an interactive approach to academic task organisation and management.

The system reduces the effort involved in maintaining study records and creates a foundation for a more advanced intelligent learning assistant.

StudyMate AI is designed to make academic planning simpler, smarter and more organised.

---

**Project Name:** StudyMate AI – Smart Study Management System

**Project Category:** Artificial Intelligence and Workflow Automation

**Developed As:** Student Practical Project – Oltrix Education
