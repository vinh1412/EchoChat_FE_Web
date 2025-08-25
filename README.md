# EchoChat

## 📋 Project Description

**EchoChat** In the digital age, the demand for online communication and
interaction has become increasingly popular and essential. Messaging
applications such as Zalo, Messenger, and Telegram play an important
role in connecting people, supporting learning, working, and
entertainment.\
The project "Building a Chat Application on Web and Mobile Platforms"
aims to develop a cross-platform real-time chat system that supports
personal and group messaging, is easy to use, and provides a
user-friendly interface. The application is built using popular
technologies such as React (Web), React Native (Mobile), Java - Spring
Boot, and Socket.io (Realtime communication).

### 🎯 Main Objectives

- Build a chat application that works on both web and mobile
  platforms.
- Support one-to-one and group real-time messaging.
- Provide essential features: sending text messages, images, emojis,
  online/offline status, creating and managing groups.
- Integrate user registration, login, and user management features.
- Ensure information security and system performance.
- Deliver a simple, friendly, and easy-to-use user interface.

### ✨ Key Features

- **Sign Up/Login with OTP verification**: Users enter their phone
  number to register or log in. The system sends a 6-digit OTP to the
  phone via AWS SNS (Simple Notification Service) or Firebase
  Authentication. Users must enter the correct OTP to continue. The
  OTP has a TTL of 3-5 minutes.
- **Profile update**: After logging in, users can update their avatar,
  display name, short description... Images are stored on services
  like Cloudinary.
- **Friend search**: Search for friends by name or phone number.
- **Real-time text messaging**: WebSocket is used for instant message
  transmission between clients. Messages are stored in MongoDB for
  later retrieval.
- **Send images, videos, and file attachments**: Supports sending
  images, videos, or documents. Files are uploaded to Cloudinary, then
  links are shared with recipients.
- **Group chat**: Create group chats, set group names and avatars.
  Group creators (admins) can add/remove members.
- **Friend management**: Send, accept, or decline friend requests.
  Friend lists update in real-time.
- **OTP verification when changing phone number**: If users change
  their phone number, the system will send a new OTP via AWS SNS or
  Firebase Authentication to verify it.
- **Logout**: Clear session, tokens, and disconnect Socket when the
  user logs out.

## 🛠 Tech Stack

### Frontend

- Framework/Library: React.js, React Native, React Router, Axios, MUI
- CSS Framework: Bootstrap
- State Management: ReduxToolkit, React-Query

### Backend

- Programming Language: Java
- Framework: Spring Boot
- Database: MongoDB

### DevOps & Tools

- Cloud Platform: AWS EC2, AWS SNS, Firebase Authentication, Cloudinary
- Containerization: Docker, Docker Compose

## 📊 Diagram

