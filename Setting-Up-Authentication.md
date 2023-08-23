**Setting Up Authentication**


**Software used:**
* bcrypt
* dotenv
* express
* jsonwebtoken
* pg


**Applicable Files/Folders**
* server.js
* .env


* authorization        
* db
* db.js
* seed.sql


* middleware
* authorization.js
* validInfo.js


* routes
* jwtAuth.js


* utils
* jwtGenerator.js


**Database**
* there should be a db folder
* there should be a dp.js and seed.sql file
* in our db.js folder, make our new pool with the required info and export it
* the table in the database that we interact with is the auth table. 
* The columns are user_id, user_name, user_email, and user_password

      DROP TABLE IF EXISTS users;

      CREATE TABLE users (
         user_id uuid PRIMARY KEY DEFAULT gen_random_uuid (),
         user_name VARCHAR(20) NOT NULL,
         user_email VARCHAR(20) NOT NULL,
         user_password VARCHAR(20) NOT NULL
      );

**Server**
* In our server file, we import express and router which we make in the next section
* after setting up the port and listener, we set up a route to redirect any request to ‘/api/auth’ to our routes file

      import express from "express";
      import router from "./routes/jwtAuth.js";

      const app = express();
      app.use(express.json());

      const PORT = 3001;

      app.use("/api/auth", router);
  
      app.listen(PORT, () => {
         console.log("Listening on port:", PORT);
      });

**Routes**
* there should be a routes folder
* there should be a jwtAuth.js file
* import our pool file, express, and bcrypt
* we will also be importing authorization, jwtGenerator, and validInfo all of which will be created later

      import authorization from "../middleware/authorization.js";
      import jwtGenerator from "../utils/jwtGenerator.js";
      import validInfo from "../middleware/validInfo.js";
      import pool from "../db/db.js";
      import express from "express";
      import bcrypt from "bcrypt";
      const router = express.Router();

**/register**
* we’ll be using router.post for this route
* the route will be ‘/register’, validInfo will be our middleware, and then the route handler
* jwtGenerator.js is used to generate our token, we’ll make that later.

      router.post("/register", validInfo, async (req, res) => {
         try {
            const {name, email, password } = req.body;
            const user = await pool.query("SELECT * FROM users WHERE user_email = $1", [
               email,
            ]);

            if (user.rows.length !== 0) {
               res.status(402).send("User already exists");
            }

            const saltRounds = 10;
            const salt = await bcrypt.genSalt(saltRounds);
            const bcryptPassword = await bcrypt.hash(password, salt);

            const newUser = await pool.query(
               "INSERT INTO users(user_name, user_email, user_password) VALUE($1, $2, $3) 
                RETURNING *", [name, email, bcryptPassword]
            );

            const token = jwtGenerator(newUser.rows[0].user_id);
            
            res.json({ token });
         }
         catch (err) {
            console.error(err);
            res.status(500).send("Server error...");
         }
      });

**/login**
* login is similar to register using the same middleware and creating a token with the imported jwtGenerator

      router.post("/login", validInfo, async (req, res) => {
         try {
            const { email, password } = req.body;
            const user = await pool.query(`SELECT * FROM users WHERE user_email = ${email}`);
            
            if (user.rows.length < 1) {
               return res.status(404).send("User not found...");
            }

            const validPassword = await bcrypt.compare(
               password,
               user.rows[0].user_password
            );

            if (!validPassword) {
               return res.status(401).send("Incorrect name or email...");
            }

            const token = jwtGenerator(newUser.rows[0].user_id);

            res.json({ token });
         }
         catch (err) {
            console.error(err.message);
            res.status(500).send("Server Error");
         }
      });

**/verify**
* the final route we make is the authorization route
* this uses router.get instead of post and uses the authorization file we make later as the middleware

      router.get("/verify", authorization, async (req, res) => {
         try {
            res.json(true);
         }
         catch (error) {
            console.error(error.message);
            res.status(500).send("Server Error");
         }
      });

      export default router;

**Middleware**
* we will be making two custom middleware for the routes folder built before


