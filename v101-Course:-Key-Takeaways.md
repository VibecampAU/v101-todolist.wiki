### 1. Course Objective
Our objective is straightforward: to adopt a shared coding tool that will serve as our standard for vibe development. This will help streamline work across teams, making our solutions easier to support and maintain across both BlueHex and Vibecamp platforms.

### 2. Our Blueprint
The diagram below outlines our selected coding agent and tech stack. By standardising on a single stack, we can work more efficiently and easily support one another when tasks overlap.
<img width="800" height="350" alt="Screenshot_2025-12-04_at_6 47 29_pm" src="https://github.com/user-attachments/assets/59e0c376-7d91-488a-906e-918caad0e01e" />


### 3. First Principles of Programming
* Input → Process → Output
* CRUD (Create, Read, Update, Delete)
* Control Flow (Sequential, Conditional, Iteration) 

### 4. What is MVC?
MVC stands for Model-View-Controller. It's a design pattern that helps organize code into three main parts as shown below.
```
┌─────────────────────────────────────────────────────────┐
│                    MVC Architecture                     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────┐      ┌──────────────┐      ┌──────────┐   │
│  │   VIEW   │◄─────┤  CONTROLLER  │─────►│  MODEL   │   │
│  │          │      │              │      │          │   │
│  │ (Display)│      │  (Business   │      │  (Data)  │   │
│  │          │      │   Logic)     │      │          │   │
│  └──────────┘      └──────────────┘      └──────────┘   │
│       ▲                    │                    ▲       │
│       │                    │                    │       │
│       └────────────────────┴────────────────────┘       │
│                          │                              │
│                    ┌─────▼─────┐                        │
│                    │  DATABASE │                        │
│                    └───────────┘                        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

```mermaid
sequenceDiagram
    participant User
    participant View
    participant Controller
    participant Model
    participant Database

    User->>View: 1. Fills form & clicks "Add Todo"
    View->>Controller: 2. Sends POST request to /api/todos/
    Controller->>Controller: 3. Validates input data
    Controller->>Model: 4. Calls create_todo()
    Model->>Database: 5. INSERT INTO todo (title, completed)
    Database-->>Model: 6. Returns new todo with ID
    Model-->>Controller: 7. Returns Todo object
    Controller->>View: 8. Returns success response
    View->>User: 9. Shows new todo in list
```
[Read more about MVC](https://github.com/VibecampAU/v101-todolist/blob/main/LESSON_01_MVC_ARCHITECTURE.md)

### 5. MODEL | Understanding ORM (Object-Relational Mapping)

**ORM** stands for **Object-Relational Mapping**. It's a technique that lets us interact with databases using Python objects instead of writing raw SQL. Code can be database flavour-agnostic.

```mermaid
graph LR
    A[Python Object] -->|ORM Maps| B[SQL Query]
    B -->|Executes| C[Database]
    C -->|Returns| D[Database Rows]
    D -->|ORM Converts| E[Python Objects]
```

[Read more about MODEL](https://github.com/VibecampAU/v101-todolist/blob/main/LESSON_02_MODEL.md)

### 6. Exploring the ToDo List project
We use a ToDo list project to showcase data flow in an MVC architecture. 
* [Link to Project Repo](https://github.com/VibecampAU/v101-todolist)
* [Link to Live Deployment](https://v101-todolist.fly.dev/api/todos/)

### 7. Homework 1
1. Pick any Australian open data from [here](https://educationexpress.uts.edu.au/blog/2021/01/14/free-open-datasets-next-project/).
2. Use Vibecamp's cursor rules to develop a tiny app which include SQLite as database of choice.   
3. Just run it locally in your machine and record a session to explain what you have done. You can use Loom or any recording tool. 
4. Share your recording in #creations channel in Vibecamp discord.
5. I am expecting your app to look-and-feel like this -> https://acnc.fly.dev/ reason being that design is part of our cursor rules. 

Tip: Try to leverage the power of Cursor whenever possible. Like for the above https://acnc.fly.dev/, I just get prepared a blank repo with the cursor rules in there, downloaded the ACNC open data https://www.data.gov.au/data/organization/acnc, put it in the same repo and tell cursor to use the existing cursor rules to develop an explorer type of app where there is a search and filter boxes and outputs the results in a card like style. That's it then a series of tweaking with Cursor. 

***
## Useful Links
* [Cursor Rules](https://github.com/VibecampAU/v101-todolist/tree/main/.cursor/rules)
* [Cursor Learn](https://github.com/VibecampAU/v101-knowledgebase/wiki/Cursor-Learn)
* [DB Browser for SQLite](https://sqlitebrowser.org/)

## Meetings
* [Meeting 2 Recording](https://drive.google.com/file/d/1ztLShQxL0Y6VTRGQiWZHwVclcoKbRILR/view?usp=sharing)
* [Meeting 2 Notes by Gemini](https://docs.google.com/document/d/1BOLoLsJ4JX0TWCT-yS0PkEt4rkd-T7GC57T283nn98o/edit?usp=sharing)


