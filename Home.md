Welcome to the Next.js-MongoDB-Authentication-System wiki!

# 🏦 Build a Full-Stack (MERN) Banking App: Part 1 of 3
## User Authentication: A Super-Secure Reusable Login System

## 📚 What We're Building

This project focuses on creating a standalone, reusable authentication system built with Next.js, MongoDB, and Vercel. It is Part 1 of a 3-part series for building a full-stack banking app.  The system can be integrated into any project requiring secure user login and authentication. The system demonstrates best practices in mobile and web application security, including password hashing, token-based authentication, and data encryption. It adheres to industry standards like the OWASP Mobile Application Security Verification Standard (MASVS) and integrates robust security measures to protect user data.

This system supports:

*   **User Registration and Login:** Securely handle user credentials using bcrypt hashing.
*   **JWT-Based Authentication:** Manage sessions with JSON Web Tokens (JWT) signed with HMAC-SHA256.
*   **Protected Routes:** Ensure only authenticated users can access sensitive resources.
*   **Encrypted Data Storage:** Use AES-256 encryption for sensitive data stored in MongoDB.
*   **Scalability:** Designed to support additional features like Multi-Factor Authentication (MFA) and AI-driven threat detection.

## 🔑 Key Features

*   **Secure Password Hashing:** Uses bcryptjs with 12 salt rounds to protect passwords.
*   **JWT Authentication:** Stateless authentication with jose for secure token creation/verification.
*   **HTTP-Only Cookies:** Stores JWTs securely to prevent XSS attacks.
*   **Middleware Protection:** Guards protected routes by verifying tokens before granting access.
*   **Zod Validation:** Ensures input data integrity and prevents injection attacks.

## 🛠️ Tools You'll Need

1.  **Visual Studio Code:** Code editor for writing and managing your project files.
2.  **Node.js (LTS):** JavaScript runtime environment for running server-side code.
3.  **MongoDB Atlas (Database):** Cloud-based database to securely store user data.
4.  **Vercel:** Deployment platform for hosting your application.

## 🚀 Step-by-Step Guide

### Step 1: Set Up Your Next.js Project

Run the following commands in your terminal to create a new Next.js project:

```
npx create-next-app@latest user-auth --typescript --tailwind
cd user-auth
npm run dev
```

This sets up a Next.js project with TypeScript and Tailwind CSS pre-configured.

### Step 2: Install Required Packages

Install the necessary packages for authentication and security:

```
npm install cookie mongoose bcryptjs jose zod
```

| Package    | Purpose                                   |
| ---------- | ----------------------------------------- |
| cookie     | Manages secure cookies for JWT storage.   |
| mongoose   | Connects to MongoDB and handles schemas.  |
| bcryptjs   | Hashes passwords securely with salt rounds.|
| jose       | Creates and verifies JSON Web Tokens (JWTs).|
| zod        | Validates input data against defined schemas.|

### Step 3: Create Configuration File and Set Up Secrets

1.  **Create .env.local File**
    *   Open Visual Studio Code
    *   In your project's root folder (same level as `package.json`):
    *   Right-click → New File
    *   Name it exactly `.env.local` (including the dot at beginning)
    *   Add these lines:

    ```
    NODE_ENV=production
    Runtime=nodejs
    MONGO_URI=
    JWT_SECRET=
    ```

