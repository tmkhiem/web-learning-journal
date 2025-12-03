# Frontend and Backend

## Introduction

Modern web applications are divided into two main parts:

- **Frontend**: What users see and interact with (client-side)
- **Backend**: The server, database, and application logic (server-side)

Understanding the distinction between these two is fundamental to web development.

## Frontend (Client-Side)

### What is the Frontend?

The frontend is everything that runs in the user's web browser. It's responsible for:

- Displaying the user interface
- Handling user interactions
- Providing a responsive and intuitive experience

### Frontend Technologies

**Core Technologies:**
- **HTML**: Structure and content
- **CSS**: Styling and layout
- **JavaScript**: Interactivity and dynamic behavior

**Popular Frameworks and Libraries:**
- **React**: Component-based UI library by Facebook
- **Vue.js**: Progressive framework for building user interfaces
- **Angular**: Full-featured framework by Google
- **Svelte**: Compiler-based framework

**Additional Tools:**
- **Build Tools**: Webpack, Vite, Parcel
- **CSS Frameworks**: Bootstrap, Tailwind CSS, Material-UI
- **State Management**: Redux, Vuex, MobX

### Frontend Responsibilities

```javascript
// Example: Frontend form validation
function validateForm(formData) {
    if (formData.email.length === 0) {
        showError('Email is required');
        return false;
    }
    
    if (!isValidEmail(formData.email)) {
        showError('Invalid email format');
        return false;
    }
    
    return true;
}

// Sending data to backend
async function submitForm(formData) {
    if (!validateForm(formData)) return;
    
    try {
        const response = await fetch('/api/submit', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(formData)
        });
        
        const result = await response.json();
        displaySuccess(result.message);
    } catch (error) {
        displayError('Submission failed');
    }
}
```

### Frontend Workflow

1. User interacts with the page (clicks, types, etc.)
2. JavaScript captures the event
3. Frontend validates input (basic checks)
4. Sends request to backend API
5. Receives response from backend
6. Updates the UI based on the response

## Backend (Server-Side)

### What is the Backend?

The backend runs on a server and handles:

- Business logic and data processing
- Database operations
- Authentication and authorization
- API endpoints for frontend communication
- Data validation and security

### Backend Technologies

**Programming Languages:**
- **JavaScript/TypeScript**: Node.js, Express.js, Nest.js
- **Python**: Django, Flask, FastAPI
- **Java**: Spring Boot, Java EE
- **PHP**: Laravel, Symfony
- **Ruby**: Ruby on Rails
- **C#**: ASP.NET Core
- **Go**: Gin, Echo

**Databases:**
- **Relational (SQL)**: PostgreSQL, MySQL, SQLite
- **NoSQL**: MongoDB, Redis, Cassandra
- **Cloud**: Firebase, AWS DynamoDB

**Additional Tools:**
- **API Design**: REST, GraphQL, gRPC
- **Authentication**: JWT, OAuth, Passport.js
- **Caching**: Redis, Memcached
- **Message Queues**: RabbitMQ, Apache Kafka

### Backend Responsibilities

```javascript
// Example: Backend API endpoint (Node.js/Express)
const express = require('express');
const app = express();

// Middleware for parsing JSON
app.use(express.json());

// POST endpoint to handle form submission
app.post('/api/submit', async (req, res) => {
    try {
        // Extract data from request
        const { email, name, message } = req.body;
        
        // Validate data (server-side validation is crucial!)
        if (!email || !isValidEmail(email)) {
            return res.status(400).json({ 
                error: 'Invalid email address' 
            });
        }
        
        // Process business logic
        const userId = await authenticateUser(email);
        
        // Save to database
        const submission = await database.submissions.create({
            userId,
            name,
            email,
            message,
            timestamp: new Date()
        });
        
        // Send success response
        res.status(201).json({
            success: true,
            message: 'Submission received',
            id: submission.id
        });
        
    } catch (error) {
        console.error('Submission error:', error);
        res.status(500).json({ 
            error: 'Internal server error' 
        });
    }
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

### Backend Workflow

1. Receives HTTP request from frontend
2. Authenticates and authorizes the request
3. Validates input data thoroughly
4. Executes business logic
5. Interacts with the database
6. Prepares and sends response back to frontend

## Frontend-Backend Communication

### RESTful API

REST (Representational State Transfer) is a common architecture for API design:

```javascript
// Frontend making API calls
// GET - Retrieve data
fetch('/api/users/123')
    .then(res => res.json())
    .then(user => console.log(user));

// POST - Create new resource
fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: 'John', email: 'john@example.com' })
});

// PUT - Update resource
fetch('/api/users/123', {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: 'John Doe' })
});

// DELETE - Remove resource
fetch('/api/users/123', { method: 'DELETE' });
```

### JSON Data Format

JavaScript Object Notation (JSON) is the standard format for data exchange:

```json
{
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com",
    "roles": ["user", "admin"],
    "profile": {
        "age": 30,
        "city": "New York"
    }
}
```

## Full-Stack Development

A **full-stack developer** works on both frontend and backend, understanding:

- How to build user interfaces
- How to design and implement APIs
- How to work with databases
- How frontend and backend integrate

### Example Full-Stack Flow

**User Action**: Submit a login form

1. **Frontend**:
   - Validates email and password format
   - Sends POST request to `/api/login`

2. **Backend**:
   - Receives credentials
   - Validates against database
   - Generates authentication token (JWT)
   - Returns token to frontend

3. **Frontend**:
   - Stores token (in localStorage or cookies)
   - Redirects user to dashboard
   - Includes token in subsequent API requests

4. **Backend**:
   - Verifies token on protected endpoints
   - Returns requested data if authorized

## Security Considerations

### Frontend Security

- Never store sensitive data (passwords, API keys) in frontend code
- Validate user input to prevent XSS attacks
- Use HTTPS to encrypt data in transit
- Implement CORS policies properly

### Backend Security

- Always validate and sanitize input data
- Use parameterized queries to prevent SQL injection
- Implement proper authentication and authorization
- Hash passwords before storing (never store plain text)
- Rate limit API endpoints to prevent abuse
- Keep dependencies updated

```javascript
// Example: Password hashing (Node.js with bcrypt)
const bcrypt = require('bcrypt');

// Hashing a password
async function hashPassword(plainPassword) {
    const saltRounds = 10;
    return await bcrypt.hash(plainPassword, saltRounds);
}

// Verifying a password
async function verifyPassword(plainPassword, hashedPassword) {
    return await bcrypt.compare(plainPassword, hashedPassword);
}
```

## Deployment

### Frontend Deployment

Common platforms:
- **Netlify**: Static site hosting with CI/CD
- **Vercel**: Optimized for frameworks like Next.js
- **GitHub Pages**: Free hosting for static sites
- **AWS S3 + CloudFront**: Scalable static hosting

### Backend Deployment

Common platforms:
- **Heroku**: Easy deployment for various languages
- **AWS EC2/ECS**: Full control over infrastructure
- **Google Cloud Platform**: Scalable cloud services
- **DigitalOcean**: Simple virtual private servers
- **Railway**: Modern deployment platform

## Key Takeaways

- **Frontend** runs in the browser and handles the user interface
- **Backend** runs on servers and handles data, logic, and security
- Frontend and backend communicate through APIs (typically REST or GraphQL)
- JSON is the standard format for data exchange
- Security must be implemented on both frontend and backend
- Full-stack developers work across both layers
- Modern web applications require both frontend and backend to work together

## Next Steps

Learn about [Separation of Concerns](./05-separation-of-concerns.md) to understand best practices for organizing your code and maintaining a clean architecture.
