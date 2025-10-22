# Employee App Backend Integration Guide

## Complete Backend Implementation with MongoDB Atlas

This guide provides the complete backend code for your Employee App with MongoDB Atlas integration, following all the requirements specified.

---

## 📋 Requirements Checklist

✅ **GET API** - Retrieve all employees and single employee  
✅ **POST API** - Add new employee to database  
✅ **PUT API** - Update employee information  
✅ **DELETE API** - Delete single employee  
✅ **Node modules** - All required modules initialized  
✅ **MongoDB Atlas** - Connection configuration included  
✅ **Static files** - Serves frontend dist/build files  

---

## 🚀 Complete app.js Code

```javascript
// Import required modules
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const path = require('path');
require('dotenv').config();

// Initialize Express app
const app = express();

// Middleware
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Serve static files from dist/build folder
app.use(express.static(path.join(__dirname, 'dist')));

// MongoDB Atlas Connection
const MONGODB_URI = process.env.MONGODB_URI || 'your-mongodb-atlas-connection-string';

mongoose.connect(MONGODB_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true
})
.then(() => {
  console.log('Successfully connected to MongoDB Atlas');
})
.catch((error) => {
  console.error('Error connecting to MongoDB Atlas:', error);
  process.exit(1);
});

// Define Employee Schema
const employeeSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true
  },
  designation: {
    type: String,
    required: [true, 'Designation is required'],
    trim: true
  },
  location: {
    type: String,
    required: [true, 'Location is required'],
    trim: true
  },
  salary: {
    type: Number,
    required: [true, 'Salary is required'],
    min: [0, 'Salary cannot be negative']
  }
}, {
  timestamps: true
});

// Create Employee Model
const Employee = mongoose.model('Employee', employeeSchema);

// ===================== API ROUTES =====================

// GET - Retrieve all employees
app.get('/api/employees', async (req, res) => {
  try {
    const employees = await Employee.find().sort({ createdAt: -1 });
    res.status(200).json({
      success: true,
      count: employees.length,
      data: employees
    });
  } catch (error) {
    console.error('Error fetching employees:', error);
    res.status(500).json({
      success: false,
      message: 'Error fetching employees',
      error: error.message
    });
  }
});

// GET - Retrieve single employee by ID
app.get('/api/employees/:id', async (req, res) => {
  try {
    const employee = await Employee.findById(req.params.id);
    
    if (!employee) {
      return res.status(404).json({
        success: false,
        message: 'Employee not found'
      });
    }
    
    res.status(200).json({
      success: true,
      data: employee
    });
  } catch (error) {
    console.error('Error fetching employee:', error);
    
    // Handle invalid ObjectId format
    if (error.kind === 'ObjectId') {
      return res.status(404).json({
        success: false,
        message: 'Employee not found'
      });
    }
    
    res.status(500).json({
      success: false,
      message: 'Error fetching employee',
      error: error.message
    });
  }
});

// POST - Add new employee to database
app.post('/api/employees', async (req, res) => {
  try {
    // Validate request body
    const { name, designation, location, salary } = req.body;
    
    if (!name || !designation || !location || !salary) {
      return res.status(400).json({
        success: false,
        message: 'Please provide all required fields: name, designation, location, salary'
      });
    }
    
    // Create new employee
    const newEmployee = new Employee({
      name,
      designation,
      location,
      salary
    });
    
    // Save to database
    const savedEmployee = await newEmployee.save();
    
    res.status(201).json({
      success: true,
      message: 'Employee added successfully',
      data: savedEmployee
    });
  } catch (error) {
    console.error('Error creating employee:', error);
    
    // Handle validation errors
    if (error.name === 'ValidationError') {
      const messages = Object.values(error.errors).map(err => err.message);
      return res.status(400).json({
        success: false,
        message: 'Validation Error',
        errors: messages
      });
    }
    
    res.status(500).json({
      success: false,
      message: 'Error creating employee',
      error: error.message
    });
  }
});

// PUT - Update employee information
app.put('/api/employees/:id', async (req, res) => {
  try {
    const { name, designation, location, salary } = req.body;
    
    // Validate at least one field is provided
    if (!name && !designation && !location && !salary) {
      return res.status(400).json({
        success: false,
        message: 'Please provide at least one field to update'
      });
    }
    
    // Find and update employee
    const updatedEmployee = await Employee.findByIdAndUpdate(
      req.params.id,
      { name, designation, location, salary },
      { 
        new: true,  // Return updated document
        runValidators: true  // Run schema validators
      }
    );
    
    if (!updatedEmployee) {
      return res.status(404).json({
        success: false,
        message: 'Employee not found'
      });
    }
    
    res.status(200).json({
      success: true,
      message: 'Employee updated successfully',
      data: updatedEmployee
    });
  } catch (error) {
    console.error('Error updating employee:', error);
    
    // Handle invalid ObjectId format
    if (error.kind === 'ObjectId') {
      return res.status(404).json({
        success: false,
        message: 'Employee not found'
      });
    }
    
    // Handle validation errors
    if (error.name === 'ValidationError') {
      const messages = Object.values(error.errors).map(err => err.message);
      return res.status(400).json({
        success: false,
        message: 'Validation Error',
        errors: messages
      });
    }
    
    res.status(500).json({
      success: false,
      message: 'Error updating employee',
      error: error.message
    });
  }
});

// DELETE - Delete single employee from database
app.delete('/api/employees/:id', async (req, res) => {
  try {
    const deletedEmployee = await Employee.findByIdAndDelete(req.params.id);
    
    if (!deletedEmployee) {
      return res.status(404).json({
        success: false,
        message: 'Employee not found'
      });
    }
    
    res.status(200).json({
      success: true,
      message: 'Employee deleted successfully',
      data: deletedEmployee
    });
  } catch (error) {
    console.error('Error deleting employee:', error);
    
    // Handle invalid ObjectId format
    if (error.kind === 'ObjectId') {
      return res.status(404).json({
        success: false,
        message: 'Employee not found'
      });
    }
    
    res.status(500).json({
      success: false,
      message: 'Error deleting employee',
      error: error.message
    });
  }
});

// Serve frontend application - This should be the last route
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'dist', 'index.html'));
});

// Start server
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});

// Handle unhandled promise rejections
process.on('unhandledRejection', (err) => {
  console.error('Unhandled Promise Rejection:', err);
  process.exit(1);
});
```

