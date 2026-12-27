# EXPERIMENT 01

## Study on Implementing and Installing Node.js, Express.js, Angular, React.js and MongoDB

### AIM
To study and understand the implementation and installation of Node.js, Express.js, Angular, React.js and MongoDB, which are widely used technologies in full stack web development.

### SOFTWARE REQUIREMENTS
- Operating System: Windows 10/11
- Web Browser: Google Chrome
- Code Editor: Visual Studio Code
- Internet Connection

### INTRODUCTION

Full stack development involves developing both the frontend and backend of a web application along with database management.

The following technologies are used:

1. **Node.js:** A JavaScript runtime environment used to execute JavaScript outside the browser.
2. **Express.js:** A lightweight Node.js framework used to develop backend applications and APIs.
3. **Angular:** A TypeScript-based frontend framework developed by Google.
4. **React.js:** A JavaScript library used to build interactive user interfaces.
5. **MongoDB:** A NoSQL database used to store data in flexible, document-oriented structures.

### PROCEDURE

**Step 1: Installing Node.js**

1. Visit the official Node.js website.
2. Download the LTS version for Windows.
3. Run the installer and follow the installation instructions.
4. Open Command Prompt and execute:

```bash
node -v
npm -v
```

5. Verify that the installed versions are displayed.

**Step 2: Installing Express.js**

1. Create a project folder named `ExpressProject`.
2. Open the folder in Command Prompt.
3. Initialize the Node.js project:

```bash
npm init -y
```

4. Install Express.js:

```bash
npm install express
```

5. Create a file named `server.js` and write the following code:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Welcome to Express.js');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

6. Execute the application:

```bash
node server.js
```

7. Open `http://localhost:3000` in the browser.

**Step 3: Installing Angular**

1. Open Command Prompt.
2. Install Angular CLI globally:

```bash
npm install -g @angular/cli
```

3. Verify the installation:

```bash
ng version
```

4. Create a new Angular project:

```bash
ng new my-angular-app
```

5. Navigate into the project:

```bash
cd my-angular-app
```

6. Start the development server:

```bash
ng serve --open
```

7. The Angular application will open in the browser.

**Step 4: Installing React.js**

1. Open Command Prompt.
2. Create a React project using Vite:

```bash
npm create vite@latest my-react-app -- --template react
```

3. Navigate into the project:

```bash
cd my-react-app
```

4. Install the required dependencies:

```bash
npm install
```

5. Start the development server:

```bash
npm run dev
```

6. Open the displayed local URL in the browser to view the React application.

**Step 5: Installing MongoDB**

1. Visit the official MongoDB website.
2. Download MongoDB Community Server for Windows.
3. Run the installer and follow the installation instructions.
4. Choose the Complete installation option.
5. Complete the installation.
6. Open Command Prompt and verify the installation:

```bash
mongod --version
```

7. If MongoDB Shell is installed separately, verify it using:

```bash
mongosh --version
```

### RESULT

Thus, the installation and basic implementation of Node.js, Express.js, Angular, React.js and MongoDB were studied successfully. Their roles in full stack web development were understood.
