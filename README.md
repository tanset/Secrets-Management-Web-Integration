# Secrets Management Web App

This project is a Node.js web application designed to demonstrate interaction with a RESTful API using **Express** and **Axios**. It provides a user interface to perform CRUD (Create, Read, Update, Delete) operations on "secrets".

## Setup Instructions

### 1. Get Your Auth Token

To use this project, you must first obtain an authentication token:

1. Go to [https://secrets-api.appbrewery.com/](https://secrets-api.appbrewery.com/).
2. Register/Login to receive your **Bearer Token**.

### 2. Configure the Project

Open the `index.js` file and locate the `yourBearerToken` constant. Paste your token between the quotes:

```javascript
const yourBearerToken = "YOUR_TOKEN_HERE";
```

### 3. Installation

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the server:
   ```bash
   node index.js
   ```
3. Access the app at `http://localhost:3000`.

---

## UI to API Mapping

The application uses an HTML form with multiple submit buttons. Each button triggers a specific route in the Express backend, which then performs the corresponding API call.

| Button     | Method   | Express Route    | API Endpoint   | Description                        |
| :--------- | :------- | :--------------- | :------------- | :--------------------------------- |
| **GET**    | `GET`    | `/get-secret`    | `/secrets/:id` | Retrieves a secret by ID.          |
| **POST**   | `POST`   | `/post-secret`   | `/secrets`     | Creates a new secret.              |
| **PUT**    | `PUT`    | `/put-secret`    | `/secrets/:id` | Updates/Replaces an entire secret. |
| **PATCH**  | `PATCH`  | `/patch-secret`  | `/secrets/:id` | Partially updates a secret.        |
| **DELETE** | `DELETE` | `/delete-secret` | `/secrets/:id` | Deletes a secret by ID.            |

## How it Works

1. **User Input**: The user enters the `Id`, `Secret`, or `Score` in the form fields.
2. **Form Submission**: Clicking a button sends a `POST` request to the server based on the `formaction` attribute.
3. **Backend Logic**: The Express server extracts the data from `req.body` and uses **Axios** to communicate with the external API using the Bearer Token for authentication.
4. **Response**: The API response is stringified and rendered back to the `index.ejs` view.