**authorization.js**
* this file checks the requests we make and makes sure it has the right token made, when someone logs in or registers, attached to it when sent
* import jwt from jsonwebtoken as well as dotenv
* make sure there is a ‘secret’ variable in the .env file

      import jwt from "jsonwebtoken";
      import * as dotenv from "dotenv";

      dotenv.config();

      export default async (req, res, next) => {
         try {
            const jwtToken = req.header("token");
            
            if (!token) {
               return res.status(403).send("not authorized");
            }

            const payload = jwt.verify(jwtToken, process.env.secret);

            req.user = payload.user;
            next();
         }
         catch (err) {
            console.error(err.message);
            return res.status(403).send("not authorized");
         }
      };

**validInfo.js**
* this file will ensure that we get an email, name, and password for registration as well as an email and password for login
* it also ensures the email input is actually formatted as an email

      export default (req, res, next) => {
         const { email, name, password } = req.body;
         const validEmail = (userEmail) => {
            return /^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/.test(userEmail);
         };

         switch (req.path) {
            case "/register":
               if(![email, name, password].every(Boolean)) {
                  return res.json("Missing Credentials");
               } else if (!validEmail(email)) {
                  return res.json("Invalid Email");
               }
               break;
            case "/login":
               if(![email, password].every(Boolean)) {
                  return res.json("Missing Credentials");
               } else if (!validEmail(email)) {
                  return res.json("Invalid Email");
               }
               break;
         }
         next();
      };   

**Utilities**
* there should be a utils folder
* there should be a jwtGenerator.js file
* this file is what generates the token used for authorization when registering or logging in
* import jwt and dotenv
* again, make sure there is a ‘secret’ variable with a value in the .env file

      import jwt from "jsonwebtoken";
      import dotenv from "dotenv";
      
      dotenv.config();

      const secret = process.env.secret;

      const jwtGenerator = (user_id) => {
         const payload = {
            user: user_id,
         };

         return jwt.sign(payload, secret, { expiresIn: "1hr" });
      };

      export default jwtGenerator;************

**Connecting the BackEnd to a FrontEnd Application**

**App.jsx**
* this file utilizes local state and useEffect to rerender what the project page 
* react-router-dom it utilized to render “different pages for our application

      import { useState, useEffect } from 'react'
      import './App.css'
      import {
      BrowserRouter as Router,
      Switch,
      Route,
      Redirect
      } from "react-router-dom"
      import Dashboard from './components/Dashboard'
      import Register from './components/Register'
      import Login from './components/Login'

      function App() {

         const checkAuthenticated = async () => {
         try {
            const res = await fetch("http://localhost:8004/authentication/verify", {
               method: "POST",
               headers: { jwt_token: localStorage.token }
            });

            const parseRes = await res.json();
            parseRes === true ? setIsAuthenticated(true) : setIsAuthenticated(false);
         } 
         catch (err) {
            console.error(err.message);
         }
         };

         useEffect(() => {
            checkAuthenticated();
         }, []);
         const [isAuthenticated, setIsAuthenticated] = useState(false);

         const setAuth = boolean => {
            setIsAuthenticated(boolean);
         };

         return (
            <Router>
               <div className="container">
               <Switch>
                  <Route
                     exact
                     path="/login"
                     render={props =>
                     !isAuthenticated ? (
                     <Login {...props} setAuth={setAuth} />
                     ) : (
                     <Redirect to="/dashboard" />
                     )
                     }
                  />
                  <Route
                     exact
                     path="/register"
                     render={props =>
                     isAuthenticated ? (
                     <Register {...props} setAuth={setAuth} />
                     ) : (
                     <Redirect to="/dashboard" />
                     )
                     }
                  />
                  <Route
                     exact
                     path="/dashboard"
                     render={props =>
                     isAuthenticated ? (
                     <Dashboard {...props} setAuth={setAuth} />
                     ) : (
                     <Redirect to="/login" />
                     )
                     }
                  />
               </Switch>
               </div>
            </Router>
         )
      }
   
      export default App


**main.jsx**
* creates a root element to have React work correctly

      import React from 'react'
      import ReactDOM from 'react-dom/client'
      import App from './App.jsx'
      import './index.css'

      ReactDOM.createRoot(document.getElementById('root')).render(
         <React.StrictMode>
            <App />
         </React.StrictMode>,
      )

