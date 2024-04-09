# **Deployment Documentation**

_**Requirements for Deploying the code:**_

**Tools/services used:**

* Back-end: NodeJS
* Front-end: ReactJS
* Database: MongoDB

To deploy the application, we need a server which supports hosting both the back-end and front-end (React.js) parts. 

We should make sure that Node.js and npm are installed on the server to run these components effectively. 

Set up a MongoDB database to store the application's data reliably. 

It's crucial to establish environment variables for sensitive data, such as database connection strings and API keys, to maintain the application's security.

_**Steps to deploy the code to the production:**_

**1. Preparing codebase for production:** After organizing the code properly and making sure that all necessary dependencies are listed in the package.json files for both backend and frontend components.

**2. Set up the server environment:** 

To set up the server environment, we would need Node.js and npm on the server. If they are not installed on the server,Node.js and npm should be installed on the server.

We need to setup the MongoDB database and configure it to work with the backend as required.

**3. Clone the Repository:** Clone the repository containing the [Project](https://github.com/sandhya698/GDP-Project-Team06) onto the server. 

**4. Install dependencies:** In the server folder, run **npm install** command to install backend dependencies. In the client folder, run **npm install --force** command to install frontend dependencies.

**5. Build Client:**  In the Client folder, execute **npm run build** to generate a production build of the frontend code.

**6. Start the Backend:** In the server folder, execute **npm start** or **npm run dev** to launch the Node.js server. We have to make sure it is listening on the appropriate port.

**7. Serve the Frontend:** Configure the server to serve the static files from the client build directory. This typically involves setting up a web server like Nginx or Apache to handle incoming requests and serve the static files.

**8. Monitor and Test:** Monitor the deployed application for any issues and conduct comprehensive testing to verify that everything works smoothly in the production environment. This includes checking functionality, performance, and security aspects of the application to meet the requirements.