---

## 📦 package.json

```json
{
  "name": "employee-app-backend",
  "version": "1.0.0",
  "description": "Employee Management App Backend with MongoDB Atlas",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "express",
    "mongodb",
    "mongoose",
    "rest-api",
    "crud"
  ],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.0",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

---

## 🔐 .env.example

Create a `.env` file with your MongoDB Atlas credentials:

```env
# MongoDB Atlas Connection String
MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/employeeDB?retryWrites=true&w=majority

# Server Port
PORT=5000
```

---

## 🗂️ .gitignore

```
# Dependencies
node_modules/

# Environment Variables
.env

# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Operating System Files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
*.swo

# Build files
dist/
build/
```

---

## 📚 Step-by-Step Setup Instructions

### Step 1: Install Node Modules

Open your terminal in the project directory and run:

```bash
npm install
```

This will install all required dependencies:
- **express** - Web framework for Node.js
- **mongoose** - MongoDB ODM for Node.js
- **cors** - Enable Cross-Origin Resource Sharing
- **dotenv** - Load environment variables from .env file

### Step 2: Set Up MongoDB Atlas

1. **Create MongoDB Atlas Account**
   - Go to [https://www.mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
   - Sign up for a free account

2. **Create a New Cluster**
   - Choose the free tier (M0)
   - Select your preferred cloud provider and region
   - Click "Create Cluster"

3. **Create Database User**
   - Go to "Database Access" in the left sidebar
   - Click "Add New Database User"
   - Set username and password (remember these!)
   - Set privileges to "Read and write to any database"
   - Click "Add User"

4. **Whitelist IP Address**
   - Go to "Network Access" in the left sidebar
   - Click "Add IP Address"
   - For development: Click "Allow Access from Anywhere" (0.0.0.0/0)
   - For production: Add specific IP addresses
   - Click "Confirm"

5. **Get Connection String**
   - Go to "Database" and click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - It looks like: `mongodb+srv://username:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority`

### Step 3: Configure Environment Variables

1. Create a `.env` file in your project root
2. Add your MongoDB connection string:

```env
MONGODB_URI=mongodb+srv://yourusername:yourpassword@cluster0.xxxxx.mongodb.net/employeeDB?retryWrites=true&w=majority
PORT=5000
```

**Important:** 
- Replace `yourusername` with your database username
- Replace `yourpassword` with your database password
- Replace `cluster0.xxxxx` with your actual cluster address
- Add database name `employeeDB` (or your preferred name) after `.net/`

### Step 4: Project Structure

Ensure your project structure looks like this:

```
project-root/
├── app.js              # Main backend file (copy the code above)
├── package.json        # Dependencies
├── .env                # Environment variables (create this)
├── .env.example        # Example env file
├── .gitignore         # Git ignore rules
├── node_modules/       # Installed packages (created by npm install)
└── dist/              # Frontend build files (provided by instructor)
```

### Step 5: Run the Application

**Development mode (with auto-reload):**
```bash
npm run dev
```

**Production mode:**
```bash
npm start
```

You should see:
```
Server is running on port 5000
Successfully connected to MongoDB Atlas
```

---

## 🔍 API Testing Guide

### Using Postman

1. **Get All Employees**
   - Method: GET
   - URL: `http://localhost:5000/api/employees`