**Dashboard.jsx**
* assign a home page once someone is authenticated

      import React, {useEffect, useState} from 'react';

      const Dashboard = ({setAuth}) => {
      
         const [name, setName] = useState("");

         const getProfile = async () => {
            try {
               const res = await fetch("http://localhost:8004/dashboard/", {
                  method: "POST",
                  headers: { jwt_token: localStorage.token }
               });
               const parseData = await res.json();
               setName(parseData.user_name);
            } 
            catch (err) {
               console.error(err.message);
            }
         };
    
         const logout = async e => {
            e.preventDefault();
            try {
               localStorage.removeItem("token");
               setAuth(false);
               toast.success("Logout successfully");
            } 
            catch (err) {
               console.error(err.message);
            }
         };
      
         useEffect(() => {
            getProfile();
         }, []);
    
         return (
            <div>
               <h1 className="mt-5">Dashboard</h1>
               <h2>Welcome {name}</h2>
               <button onClick={e => logout(e)} className="btn btn-primary">
                  Logout
               </button>
            </div>
         );
      }

      export default Dashboard;


**Register.jsx**
* allows for someone to register 
* a developer could want to change the submit button to link to the home page for a smoother transition

      import React, {useState} from 'react';
      import {Link, Redirect} from "react-router-dom"

      const Register = ({setAuth}) => {
         const [inputs, setInputs] = useState({
            email: "",
            password: "",
            name: ""
         });
  
         const { email, password, name } = inputs;
  
         const onChange = e =>
            setInputs({ ...inputs, [e.target.name]: e.target.value });
  
         const onSubmitForm = async e => {
            e.preventDefault();
            try {
               const body = { email, password, name };
               const response = await fetch(
               "http://localhost:8004/authentication/register",
               {
                  method: "POST",
                  headers: {
                     "Content-type": "application/json"
                  },
                  body: JSON.stringify(body)
               }
              );
              const parseRes = await response.json();
  
              if (parseRes.jwtToken) {
                 localStorage.setItem("token", parseRes.jwtToken);
                 setAuth(true);
                 toast.success("Register Successfully");
              } 
              else {
                 setAuth(false);
                 toast.error(parseRes);
              }
           } 
           catch (err) {
              console.error(err.message);
           }
        };
  
        return (
           <>
              <h1 className="mt-5 text-center">Register</h1>
              <form onSubmit={onSubmitForm}>
                 <input
                    type="text"
                    name="email"
                    value={email}
                    placeholder="email"
                    onChange={e => onChange(e)}
                    className="form-control my-3"
                 />
                 <input
                    type="password"
                    name="password"
                    value={password}
                    placeholder="password"
                    onChange={e => onChange(e)}
                    className="form-control my-3"
                 />
                 <input
                    type="text"
                    name="name"
                    value={name}
                    placeholder="name"
                    onChange={e => onChange(e)}
                    className="form-control my-3"
                 />
                 <button className="btn btn-success btn-block">Submit</button>
                 </form>
              <Link to="/login">login</Link>
           </>
         );
      }

      export default Register;


**Login.jsx**
* allows the user to go to the home page and be logged in

      import React, {useState} from 'react';
      import {Link, Redirect} from "react-router-dom"

      const Login = ({setAuth}) => {
         const [inputs, setInputs] = useState({
            email: "",
            password: ""
         });
  
         const { email, password } = inputs;
  
         const onChange = e =>
            setInputs({ ...inputs, [e.target.name]: e.target.value });
  
         const onSubmitForm = async e => {
            e.preventDefault();
            try {
               const body = { email, password };
               const response = await fetch(
                  "http://localhost:8004/authentication/login",
               {
                  method: "POST",
                  headers: {
                     "Content-type": "application/json"
                  },
                  body: JSON.stringify(body)
               }
               );
  
               const parseRes = await response.json();
  
               if (parseRes.jwtToken) {
                  localStorage.setItem("token", parseRes.jwtToken);
                  setAuth(true);
                  toast.success("Logged in Successfully");
               } 
               else {
                  setAuth(false);
                  toast.error(parseRes);
               }
            }
            catch (err) {
               console.error(err.message);
            }
         };
  
         return (
            <>
               <h1 className="mt-5 text-center">Login</h1>
               <form onSubmit={onSubmitForm}>
                  <input
                     type="text"
                     name="email"
                     value={email}
                     onChange={e => onChange(e)}
                     className="form-control my-3"
                  />
                  <input
                     type="password"
                     name="password"
                     value={password}
                     onChange={e => onChange(e)}
                     className="form-control my-3"
                  />
                  <button class="btn btn-success btn-block">Submit</button>
                  </form>
               <Link to="/register">register</Link>
            </>
         );
      }

      export default Login;