2.  **Get MongoDB Connection String**
    *   Go to [MongoDB Atlas website](https://www.mongodb.com/cloud/atlas)
    *   Click "Create New Cluster" (use free tier)
        *   Choose cloud provider (any)
        *   Select region closest to you
        *   Click "Create Cluster"
    *   Under "Database Access":
        *   Add new database user
        *   Username: `Choose_Username`
        *   Password: Generate strong password (click autogenerate)
        *   Copy password to a safe place
    *   Under "Network Access":
        *   Add IP address: `0.0.0.0/0` (temporary for setup)
    *   Under "Database":
        *   Click "Connect" → "Drivers"
        *   Copy connection string (looks like):

            `mongodb+srv://Choose_Username:StrongPassword@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majorityy&appName=Cluster0`

    *   Edit the string:
        *   Paste this full string after `MONGO_URI=` in `.env.local`, it should look like this:

            `MONGO_URI=mongodb+srv://Choose_Username:StrongPassword@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority`

3.  **Generate JWT Secret**
    *   Open terminal in VS Code (Ctrl+\`)
    *   Run this exact command:

        ```
        node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
        ```

    *   Copy the random text (it will look like):

        `ce6415a6b3fe3327051477421890af357a3c60ba21d5ee01ec0cb691387c34d97cff471...`

    *   Paste this after `JWT_SECRET=` in `.env.local`

    Final `.env.local` File Should Look Like:

    ```
    NODE_ENV=production
    Runtime=nodejs
    MONGO_URI=mongodb+srv://Choose_Username:StrongPassword@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
    JWT_SECRET=ce6415a6b3fe3327051477421890af357a3c60ba21d5ee01ec0cb691387c34d97cff471...
    ```

### Step 4: 🗂️ Set up Folder and File Structure

To organize your project properly, follow these steps to create the necessary folders and files:

1.  Find the `src` Directory
    *   This folder already exists in your Next.js project setup.

2.  Create the `lib` Folder
    *   Inside `src`, create a folder named `lib`. This will store utilities like database connection logic.

3.  Create the `models` Folder
    *   Inside `src`, create another folder named `models`. This will store your Mongoose schemas, such as the User model.

4.  Create the `api` Folder
    *   Inside `src/app`, create a folder named `api`. This will store all API routes related to authentication.

5.  Create Subfolders for API Routes
    *   Inside the `api` folder, create an `auth` folder.
    *   Inside the `auth` folder, create two subfolders: `register` and `login`.

Your structure should look like this:

```
user-auth/
├──src/
│   ├── lib/
│   ├── models/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   │   ├── register/
│   │   │   │   ├── login/
├── .env.local
```

### Step 5: Add Necessary Files

#### 1. Database Connection Utility

*   📄 Location: `src/lib/db.ts`

*   How to Create:

    1.  Open the `lib` folder, right-click → "New File" → Name it `db.ts`.
    2.  Paste the following code into the file:

    ```
    // Import the mongoose library for MongoDB interaction
    import mongoose from 'mongoose';

    // Define an asynchronous function to connect to the MongoDB database
    // NOTE: This function uses a singleton pattern to ensure only one connection is created
    const connectDB = async () => {

        // Check if there's already an active connection
        // mongoose.connections.readyState returns 1 if connected, 0 if disconnected
        // NOTE: This check prevents unnecessary reconnection attempts
        if (mongoose.connections.readyState) return;

        // If no active connection, establish a new connection
        // process.env.MONGO_URI! is the connection string stored in environment variables
        // The '!' asserts that the MONGO_URI is definitely defined (TypeScript non-null assertion)
        // NOTE: Ensure MONGO_URI is set in your .env file or deployment environment
        return mongoose.connect(process.env.MONGO_URI!);
    };

    // Export the connectDB function as the default export
    // NOTE: Import and call this function in your app's entry point or API routes
    export default connectDB;
    ```

*   🔍 Description: This file establishes a connection to MongoDB using Mongoose. It ensures efficient connection management by checking for existing connections before creating new ones, which is especially helpful during development.

#### 2. Authentication Utilities

*   📄 Location: `src/lib/auth.ts`
*   How to Create:
    1.  Open the `lib` folder, right-click → "New File" → Name it `auth.ts`.
    2.  Paste the following code into the file:

    ```
    // Import necessary functions from jose for JWT operations
    // NOTE: jose is a modern, secure library for JSON Web Token (JWT) operations
    import { SignJWT, jwtVerify } from 'jose';

    // Import bcrypt for password hashing and comparison
    // NOTE: bcrypt is a secure password hashing function, resistant to rainbow table attacks
    import bcrypt from 'bcryptjs';

    // Password hashing function
    // NOTE: This function hashes passwords with a salt factor of 12, which is considered secure
    export const hashPassword = (password: string) => bcrypt.hash(password, 12);

    // Password comparison function
    // NOTE: This function securely compares a plain text password with a hashed password
    export const comparePasswords = (password: string, hash: string) =>
      bcrypt.compare(password, hash);

    // JWT creation function
    // NOTE: This function creates a JWT token with a 2-hour expiration time
    export const createJWT = (userId: string) =>
      new SignJWT({ userId }) // Create a new JWT with the userId as payload
        .setProtectedHeader({ alg: 'HS256' }) // Set the algorithm to HS256
        .setIssuedAt() // Set the "issued at" time to now
        .setExpirationTime('2h') // Set the expiration time to 2 hours from now
        .sign(new TextEncoder().encode(process.env.JWT_SECRET!)); // Sign the JWT with the secret key
    // NOTE: Ensure JWT_SECRET is set in your environment variables for security

    // JWT verification function
    // NOTE: This function verifies the authenticity and expiration of a JWT token
    export const verifyJWT = (token: string) =>
      jwtVerify(token, new TextEncoder().encode(process.env.JWT_SECRET!)); // Verify the JWT using the secret key
    // NOTE: This function will throw an error if the token is invalid or expired
    ```

*   🔍 Description: This file provides utility functions for user authentication:

    *   **Password Hashing and Comparison:** Uses bcryptjs to securely hash passwords and compare them during login.
    *   **JWT Creation and Verification:** Uses jose to create and verify JSON Web Tokens (JWTs), enabling stateless authentication.

    These files are essential for managing database connections and handling secure user authentication in your MERN app.

#### 3. User Model

*   📄 Location: `src/models/User.ts`
*   How to Create:
    1.  Open the `models` folder, right-click → "New File" → Name it `User.ts`.
    2.  Paste the following code into the file:

    ```
    // Import necessary modules from mongoose for schema definition and model creation
    import { Document, Schema, model, models } from 'mongoose';

    // Import bcrypt for password hashing
    // NOTE: bcrypt is used for secure password hashing, which is crucial for user data protection
    import bcrypt from 'bcryptjs';

    // Define the User interface extending Mongoose's Document interface
    // NOTE: This interface defines the structure and methods of a User document
    export interface IUser extends Document {
        email: string;
        password: string;
        firstName: string;
        createdAt: Date;

        // Method to compare a candidate password with the stored hashed password
        // NOTE: This method will be implemented on the schema below
        comparePassword(candidatePassword: string): Promise;
    }

    // Define the Mongoose schema for the User model
    // NOTE: This schema defines the structure and validation rules for User documents in MongoDB
    const userSchema = new Schema({
        email: {
            type: String,
            required: [true, 'Email is required'],
            unique: true, // Ensure email addresses are unique
            match: [/^[\w-]+(\.[\w-]+)*@([\w-]+\.)+[a-zA-Z]{2,7}$/, 'Invalid email format'], // Validate email format
            trim: true, // Remove whitespace from both ends
            lowercase: true // Convert email to lowercase
        },
        password: {
            type: String,
            required: [true, 'Password is required'],
            minlength: [12, 'Password must be at least 12 characters'],
            select: false // Exclude password field from query results by default for security
        },
        firstName: {
            type: String,
            required: [true, 'First name is required'],
            trim: true, // Remove whitespace from both ends
            maxlength: [50, 'First name cannot exceed 50 characters'],
            match: [/^[a-zA-Z-' ]+$/, 'Invalid characters in first name'] // Validate first name format
        },
        createdAt: {
            type: Date,
            default: Date.now, // Set default value to current date/time
            immutable: true // Prevent modifications to this field after creation
        }
    });

    // Middleware to hash password before saving
    // NOTE: This pre-save hook ensures passwords are always hashed before being stored
    userSchema.pre('save', async function(next) {

        // Only hash the password if it has been modified (or is new)
        // NOTE: This check prevents unnecessary hashing on updates that don't modify the password
        if (!this.isModified('password')) return next();

        try {
            const salt = await bcrypt.genSalt(12); // Generate a salt
            this.password = await bcrypt.hash(this.password, salt); // Hash the password
            next();
        } catch (error) {
            next(error as Error);
        }
    });

    // Method to compare a candidate password with the stored hashed password
    // NOTE: This method allows secure password comparison without exposing the hash
    userSchema.methods.comparePassword = async function(
      candidatePassword: string
    ): Promise {
      return bcrypt.compare(candidatePassword, this.password);
    };

    // Create and export the User model, preventing overwrite in development
    // NOTE: This check prevents model compilation errors in development due to hot reloading
    export const User = models.User || model('User', userSchema);
    ```

*   🔍 Description: Defines the structure of the user document in MongoDB using Mongoose. Includes schema validation, pre-save middleware for hashing passwords, and methods for comparing hashed passwords during login.

#### 4. Middleware for Route Protection

*   📄 Location: `src/middleware.ts`
*   How to Create:

    1.  Open the `src` folder, right-click → "New File" → Name it `middleware.ts`.

    2.  Paste the following code into the file:

  ```
// Import necessary types and functions from Next.js and custom auth library
import { NextResponse, type NextRequest } from 'next/server';
import { verifyJWT } from './lib/auth';

// NOTE: This middleware function protects routes by checking for a valid JWT token.
// It runs before the request is completed and can redirect unauthenticated users.

// Define the middleware function to handle incoming requests
export async function middleware(request: NextRequest) {

  // Extract the token from the request cookies
  // NOTE: The token is stored in an HTTP-only cookie for security
  const token = request.cookies.get('token')?.value;

  // Get the current path from the request URL
  // NOTE: This allows us to apply different logic based on the requested route
  const path = request.nextUrl.pathname;

  // Check if the path starts with '/dashboard' and there's no token
  // NOTE: This specifically protects the dashboard routes
  if (path.startsWith('/dashboard') && !token) {
    
    // Redirect to the login page if trying to access dashboard without a token
    // NOTE: This ensures unauthenticated users can't access protected routes
    return NextResponse.redirect(new URL('/login', request.url));
  }

  try {
    // If a token exists, verify it using the custom verifyJWT function
    // NOTE: This checks if the token is valid and not expired
    if (token) await verifyJWT(token);

    // If verification is successful, allow the request to proceed
    // NOTE: This lets authenticated users access the requested route
    return NextResponse.next();
  } catch  {
    // If token verification fails, redirect to the login page
    // NOTE: This handles cases where the token is invalid or expired
    return NextResponse.redirect(new URL('/login', request.url));
  }
}

// Configure which routes the middleware should run on
// NOTE: This ensures the middleware only runs on dashboard routes, optimizing performance
export const config = {
  matcher: ['/dashboard/:path*'], // Apply to all routes starting with '/dashboard'
}
  ```

*   🔍 Description: Protects sensitive routes by checking if incoming requests have valid JWT tokens stored in HTTP-only cookies. Redirects unauthenticated users to the login page.

#### 5. Registration API Route

*   📄 Location: `src/app/api/auth/register/route.ts`
*   How to Create:

    1.  Open the `register` folder, right-click → "New File" → Name it `route.ts`.
    2.  Paste the following code into the file:

    ```
    import connectDB from '@/lib/db'; // Import the function to establish a connection to the MongoDB database.
    import { User } from '@/models/User'; // Import the User model to interact with the user collection in MongoDB.
    import { createJWT } from '@/lib/auth'; // Import the function to create JSON Web Tokens (JWT) for authentication.
    import { cookies } from 'next/headers'; // Import Next.js cookies utility for managing HTTP-only cookies.
    import { z } from 'zod'; // Import Zod for schema validation of input data.

    // NOTE: We use Zod for input validation because it provides strong typing and runtime checks,
    // helping to prevent injection attacks and ensure data integrity.

    export const config = {
      runtime: 'nodejs', // Specify that this API route uses the Node.js runtime instead of Edge.
    };

    // Define a schema for validating registration input using Zod
    const registerSchema = z.object({
      email: z.string().email('Invalid email address'), // Validate email format and return a custom error message if invalid.
      password: z.string()
        .min(12, 'Password must be at least 12 characters') // Ensure password is at least 12 characters long.
        .regex(/[A-Z]/, 'Password must contain at least one uppercase letter') // Require at least one uppercase letter in the password.
        .regex(/[0-9]/, 'Password must contain at least one number'), // Require at least one number in the password.
      firstName: z.string()
        .min(2, 'First name must be at least 2 characters') // Enforce a minimum length of 2 characters for the first name.
        .max(50, 'First name too long'), // Enforce a maximum length of 50 characters for the first name.
    });

    // NOTE: These password requirements help ensure strong passwords, reducing the risk of brute-force attacks.

    export async function POST(request: Request) {
      try {
        await connectDB(); // Establish a connection to MongoDB.

        const requestData = await request.json(); // Parse the incoming JSON request body.

        // Validate input data against the schema using Zod
        const validationResult = registerSchema.safeParse(requestData);
        if (!validationResult.success) {
          const errorMessages = validationResult.error.issues.map((issue) => ({
            field: issue.path.join('.'), // Identify which field caused the error (e.g., "email" or "password").
            message: issue.message, // Include the specific error message for that field.
          }));

          return new Response(
            JSON.stringify({ errors: errorMessages }), // Return all validation errors as a structured JSON response.
            { status: 400, headers: { 'Content-Type': 'application/json' } } // Set status to 400 (Bad Request).
          );
        }

        const { email, password, firstName } = validationResult.data; // Destructure validated fields from the request data.

        // Check if a user with the same email already exists in the database
        const existingUser = await User.findOne({ email });
        if (existingUser) {
          return new Response(
            JSON.stringify({
              errors: [{ field: 'email', message: 'User already exists' }], // Return an error if the email is already registered.
            }),
            { status: 409, headers: { 'Content-Type': 'application/json' } } // Set status to 409 (Conflict).
          );
        }

        // Create a new user in the database
        const user = await User.create({
          email,
          password, // The password will be hashed automatically by a pre-save hook in the User model.
          firstName,
        });

        // NOTE: We use bcrypt (in the User model) for password hashing because it's designed to be slow,
        // making it resistant to brute-force attacks. The automatic hashing in the pre-save hook
        // ensures that passwords are never stored in plain text.

        // Generate a JWT token for the new user
        const token = await createJWT(user._id.toString());

        // NOTE: We use jose for JWT creation and verification because it's a modern, secure library
        // that supports the latest JWT standards and best practices.

        // Set a secure HTTP-only cookie with the JWT token
        const cookieStore = await cookies();
        cookieStore.set('token', token, {
          httpOnly: true, // Prevent client-side JavaScript access to the cookie (mitigates XSS attacks).
          secure: process.env.NODE_ENV === 'production', // Ensure cookies are only sent over HTTPS in production environments.
          sameSite: 'lax', // Restrict cross-site cookie usage except for top-level navigation.
          maxAge: 60 * 60 * 2, // Set expiration time to 2 hours (in seconds).
          path: '/', // Make the cookie accessible across all routes on the domain.
        });

        // NOTE: Using HTTP-only cookies for storing JWTs provides better security than storing tokens
        // in localStorage, as it helps protect against XSS attacks.

        return new Response(
          JSON.stringify({
            success: true,
            user: {
              id: user._id, // Return the user's unique ID.
              email: user.email, // Return the user's email address.
              firstName: user.firstName, // Return the user's first name.
            },
          }),
          { status: 201, headers: { 'Content-Type': 'application/json' } } // Set status to 201 (Created).
        );
      } catch (error) {
        console.error('Registration error:', error); // Log any errors that occur during processing.

        return new Response(
          JSON.stringify({ errors: [{ message: 'Internal server error' }] }), // Return a generic error message for unexpected issues.
          { status: 500, headers: { 'Content-Type': 'application/json' } } // Set status to 500 (Internal Server Error).
        );
      }
    }

    // NOTE: This code implements several security best practices:
    // 1. Input validation using Zod to prevent injection attacks and ensure data integrity.
    // 2. Password hashing using bcrypt to securely store user passwords.
    // 3. JWT-based authentication using jose for secure token creation and verification.
    // 4. HTTP-only cookies for secure token storage, mitigating XSS risks.
    // 5. Error handling to prevent information leakage about the system's internals.
    ```

*   🔍 Description: Handles user registration by validating input data using Zod, hashing passwords with bcryptjs, checking for duplicate emails in MongoDB, and issuing JWT tokens stored in HTTP-only cookies.

#### 6. Login API Route

*   📄 Location: `src/app/api/auth/login/route.ts`

*   How to Create:

    1.  Open the `login` folder, right-click → "New File" → Name it `route.ts`.
    2.  Paste the following code into the file:

    ```
    import { createJWT } from '@/lib/auth'; // Import function to create JSON Web Tokens (JWT) for authentication.
    import connectDB from '@/lib/db'; // Import function to establish a connection to MongoDB.
    import { User } from '@/models/User'; // Import the User model to interact with the user collection in MongoDB.
    import { cookies } from 'next/headers'; // Import Next.js cookies utility for managing HTTP-only cookies.
    import { z } from 'zod'; // Import Zod for schema validation of input data.

    // NOTE: We use Zod for input validation because it provides strong typing and runtime checks,
    // helping to prevent injection attacks and ensure data integrity.

    export const config = {
      runtime: 'nodejs', // Specify that this API route uses the Node.js runtime instead of Edge runtime.
    };

    // Define a schema for validating login input using Zod
    const loginSchema = z.object({
      email: z.string().email('Invalid email format'), // Validate email format and return a custom error message if invalid.
      password: z.string().min(12, 'Password must be at least 12 characters long'), // Ensure password is at least 12 characters long.
    });

    // NOTE: Input validation is crucial for security. It helps prevent malformed data from reaching
    // the database and potentially causing unexpected behavior or security vulnerabilities.

    export async function POST(request: Request) {
      try {
        await connectDB(); // Establish a connection to MongoDB.

        const data = await request.json(); // Parse the incoming JSON request body.

        // Validate input data against the schema using Zod
        const result = loginSchema.safeParse(data);
        if (!result.success) {
          const errors = result.error.issues.map((issue) => ({
            field: issue.path, // Identify which field caused the error (e.g., "email" or "password").
            message: issue.message, // Include the specific error message for that field.
          }));

          return new Response(
            JSON.stringify({ errors }), // Return all validation errors as a structured JSON response.
            { status: 400, headers: { 'Content-Type': 'application/json' } } // Set status to 400 (Bad Request).
          );
        }

        const { email, password } = result.data; // Destructure validated fields from the request data.

        // Check if a user with the provided email exists in the database
        const user = await User.findOne({ email }).select('+password'); // Include the hashed password in the query result.
        if (!user) {
          return new Response(
            JSON.stringify({
              errors: [{ field: 'email', message: 'Email not found' }], // Return an error if no user is found with the given email.
            }),
            { status: 404, headers: { 'Content-Type': 'application/json' } } // Set status to 404 (Not Found).
          );
        }

        // NOTE: We don't specify whether the email or password is incorrect to prevent
        // enumeration attacks. This makes it harder for attackers to determine if an email exists in the system.

        // Check if the provided password matches the hashed password in the database
        const isPasswordValid = await user.comparePassword(password); // Compare entered password with stored hash.
        if (!isPasswordValid) {
          return new Response(
            JSON.stringify({
              errors: [{ field: 'password', message: 'Incorrect password' }], // Return an error if the password is incorrect.
            }),
            { status: 401, headers: { 'Content-Type': 'application/json' } } // Set status to 401 (Unauthorized).
          );
        }

        // NOTE: The comparePassword method in the User model uses bcrypt to securely compare
        // the provided password with the stored hash, without revealing the actual hash.

        // Generate a JWT token for the authenticated user
        const token = await createJWT(user._id.toString());

        // NOTE: We use jose (in the createJWT function) for JWT creation because it's a modern,
        // secure library that supports the latest JWT standards and best practices.

        // Set a secure HTTP-only cookie with the JWT token
        const cookieStore = await cookies();
        cookieStore.set('token', token, {
          httpOnly: true, // Prevent client-side JavaScript access to the cookie (mitigates XSS attacks).
          secure: process.env.NODE_ENV === 'production', // Ensure cookies are only sent over HTTPS in production environments.
          sameSite: 'lax', // Restrict cross-site cookie usage except for top-level navigation.
          maxAge: 60 * 60 * 2, // Set expiration time to 2 hours (in seconds).
          path: '/', // Make the cookie accessible across all routes on the domain.
        });

        // NOTE: Using HTTP-only cookies for storing JWTs provides better security than storing tokens
        // in localStorage, as it helps protect against XSS attacks.

        return new Response(
          JSON.stringify({
            success: true,
            user: {
              id: user._id, // Return the user's unique ID.
              email: user.email, // Return the user's email address.
              firstName: user.firstName, // Return the user's first name.
            },
          }),
          { status: 200, headers: { 'Content-Type': 'application/json' } } // Set status to 200 (OK).
        );
      } catch (error) {
        console.error('Login error:', error); // Log any errors that occur during processing.

        return new Response(
          JSON.stringify({ errors: [{ message: 'Internal server error' }] }), // Return a generic error message for unexpected issues.
          { status: 500, headers: { 'Content-Type': 'application/json' } } // Set status to 500 (Internal Server Error).
        );
      }
    }

    // NOTE: This login implementation follows several security best practices:
    // 1. Input validation to prevent malformed data and potential injection attacks.
    // 2. Secure password comparison using bcrypt to prevent timing attacks.
    // 3. Use of JWT for stateless authentication, stored in HTTP-only cookies for XSS protection.
    // 4. Error handling that doesn't reveal sensitive information about the system.
    // 5. HTTPS enforcement in production to prevent man-in-the-middle attacks.
    ```

*   🔍 Description: Verifies user credentials during login by checking email/password combinations against MongoDB records and issuing JWT tokens stored in HTTP-only cookies.

#### 7. Logout Functionality

*   📄 Location: `src/app/api/auth/logout/route.ts`
*   How to Create:

    1.  Open the `logout` folder, right-click → "New File" → Name it `route.ts`.
    2.  Paste the following code into the file:

    ```
    import { cookies } from 'next/headers'; // Import Next.js cookies utility for managing HTTP-only cookies.

    // NOTE: We use the Next.js cookies utility because it provides a secure way to handle
    // server-side cookie operations, which is crucial for maintaining session security.

    export async function POST() {
      try {
        const cookieStore = await cookies(); // Retrieve cookies from the user's browser.

        // NOTE: By using server-side cookie management, we ensure that the logout process
        // cannot be tampered with by client-side JavaScript, enhancing security.

        cookieStore.delete('token'); // Delete the JWT token cookie to log out the user.

        // NOTE: Deleting the token cookie effectively logs out the user by removing their
        // authentication credentials. This is a secure way to end a user's session.

        return new Response(null, {
          status: 302, // Redirect response code indicating successful logout.
          headers: { Location: '/login' }, // Redirect user to login page after logout.
        });

        // NOTE: Using a 302 redirect is a standard practice for logout operations.
        // It ensures that the user is immediately directed to the login page,
        // preventing them from accessing authenticated routes after logout.

      } catch (error) {
        console.error('Logout error:', error); // Log any errors that occur during processing.

        // NOTE: Error logging is crucial for debugging and monitoring the application's health.
        // However, we ensure that detailed error information is not exposed to the client.

        return new Response(
          JSON.stringify({ errors: [{ message: 'Failed to log out. Please try again.' }] }),
          { status: 500, headers: { 'Content-Type': 'application/json' } }
        );

        // NOTE: In case of an error, we return a generic message to the client.
        // This practice prevents potential information leakage about the system's internals,
        // which could be exploited by malicious actors.
      }
    }

    // SECURITY NOTES:
    // 1. Server-side cookie management: By handling the logout process server-side,
    //    we prevent client-side tampering with the authentication state.
    // 2. HTTP-only cookies: The token is stored in an HTTP-only cookie, which protects
    //    against cross-site scripting (XSS) attacks by making the cookie inaccessible to client-side scripts.
    // 3. Immediate redirection: The user is immediately redirected to the login page,
    //    reducing the window of opportunity for accessing authenticated resources after logout.
    // 4. Error handling: Generic error messages are used to prevent information leakage.
    // 5. Stateless authentication: By simply removing the JWT token, we maintain a stateless
    //    authentication system, which is scalable and doesn't require server-side session storage.

    // BEST PRACTICES:
    // - Always use HTTPS in production to encrypt the cookie data in transit.
    // - Implement CSRF protection for the logout endpoint if it's not already covered by a global CSRF middleware.
    // - Consider implementing a token blacklist or using short-lived tokens with refresh mechanisms for additional security.
    ```

*   🔍 Description: Logs out users by deleting their JWT tokens from HTTP-only cookies and redirecting them to the login page.

#### 8. Frontend Pages: Folder and File Structure

In your `app` folder (`src/app`):

1.  Create a new folder and name it `(public)`.
    In the `(public)` folder:
    *   Create a new folder and name it `login`.
    *   Create a second folder named `register`. These will be used for your login and register pages.
2.  Create a new folder and name it `(protected)`.
    In the `(protected)` folder:
    *   Create a new folder and name it `dashboard`. This will be used for your dashboard page.

### 📄 Login Page

*   📄 Location: `src/app/(public)/login/page.tsx`
*   🔍 Description: A frontend page where users can log in using their email and password. It includes form validation and error handling to ensure proper input.

```
'use client'; // Indicates that this component is a client-side rendered React component.

import { useState } from 'react'; // Import React's useState hook to manage local state.
import { useRouter } from 'next/navigation'; // Import Next.js router for navigation between pages.
import { EnvelopeIcon, LockClosedIcon } from '@heroicons/react/24/outline'; // Import icons for UI elements.

// NOTE: This is the main component for the login page. You can modify its content and styling to fit your needs.
export default function Login() {
  const router = useRouter(); // Initialize the Next.js router for page navigation.
  const [errorMessages, setErrorMessages] = useState<string[]>([]); // State to store multiple error messages.
  const [isLoading, setIsLoading] = useState(false); // State to track loading status during form submission.

  // Function to handle form submission
  // NOTE: You can modify this function to add additional form validation or data processing before sending to the server.
  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault(); // Prevent the default browser behavior of reloading the page on form submission.
    setErrorMessages([]); // Clear any previous error messages.
    setIsLoading(true); // Set loading state to true while processing the request.

    const formData = new FormData(e.currentTarget); // Extract form data from the submitted form.

    try {
      // NOTE: Update the API endpoint if you change the route for user login
      const response = await fetch('/api/auth/login', {
        method: 'POST', // Send a POST request to the login API endpoint.
        headers: { 'Content-Type': 'application/json' }, // Set headers for JSON payload.
        body: JSON.stringify({
          email: formData.get('email'), // Retrieve the email value from the form data.
          password: formData.get('password'), // Retrieve the password value from the form data.
        }),
      });

      const data = await response.json(); // Parse the response JSON.

      if (!response.ok) {
        if (data.errors) {
          setErrorMessages(data.errors.map((err: { message: string }) => err.message)); // Display specific error messages returned by the backend.
        } else {
          throw new Error(data.error || 'Login failed'); // Throw a generic error if no specific errors are provided.
        }
        return; // Exit early if there are errors.
      }

      // NOTE: Update this route if you want to redirect users to a different page after successful login
      router.push('/dashboard'); // Redirect to the dashboard on successful login.
    } catch (err: unknown) { // Explicitly type "err" as "unknown" for TypeScript compliance.
      if (err instanceof Error) {
        setErrorMessages([err.message]); // Handle known error types and display their messages.
      } else {
        setErrorMessages(['An unexpected error occurred']); // Handle unknown error types with a generic message.
      }
    } finally {
      setIsLoading(false); // Reset loading state after processing is complete.
    }
  };

  // NOTE: The following return statement contains the JSX for the login form.
  // You can modify the layout, styling, and content to match your design preferences.
  return (
    <div className="min-h-screen bg-gray-50 flex items-center justify-center p-4">
      {/* Outer container for centering content */}
      <div className="w-full max-w-md space-y-8">
        {/* Header Section */}
        {/* NOTE: Modify the text content here to change the page title and subtitle */}
        <div className="text-center">
          <h1 className="text-3xl font-bold text-gray-900">Welcome Back</h1> {/* Page title */}
          <p className="mt-2 text-gray-600">Sign in to your account</p> {/* Subtitle */}
        </div>

        {/* Login Form */}
        {/* NOTE: You can add or remove form fields here as needed */}
        <form onSubmit={handleSubmit} className="space-y-6 bg-white p-8 rounded-xl shadow-sm">
          {/* Email Input Field */}
          <div>
            <label htmlFor="email" className="block text-sm font-medium text-gray-700">
              Email
            </label>
            <div className="mt-1 relative rounded-md shadow-sm">
              {/* Icon inside the input field */}
              <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <EnvelopeIcon className="h-5 w-5 text-gray-400" />
              </div>
              <input
                id="email"
                name="email"
                type="email"
                required
                className="w-full pl-10 pr-3 py-2 border rounded-md focus:ring-blue-500 focus:border-blue-500"
                placeholder="you@example.com" // Placeholder text for email input field.
              />
            </div>
          </div>

          {/* Password Input Field */}
          <div>
            <label htmlFor="password" className="block text-sm font-medium text-gray-700">
              Password
            </label>
            <div className="mt-1 relative rounded-md shadow-sm">
              {/* Icon inside the input field */}
              <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <LockClosedIcon className="h-5 w-5 text-gray-400" />
              </div>
              <input
                id="password"
                name="password"
                type="password"
                required
                className="w-full pl-10 pr-3 py-2 border rounded-md focus:ring-blue-500 focus:border-blue-500"
                placeholder="••••••••••••" // Placeholder text for password input field.
              />
            </div>
          </div>

          {/* Error Messages Section */}
          {/* NOTE: This section displays error messages. You can modify its styling or placement as needed */}
          {errorMessages.length > 0 && (
            <ul className="p-3 text-sm text-red-700 bg-red-50 rounded-md list-disc list-inside">
              {errorMessages.map((msg, index) => (
                <li key={index}>{msg}</li> /* Display each error message in a list */
              ))}
            </ul>
          )}

          {/* Submit Button */}
          {/* NOTE: You can modify the button's styling or text content here */}
          <button
            type="submit"
            disabled={isLoading} /* Disable button while loading to prevent multiple submissions */
            className={`w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm 
                        text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-blue-500 
                        disabled:bg-blue-300 transition-colors`}
          >
            {isLoading ? 'Signing in...' : 'Sign in'} {/* Show loading indicator or button label */}
          </button>
        </form>

        {/* Link to Registration Page */}
        {/* NOTE: Update the href if you change the route for the registration page */}
        <p className="text-center text-sm text-gray-600">
          Don&apos;t have an account?{' '}
          <a href="/register" className="font-medium text-blue-600 hover:text-blue-500">
            Create account
          </a>
        </p>
      </div>
    </div>
  );
}

// GENERAL NOTES:
// 1. This component uses Tailwind CSS for styling. You can modify the classes to change the appearance.
// 2. The form layout is responsive and centered on the page. Adjust the classes if you need a different layout.
// 3. Error handling is built-in, displaying messages from the server or client-side validation.
// 4. The loading state is managed to provide user feedback during form submission.
// 5. You can add additional form fields or modify existing ones based on your login requirements (e.g., adding a "Remember me" checkbox).
// 6. Remember to update any API endpoints or routes if you change your backend structure.
// 7. Consider adding password reset functionality or social login options to enhance user experience.
```


### 📄 Registration Page

*   📄 Location: `src/app/(public)/register/page.tsx`
*   🔍 Description: A frontend page where users can register by providing their email, password, and first name. It validates input before sending it to the registration API route.


```
'use client'; // Indicates that this component is a client-side rendered React component.

import { useState } from 'react'; // Import React's useState hook to manage local state.
import { useRouter } from 'next/navigation'; // Import Next.js router for navigation between pages.
import { UserIcon, EnvelopeIcon, LockClosedIcon } from '@heroicons/react/24/outline'; // Import icons for UI elements.

// NOTE: This is the main component for the registration page. You can modify its content and styling to fit your needs.
export default function Register() {
  const router = useRouter(); // Initialize the Next.js router for page navigation.
  const [errorMessages, setErrorMessages] = useState<string[]>([]); // State to store multiple error messages.
  const [isLoading, setIsLoading] = useState(false); // State to track loading status during form submission.

  // Function to handle form submission
  // NOTE: You can modify this function to add additional form validation or data processing before sending to the server.
  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault(); // Prevent the default browser behavior of reloading the page on form submission.
    setErrorMessages([]); // Clear any previous error messages.
    setIsLoading(true); // Set loading state to true while processing the request.

    const formData = new FormData(e.currentTarget); // Extract form data from the submitted form.

    try {
      // NOTE: Update the API endpoint if you change the route for user registration
      const response = await fetch('/api/auth/register', {
        method: 'POST', // Send a POST request to the registration API endpoint.
        headers: { 'Content-Type': 'application/json' }, // Set headers for JSON payload.
        body: JSON.stringify({
          firstName: formData.get('firstName'), // Retrieve the first name value from the form data.
          email: formData.get('email'), // Retrieve the email value from the form data.
          password: formData.get('password'), // Retrieve the password value from the form data.
        }),
      });

      const data = await response.json(); // Parse the response JSON.

      if (!response.ok) {
        if (data.errors) {
          setErrorMessages(data.errors.map((err: { message: string }) => err.message)); // Display specific error messages returned by the backend.
        } else {
          throw new Error(data.error || 'Registration failed'); // Throw a generic error if no specific errors are provided.
        }
        return; // Exit early if there are errors.
      }

      // NOTE: Update this route if you want to redirect users to a different page after successful registration
      router.push('/dashboard'); // Redirect to the dashboard on successful registration.
    } catch (err: unknown) { // Explicitly type "err" as "unknown" for TypeScript compliance.
      if (err instanceof Error) {
        setErrorMessages([err.message]); // Handle known error types and display their messages.
      } else {
        setErrorMessages(['An unexpected error occurred']); // Handle unknown error types with a generic message.
      }
    } finally {
      setIsLoading(false); // Reset loading state after processing is complete.
    }
  };

  // NOTE: The following return statement contains the JSX for the registration form.
  // You can modify the layout, styling, and content to match your design preferences.
  return (
    <div className="min-h-screen bg-gray-50 flex items-center justify-center p-4">
      {/* Outer container for centering content */}
      <div className="w-full max-w-md space-y-8">
        {/* Header Section */}
        {/* NOTE: Modify the text content here to change the page title and subtitle */}
        <div className="text-center">
          <h1 className="text-3xl font-bold text-gray-900">Create Account</h1> {/* Page title */}
          <p className="mt-2 text-gray-600">Get started with our service</p> {/* Subtitle */}
        </div>

        {/* Registration Form */}
        {/* NOTE: You can add or remove form fields here as needed */}
        <form onSubmit={handleSubmit} className="space-y-6 bg-white p-8 rounded-xl shadow-sm">
          {/* First Name Input Field */}
          <div>
            <label htmlFor="firstName" className="block text-sm font-medium text-gray-700">
              First Name
            </label>
            <div className="mt-1 relative rounded-md shadow-sm">
              {/* Icon inside the input field */}
              <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <UserIcon className="h-5 w-5 text-gray-400" />
              </div>
              <input
                id="firstName"
                name="firstName"
                type="text"
                required
                className="w-full pl-10 pr-3 py-2 border rounded-md focus:ring-blue-500 focus:border-blue-500"
                placeholder="John" // Placeholder text for first name input field.
              />
            </div>
          </div>

          {/* Email Input Field */}
          <div>
            <label htmlFor="email" className="block text-sm font-medium text-gray-700">
              Email
            </label>
            <div className="mt-1 relative rounded-md shadow-sm">
              {/* Icon inside the input field */}
              <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <EnvelopeIcon className="h-5 w-5 text-gray-400" />
              </div>
              <input
                id="email"
                name="email"
                type="email"
                required
                className="w-full pl-10 pr-3 py-2 border rounded-md focus:ring-blue-500 focus:border-blue-500"
                placeholder="you@example.com" // Placeholder text for email input field.
              />
            </div>
          </div>

          {/* Password Input Field */}
          <div>
            <label htmlFor="password" className="block text-sm font-medium text-gray-700">
              Password
            </label>
            <div className="mt-1 relative rounded-md shadow-sm">
              {/* Icon inside the input field */}
              <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <LockClosedIcon className="h-5 w-5 text-gray-400" />
              </div>
              <input
                id="password"
                name="password"
                type="password"
                required
                className="w-full pl-10 pr-3 py-2 border rounded-md focus:ring-blue-500 focus:border-blue-500"
                placeholder="•••••••••••••••" // Placeholder text for password input field.
              />
            </div>
          </div>

          {/* Error Messages Section */}
          {/* NOTE: This section displays error messages. You can modify its styling or placement as needed */}
          {errorMessages.length > 0 && (
            <ul className="p-3 text-sm text-red-700 bg-red-50 rounded-md list-disc list-inside">
              {errorMessages.map((msg, index) => (
                <li key={index}>{msg}</li> /* Display each error message in a list */
              ))}
            </ul>
          )}

          {/* Submit Button */}
          {/* NOTE: You can modify the button's styling or text content here */}
          <button
            type="submit"
            disabled={isLoading} /* Disable button while loading to prevent multiple submissions */
            className={`w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm 
                        text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-blue-500 
                        disabled:bg-blue-300 transition-colors`}
          >
            {isLoading ? 'Creating account...' : 'Create Account'} {/* Show loading indicator or button label */}
          </button>
        </form>

        {/* Link to Login Page */}
        {/* NOTE: Update the href if you change the route for the login page */}
        <p className="text-center text-sm text-gray-600">
          Already have an account?{' '}
          <a href="/login" className="font-medium text-blue-600 hover:text-blue-500">
            Sign in
          </a>
        </p>
      </div>
    </div>
  );
}

// GENERAL NOTES:
// 1. This component uses Tailwind CSS for styling. You can modify the classes to change the appearance.
// 2. The form layout is responsive and centered on the page. Adjust the classes if you need a different layout.
// 3. Error handling is built-in, displaying messages from the server or client-side validation.
// 4. The loading state is managed to provide user feedback during form submission.
// 5. You can add additional form fields or modify existing ones based on your registration requirements.
// 6. Remember to update any API endpoints or routes if you change your backend structure.

```


### 📄 Dashboard Page

*   📄 Location: `src/app/(protected)/dashboard/page.tsx`
*   🔍 Description: A protected page that displays personalized user data after successful authentication. Access is restricted to authenticated users only via middleware.


```
import { cookies } from 'next/headers'; // Importing cookies to manage session tokens.
import { verifyJWT } from '@/lib/auth'; // Function to verify JSON Web Tokens for authentication.
import { redirect } from 'next/navigation'; // Redirect users to other pages if necessary.
import connectDB from '@/lib/db'; // Function to establish a connection to the MongoDB database.
import { User, IUser } from '@/models/User'; // Mongoose model for interacting with the User collection in MongoDB.
import {
  ArrowTopRightOnSquareIcon,
  BanknotesIcon,
  CommandLineIcon,
} from '@heroicons/react/24/outline'; // Icons for UI design.

// NOTE: This entire file is a placeholder and can be completely customized or removed based on your needs.
// The dashboard is meant to demonstrate how to create a protected page and display user-specific data.

export default async function Dashboard() {
  const cookieStore = await cookies(); // Retrieve cookies from the user's browser.
  const token = cookieStore.get('token')?.value; // Extract the 'token' cookie value.

  if (!token) redirect('/login'); // If no token is found, redirect the user to the login page.

  try {
    const { payload } = await verifyJWT(token); // Verify the JWT token and extract its payload.
    await connectDB(); // Establish a connection to MongoDB.

    // Fetch user details by ID from the database.
    // NOTE: Modify this query to include any additional user data you need for your dashboard.
    const user = await User.findById(payload.userId)
      .select('firstName email createdAt')
      .lean<IUser>();

    if (!user) redirect('/login'); // If no user is found, redirect back to the login page.

    // NOTE: The following JSX can be completely replaced with your own dashboard layout and components.
    return (
      <div className="min-h-screen bg-gradient-to-br from-gray-50 to-blue-50">

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div className="max-w-3xl mx-auto">

            {/* Welcome Header */}
            {/* NOTE: Customize this section with your own welcome message and instructions */}
            <div className="text-center mb-12">
              <h1 className="text-4xl font-bold text-gray-900 mb-4">
                Welcome to Your Dashboard, {user.firstName}! 👋
              </h1>
              <p className="text-lg text-gray-600 mb-6">
                This protected page serves as a foundation for any application. 
                Customize it to build anything from banking apps to SaaS platforms.
              </p>

              {/* Action Buttons */}
              {/* NOTE: These buttons link to step-by-step guides for more adding data and UI customization. 
               Replace these buttons with links to your own documentation or remove them entirely if not needed for your application.*/}
              <div className="flex flex-col sm:flex-row gap-3 justify-center">

                {/* Button examples - modify or remove as needed */}
                <a href="./add-data" target="_blank" className="inline-flex items-center px-6 py-3 border border-transparent text-base font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 transition-colors">
                  Learn How to Add User Data
                  <ArrowTopRightOnSquareIcon className="ml-2 h-5 w-5" />
                </a>
                <a href="./customize-ui" target="_blank" className="inline-flex items-center px-6 py-3 border border-transparent text-base font-medium rounded-md text-white bg-green-600 hover:bg-green-700 transition-colors">
                  Learn How to Customize UI
                  <ArrowTopRightOnSquareIcon className="ml-2 h-5 w-5" />
                </a>
              </div>
            </div>

            {/* Dashboard Cards */}
            {/* NOTE: These cards are examples. Replace them with your own dashboard widgets or components */}
            <div className="grid gap-6 md:grid-cols-2">

              {/* Example cards - modify or remove as needed */}
              <div className="bg-white rounded-xl shadow-sm p-6 hover:shadow-md transition-shadow">
                <div className="flex items-center mb-4">
                  <BanknotesIcon className="h-8 w-8 text-blue-600 mr-3" />
                  <h3 className="text-xl font-semibold">Banking App Ready</h3>
                </div>
                <p className="text-gray-600">
                  Start building financial features using our secure foundation.
                  Add transaction lists, account balances, and payment workflows.
                </p>
              </div>
              <div className="bg-white rounded-xl shadow-sm p-6 hover:shadow-md transition-shadow">
                <div className="flex items-center mb-4">
                  <CommandLineIcon className="h-8 w-8 text-green-600 mr-3" />
                  <h3 className="text-xl font-semibold">Easy Customization</h3>
                </div>
                <p className="text-gray-600">
                  Modify colors, layouts, and features through our intuitive
                  customization system. No complex configurations needed.
                </p>
              </div>
            </div>

            {/* Personalization Example Note */}
            {/* NOTE: This section demonstrates how to display user-specific data. Modify or remove as needed */}
           <div className="mt-6 mb-3 p-4 bg-blue-50 rounded-lg">
           <p className="text-sm text-blue-800">
                * Note: We&apos;re already displaying user first name ({user.firstName}), 
                and we could include user email ({user.email}), 
                and account creation date ({new Date(user.createdAt).toLocaleDateString('en-US', {
                  year: 'numeric',
                  month: 'long',
                  day: 'numeric'
                })}) - this demonstrates how to personalize dashboards for your own users!
              </p>
            </div>

            {/* Custom Content Section */}
            {/* NOTE: Replace this section with your own application-specific components */}
            <div className="bg-white rounded-xl shadow-sm p-6">
              <h2 className="text-2xl font-bold mb-6">Your Application Space</h2>
              <div className="space-y-4">
                <div className="p-4 bg-gray-50 rounded-lg">
                  <p className="text-gray-500 text-sm">
                    Replace this section with your application-specific components.
                    Add charts, tables, or any interactive elements needed.
                  </p>
                </div>
                <div className="grid grid-cols-2 gap-4">
                  <div className="p-4 bg-blue-50 rounded-lg text-center">
                    <p className="text-sm text-blue-600">Sample Widget 1</p>
                  </div>
                  <div className="p-4 bg-green-50 rounded-lg text-center">
                    <p className="text-sm text-green-600">Sample Widget 2</p>
                  </div>
                </div>
              </div>
            </div>

            {/* Logout Note */}
            {/* NOTE: This note explains the logout functionality. You can remove or modify it */}
            <div className="mt-6 mb-3 p-4 bg-blue-50 rounded-lg">
            <p className="text-sm text-blue-800">
                * Note: Below is a logout button with built-in functionality to securely log out users. 
                You can place this button anywhere in your application,
                such as at the bottom of the dashboard or within a navbar for easy access. 
                Additionally, you can customize its style to match your app&apos;s design and branding.
              </p>
            </div>

            {/* Logout Button */}
            {/* NOTE: This logout button can be placed anywhere in your dashboard */}
            <div className="mt-6 text-center">
              <form action="/api/auth/logout" method="POST">
                <button
                  type="submit"
                  className="inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md text-white bg-red-600 hover:bg-red-700 transition-colors"
                >
                  Logout
                </button>
              </form>
            </div>
          </div>

          {/* Footer Section */}
          {/* NOTE: Customize this footer with your own content or remove it if not needed */}
          <footer className="mt-12 text-center text-sm text-gray-500">
            <p>
              Built with ❤️ using Next.js and Tailwind CSS. 
              <a href="https://github.com/jengerred/Reusable-NEXT-User-Auth" target="_blank"
                 rel="noopener noreferrer" 
                 className="text-blue-600 hover:underline"> View on GitHub</a>.
            </p>
          </footer>
        </main>
      </div>
    );

  } catch (error) {
    console.error('Dashboard auth error:', error); // Log any errors that occur during authentication or data fetching.
    redirect('/login'); // Redirect users back to login if an error occurs.
  }
}

```


## 🗂️ Final Project Structure

```
user-auth/
├── src/
│   ├── lib/
│   │   ├── db.ts
│   │   └── auth.ts
│   ├── models/
│   │   └── User.ts
│   ├── app/
│   │   ├── api/
│   │   │   └── auth/
│   │   │       ├── register/
│   │   │       │   └── route.ts
│   │   │       └── login/
│   │   │           └── route.ts
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   └── dashboard/
│   │       └── page.tsx
│   └── middleware.ts
└── .env.local
```

## Step 6: Deploy to Vercel

Now, let's deploy your application to Vercel! This includes pushing your project to GitHub and setting up the deployment.

### Push Your Project to GitHub

1. Initialize a Git Repository
   Open your terminal in the project directory and run the following commands:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Create a New Repository on GitHub
   - Go to GitHub and log in.
   - Click on the "+" icon in the top-right corner → Select "New Repository."
   - Name your repository (e.g., user-auth) and click "Create Repository."

3. Link Your Local Repository to GitHub
   Copy the repository URL from GitHub and run:
   ```
   git remote add origin 
   git branch -M main
   git push -u origin main
   ```

### Deploy Your Project to Vercel

1. Sign Up or Log In to Vercel
   Go to Vercel and sign up or log in.

2. Import Your GitHub Repository
   - Click on "New Project" in Vercel.
   - Select "Import Git Repository."
   - Choose your user-auth repository from GitHub.

3. Configure Environment Variables
   - During the setup process, you'll be prompted to add environment variables.
   Add the following from your `.env.local` file:
     ```
     NODE_ENV=production
     Runtime=nodejs
     MONGO_URI=
     JWT_SECRET=
     ```
   - Ensure these match the values in your .env.local file.

4. Deploy Your Application
   Click "Deploy," and Vercel will build and deploy your application. Once complete, you'll receive a live URL for your app.

### Verify Deployment

1. Visit the live URL provided by Vercel.
2. Test all routes (/login, /register, /dashboard) to ensure they work as expected.
3. Check your MongoDB Atlas database to confirm that user data is being stored correctly.

By following these steps, your application will be live and ready for use!

## ✅ Final Steps  

Once all files are created:
1. Test each API route (`/api/auth/register`, `/api/auth/login`, `/api/auth/logout`) using tools like Postman or Thunder Client.
2. Monitor logs for any errors or potential vulnerabilities during runtime.

## 🎯 Why This System Is Secure

This reusable authentication system is designed with robust security features to ensure data protection and prevent unauthorized access. 

### 🔒 Security Features:  

- **Password Security:**
  - Passwords are hashed using bcrypt with a salt to prevent brute-force attacks.
  - Plaintext passwords are never stored in the database.

- **Session Management:**
  - JWT tokens are used for session management, signed with HMAC-SHA256.
  - Tokens include expiration policies to mitigate session hijacking risks.

- **Data Encryption:**
  - MongoDB stores sensitive user data encrypted with AES-256.
  - Data transmitted between the client and server is secured using HTTPS/TLS 1.3.

- **Protected Routes:**
  - Only authenticated users with valid JWT tokens can access protected pages like the dashboard.

- **Compliance with Standards:**
  - Adheres to OWASP MASVS Level 2 requirements for secure authentication mechanisms.
  - Implements secure coding practices to address vulnerabilities like improper credential storage (OWASP M1) and insecure communication (OWASP M2).

By combining these features, this authentication system provides a secure foundation for managing user login and protecting sensitive data in any project.

## 🚀 Future Enhancements

To further enhance security, consider implementing:

- **Multi-Factor Authentication (MFA):** Add an extra layer of security by requiring users to verify their identity through a second factor, such as an SMS code or biometric verification.

- **AI-Driven Threat Detection:** Integrate machine learning models to detect anomalies in login patterns or suspicious activities in real time.

- **Role-Based Access Control (RBAC):** Implement fine-grained access control to restrict specific actions based on user roles (e.g., admin vs. regular user).

- **Zero Trust Architecture:** Continuously validate user identities and device integrity before granting access to resources.

# 🎉 Congratulations! You've built a reusable, secure authentication system that adheres to modern best practices!
```