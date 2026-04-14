# College Alumni Networking & Mentorship Platform

A full-stack MERN application that connects **students** and **alumni** for mentorship, career support, networking, and opportunity sharing.

## 1) Introduction
The College Alumni Networking & Mentorship Platform is a web-based system designed to:
- Improve communication between students and alumni.
- Provide a centralized space for mentorship and networking.
- Help students gain industry insights, guidance, and referrals.

## 2) Project Description
This platform enables structured interaction across three roles:
- **Student**
- **Alumni**
- **Administrator**

Core user actions:
- Create and manage profiles
- Explore alumni networks
- Send and manage mentorship requests
- Share and discover internships/jobs
- Communicate through messaging
- Track mentorship activities

## 3) Problem Statement
Many colleges currently rely on disconnected channels (social media groups, word of mouth, ad-hoc messaging), which creates several issues:
- No structured communication workflow
- Difficulty finding alumni in specific industries
- Limited access to mentorship opportunities
- No centralized place for internships/jobs
- Unorganized and non-searchable alumni networks

This platform addresses the gap with a dedicated digital networking and mentorship system.

## 4) Example Scenario
1. A student interested in software engineering logs in.
2. The student filters alumni by industry and skills.
3. The student sends a mentorship request.
4. An alumnus accepts and shares guidance on:
   - Career paths
   - Internship strategy
   - Interview preparation
   - Industry trends
5. Alumni can also post openings that students can discover and apply to.

## 5) System Architecture (MERN)

### Frontend Layer (React)
- Role-based dashboards (Student / Alumni / Admin)
- Profile management UI
- Alumni search and discovery views
- Mentorship request interface
- Opportunities and messaging screens

### Backend Layer (Node.js + Express)
- REST APIs and business logic
- User and profile management
- Mentorship request lifecycle handling
- Opportunity posting and retrieval
- Messaging services

### Database Layer (MongoDB + Mongoose)
Stores:
- Users
- Mentorship requests
- Opportunities
- Messages

### Authentication & Authorization
- JWT-based authentication
- Role-based access control for Student, Alumni, and Admin

## 6) ER Model

### Entities

#### User
- `userId`
- `name`
- `email`
- `password`
- `role` (Student / Alumni / Admin)
- `skills`
- `industry`
- `experience`
- `createdAt`

#### MentorshipRequest
- `requestId`
- `studentId`
- `alumniId`
- `message`
- `status` (Pending / Accepted / Rejected)
- `requestedAt`

#### Opportunity
- `opportunityId`
- `title`
- `description`
- `company`
- `postedBy`
- `createdAt`

#### Message
- `messageId`
- `senderId`
- `receiverId`
- `content`
- `sentAt`

### Relationships
- One **Student User** can send many **MentorshipRequests**.
- One **Alumni User** can receive many **MentorshipRequests**.
- One **Alumni User** can post many **Opportunities**.
- One **Opportunity** belongs to one **Alumni User**.
- One **User** can send and receive many **Messages**.
- One **MentorshipRequest** connects one Student and one Alumni.

## 7) System Flow
1. User registration
2. JWT-based authentication
3. Profile creation/update
4. Alumni discovery
5. Mentorship request submission
6. Mentorship response (accept/reject)
7. Student–alumni communication
8. Opportunity sharing and networking growth

## 8) User Flow
- Register / Login
- Create profile
- Search alumni
- Connect via mentorship request
- Communicate
- Explore opportunities
- Continue mentorship/networking interactions

## 9) Prerequisites

### Frontend
- React components
- React hooks
- React Router
- Axios
- TailwindCSS or CSS fundamentals

### Backend
- Node.js fundamentals
- Express routing
- REST API design
- Middleware patterns
- JWT authentication

### Database
- MongoDB document modeling
- Mongoose ODM
- CRUD operations
- Schema design

### Additional
- Role-based authorization
- Messaging and networking workflows
- Form validation

## 10) Required Technologies

### Frontend
- React.js
- TailwindCSS / Material UI
- Axios

### Backend
- Node.js
- Express.js
- JWT
- bcrypt

### Database
- MongoDB
- Mongoose

### Development Tools
- Git + GitHub
- VS Code
- Postman / Thunder Client

## 11) Suggested MongoDB Collections

### `users`
- `_id`
- `name`
- `email`
- `password`
- `role`
- `skills`
- `industry`
- `experience`
- `createdAt`

### `mentorshipRequests`
- `_id`
- `studentId`
- `alumniId`
- `message`
- `status`
- `requestedAt`

### `opportunities`
- `_id`
- `title`
- `description`
- `company`
- `postedBy`
- `createdAt`

### `messages`
- `_id`
- `senderId`
- `receiverId`
- `content`
- `sentAt`

## 12) Key Features
- Secure signup/login with JWT
- Role-based access control
- Profile creation and profile updates
- Alumni search by industry/skills
- Mentorship request workflow
- In-platform communication
- Job/internship opportunity posting and discovery

## 13) Optional Advanced Features
- Skill-based mentor recommendation
- Real-time chat (WebSockets)
- Video mentorship sessions
- Alumni events module
- Networking groups/communities
- AI-powered career guidance

## 14) Learning Outcomes
By building this project, developers practice:
- End-to-end MERN development
- Platform architecture and role modeling
- Authentication and authorization
- Messaging and mentorship system design
- REST API development
- MongoDB schema design
- Building scalable web applications