### Use Case Diagram
![Picture1](https://github.com/user-attachments/assets/2f83092d-0677-4534-a946-a0f8a2b4c9b2)

### Class Diagram
<img width="1343" height="1002" alt="Picture2" src="https://github.com/user-attachments/assets/980e0140-9789-433e-b7bc-e36e2eb6e4fc" />

## 🏗 System Architecture

                                    Client (Web FE / Mobile)
                                                ↓
                                    REST API (Controller Layer)
                                                ↓
                                    Service Layer (Business Logic)
                                                ↓
                                    Repository Layer (Data Access)
                                                ↓
                                        Entity / Model
                                                ↓
                                        Database (MongoDB)

## 🚀 Installation Guide

### System Requirements

- Node.js >= 16.0.0
- npm >= 8.0.0
- MongoDB >= 7.0

### Installation & Run

```bash
# Clone repository
git clone https://github.com/[username]/Project_NewTechnology.git
cd Project_NewTechnology

# Install dependencies
npm install

# Create environment file
cp .env

# Start development server
npm run dev
```

### Environment Variables

```env frontend web
VITE_FIREBASE_API_KEY=example
VITE_FIREBASE_AUTH_DOMAIN=example
VITE_FIREBASE_PROJECT_ID=example
VITE_FIREBASE_STORAGE_BUCKET=example
VITE_FIREBASE_MESSAGING_SENDER_ID=example
VITE_FIREBASE_APP_ID=example
VITE_FIREBASE_MEASUREMENT_ID=example
VITE_GIPHY_API_KEY=example
VITE_API_URL=http://localhost:8080/api/v1
VITE_WS_URL=http:/localhost:8080/ws
```

```env frontend mobile
GIPHY_API_KEY=example
```

```env backend
SPRING_DATA_MONGODB_URI=example
RSA_PRIVATE_KEY=classpath:certs/private.pem
RSA_PUBLIC_KEY=classpath:certs/public.pem
AWS_ACCESS_KEY_ID=example
AWS_SECRET_ACCESS_KEY=example
AWS_REGION=example
CLOUDINARY_NAME=example
CLOUDINARY_API_KEY=example
CLOUDINARY_API_SECRET=example
```

## 📚 API Documentation

### Main Endpoints

#### Authentication

```http
POST /api/v1/auth/sign-up
POST /api/v1/auth/sign-in
POST /api/v1/auth/refresh-token
```

#### Conversation

```http
GET    /api/v1/conversations/:id                               # Get conversation by ID
POST   /api/v1/conversations/createConversationGroup           # Create a group conversation
GET    /api/v1/conversations/getAllConversationsByUserId/:id   # Get all by user ID
PUT    /api/v1/conversations/update-group-name                 # Update group name
DELETE /api/v1/conversations/dissolve/:id                      # Dissolve group
```

### Sample Request/Response

```json
// POST /api/v1/auth/sign-up
{
  "display_name": "Nguyen Van A",
  "phone": "phone",
  "password": "12345678",
  "gender": "MALE",
  "dob": "1999-12-12"
}

// Response
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Nguyen Van A",
    "phone": "phone",
    "role": "ROLE_USER",
    "gender": "MALE",
    "dob": "1999-12-12",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

## 📁 Project Structure

    Chat_WebFE/
    │
    ├── src/
    │   ├── api/           # API calls (axios/fetch), request management
    │   ├── assets/        # Static resources: images, icons, fonts, global CSS...
    │   ├── components/    # Reusable components (button, input, modal, ...)
    │   ├── config/        # Config files (env, constants, API base URL...)
    │   ├── context/       # React Context API for global state management
    │   ├── hooks/         # Custom hooks (useAuth, useChat, useDebounce, ...)
    │   ├── modules/       # Feature-based modules (Auth, Chat, User)
    │   ├── pages/         # Main pages (Home, Login, Register, ...)
    │   ├── redux/         # State management (slice, store, actions, reducers)
    │   ├── services/      # Business logic handling (chat service, auth service)
    │   └── utils/         # Utility functions (format date, validate form, constants...)

    Chat_BE/
    │
    ├── src/
    │   ├── auths/          # Authentication & Authorization (JWT, Security Config...)
    │   ├── config/         # App configuration (CORS, Database, Security...)
    │   ├── controllers/    # REST API Controllers
    │   ├── dtos/           # Data Transfer Objects: request/response models
    │   ├── entities/       # Entities mapped to DB tables (JPA/Hibernate)
    │   ├── enums/          # Common Enums (Role, Status, Type...)
    │   ├── exceptions/     # Exception handling & Custom Handlers
    │   ├── repositories/   # Data Access Layer (JPA Repositories / Queries)
    │   ├── services/       # Business Logic Layer
    │   └── utils/          # Utility functions (helpers, constants, utils)

### Cloud Deployment

The project is deployed on EC2 at: [URL]

## 🔐 Security

- JWT Authentication
- HTTPS/TLS encryption
- Input validation & sanitization
- CORS configuration

## 📸 Screenshots / Demo Screens

### Web Screen
- Web Messaging Screen
<img width="915" height="515" alt="image" src="https://github.com/user-attachments/assets/5e9e68bc-0ad7-4d31-9249-4f2a929cf59f" />


- Web Interface for Joining Groups via QR Code
<img width="915" height="515" alt="image" src="https://github.com/user-attachments/assets/050c9231-bd71-456e-968f-814868b43f2c" />


- Web Friends List Screen
<img width="915" height="515" alt="image" src="https://github.com/user-attachments/assets/9d7cdfae-8f68-4d62-940a-63eb37c35ada" />

### Mobile Screen
- Mobile interface friend list
<img width="625" height="1313" alt="image" src="https://github.com/user-attachments/assets/19859824-5d99-4f9a-937f-26b96eeef8e1" />


- Mobile messaging interface
<img width="627" height="1320" alt="image" src="https://github.com/user-attachments/assets/05368f11-596a-4d96-a2a4-8df762e14e32" />


- Mobile interface conversation details
<img width="633" height="1313" alt="image" src="https://github.com/user-attachments/assets/f81173e9-1cd0-4df4-bf77-070c1b36193d" />

## 🤝 Contribution Guidelines

1.  Fork the repository
2.  Create a feature branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your changes (`git commit -m '[ADD] some AmazingFeature'`)
4.  Push to the branch (`git push origin feature/AmazingFeature`)
5.  Create a Pull Request

## 👥 Team

- **Tran Hien Vinh** - Backend Developer -
  [@vinh1412](https://github.com/vinh1412)
- **Nguyen Tan Thai Duong** - Frontend Developer -
  [@DuongGB](https://github.com/DuongGB)
- **Phan Tien Sinh** - Backend/Mobile Developer -
  [@TienSinh03](https://github.com/TienSinh03)
- **Tran Minh Tien** - Frontend Developer -
  [@tienminhtran](https://github.com/tienminhtran)
- **Ngo Van Toan** - Backend Developer -
  [@vantoan24-iuh](https://github.com/vantoan24-iuh)

## 📄 License

This project is developed for educational and research purposes.

---

**⭐ If you find this project useful, please give it a star!**
