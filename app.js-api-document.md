
## Overview

This API provides services for managing an application with features like user authentication, tag management, and more. The application runs on a specified port (default: 3000) and interfaces with a MongoDB database. The API supports logging, CORS, JSON parsing, and serves static files from the "public" directory.

## Base URL

The base URL of the API is determined by the server's host and port, but is generally in the format `http://localhost:PORT` (e.g., `http://localhost:3000`).

---

## General Information

### Environment Variables

The API uses the following environment variables:

- `PORT`: The port on which the server listens (default: 3000).
- `DB_URL`: The MongoDB connection string.
- `JWT_SECRET`: The secret key used for JWT authentication (if applicable).

### Middleware

The API employs the following middleware:

1. **morgan**: Logs HTTP requests and errors using "combined" format.
2. **cors**: Enables Cross-Origin Resource Sharing for all routes.
3. **express.json**: Parses incoming JSON requests and puts the parsed data in `req.body`.
4. **express.static**: Serves static files from the "public" directory.

---

## Endpoints

### 1. **Home Route**

**URL**: `/`

**HTTP Method**: GET

**Description**: Serves static files from the "public" directory.

**Response**:

- **200 OK**: Returns the requested static file if it exists.
- **404 Not Found**: If the requested file does not exist.

### 2. **User Authentication**

- For authentication-related endpoints, such as sign-up, sign-in, and sign-out, refer to the respective route handlers defined within the routes imported in `./routes/routes.js`.

### 3. **Tag Management**

- For tag management endpoints, such as creating, updating, deleting, and fetching tags, refer to the respective route handlers defined within the routes imported in `./routes/routes.js`.

---

### MongoDB Connection

The API connects to a MongoDB database using the connection string specified in `DB_URL` environment variable.

- **Error Handling**: If the connection fails, the server will log the error and stop.

---

### Starting the Server

To start the server, run the application using Node.js. The server listens on the port specified in the `PORT` environment variable or defaults to port 3000.

---

This documentation provides a high-level overview of the application's structure, middleware, and the general setup. For more detailed information on each endpoint, refer to the specific route handlers in the imported `routes.js` file.