2. **Get Single Employee**
   - Method: GET
   - URL: `http://localhost:5000/api/employees/{employee_id}`

3. **Create Employee**
   - Method: POST
   - URL: `http://localhost:5000/api/employees`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
   ```json
   {
     "name": "John Doe",
     "designation": "Software Engineer",
     "location": "New York",
     "salary": 75000
   }
   ```

4. **Update Employee**
   - Method: PUT
   - URL: `http://localhost:5000/api/employees/{employee_id}`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
   ```json
   {
     "name": "John Doe",
     "designation": "Senior Software Engineer",
     "location": "New York",
     "salary": 85000
   }
   ```

5. **Delete Employee**
   - Method: DELETE
   - URL: `http://localhost:5000/api/employees/{employee_id}`

### Using cURL

```bash
# Get all employees
curl http://localhost:5000/api/employees

# Create employee
curl -X POST http://localhost:5000/api/employees \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Smith","designation":"Designer","location":"London","salary":65000}'

# Update employee
curl -X PUT http://localhost:5000/api/employees/EMPLOYEE_ID \
  -H "Content-Type: application/json" \
  -d '{"salary":70000}'

# Delete employee
curl -X DELETE http://localhost:5000/api/employees/EMPLOYEE_ID
```

---

## 🎯 Key Features Implemented

### 1. **Complete CRUD Operations**
- ✅ Create (POST) - Add new employees
- ✅ Read (GET) - Retrieve all or single employee
- ✅ Update (PUT) - Modify employee data
- ✅ Delete (DELETE) - Remove employees

### 2. **MongoDB Integration**
- ✅ Mongoose ODM for data modeling
- ✅ MongoDB Atlas cloud database
- ✅ Automatic timestamps (createdAt, updatedAt)
- ✅ Schema validation

### 3. **Error Handling**
- ✅ Validation errors (400)
- ✅ Not found errors (404)
- ✅ Server errors (500)
- ✅ Detailed error messages

### 4. **Middleware**
- ✅ CORS enabled for cross-origin requests
- ✅ JSON body parser
- ✅ URL-encoded body parser
- ✅ Static file serving for frontend

### 5. **Best Practices**
- ✅ Environment variables for sensitive data
- ✅ Async/await for database operations
- ✅ Proper HTTP status codes
- ✅ Consistent API response format
- ✅ Error logging
- ✅ Input validation

---

## 🐛 Troubleshooting

### Connection Issues

**Problem:** Cannot connect to MongoDB Atlas

**Solutions:**
1. Check your connection string in `.env` file
2. Verify username and password are correct
3. Ensure IP address is whitelisted (0.0.0.0/0 for development)
4. Check if MongoDB Atlas cluster is active
5. Verify network/firewall settings

### Module Not Found

**Problem:** `Cannot find module 'express'`

**Solution:**
```bash
npm install
```

### Port Already in Use

**Problem:** `Port 5000 already in use`

**Solution:**
- Change PORT in `.env` file to another port (e.g., 3000, 8000)
- Or kill the process using port 5000

### Frontend Not Loading

**Problem:** Static files not serving

**Solution:**
- Ensure `dist` folder exists in project root
- Check `app.use(express.static(path.join(__dirname, 'dist')));`
- Verify path matches your frontend build folder name

---

## 📤 Submitting to GitHub

### Initialize Git Repository

```bash
# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Employee App Backend with MongoDB Atlas"

# Add remote repository
git remote add origin https://github.com/yourusername/employee-app-backend.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Important: Before Pushing

1. ✅ Ensure `.env` is in `.gitignore` (NEVER commit sensitive data)
2. ✅ Include `.env.example` with placeholder values
3. ✅ Add comprehensive README.md
4. ✅ Test all API endpoints
5. ✅ Verify MongoDB connection works

---

## 🎓 What You've Learned

- ✅ Setting up Express.js server
- ✅ Connecting to MongoDB Atlas
- ✅ Creating Mongoose schemas and models
- ✅ Building RESTful API endpoints
- ✅ Implementing CRUD operations
- ✅ Error handling and validation
- ✅ Environment variable management
- ✅ Serving static frontend files
- ✅ API testing and debugging

---

## 📖 Additional Resources

- [Express.js Documentation](https://expressjs.com/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- [REST API Best Practices](https://restfulapi.net/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

---

## ✅ Final Checklist

Before submitting:

- [ ] All dependencies installed (`npm install`)
- [ ] MongoDB Atlas cluster created and configured
- [ ] `.env` file created with correct connection string
- [ ] All CRUD operations tested and working
- [ ] Frontend files in `dist` folder
- [ ] Code tested locally
- [ ] `.gitignore` includes `.env` and `node_modules/`
- [ ] Repository pushed to GitHub
- [ ] README.md included with setup instructions

---

**Good luck with your submission! 🚀**
