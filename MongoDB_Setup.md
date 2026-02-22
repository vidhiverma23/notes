# MongoDB Setup Notes

## 1. Installing MongoDB

- Download MongoDB Community Server from the official website
- Follow installation instructions for your OS
- Verify installation:


mongod --version


---

## 2. Running MongoDB Locally

Start MongoDB server:


mongod


Default connection string:


mongodb://localhost:8000


---

## 3. Connecting with MongoDB Compass

Steps:

1. Open MongoDB Compass
2. Click New Connection
3. Paste connection string:


mongodb://localhost:8000


4. Click Connect

---

## 4. Creating Database & Collection

- Click "Create Database"
- Enter Database Name (example: job-portal)
- Enter Collection Name (example: users)

---

## 5. Inserting Documents

Example document:

```json
{
  "name": "Vidhi",
  "email": "vidhi@email.com",
  "role": "student"
}
