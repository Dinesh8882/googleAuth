# Google OAuth + JWT Example (Node.js)

This project demonstrates how to authenticate users with **Google OAuth 2.0** using **Passport** and issue a **JSON Web Token (JWT)** for API authentication.

---

## ✅ Step 1: Create Google OAuth Credentials

### 1.1 Create a Google Cloud Project
1. Go to the **Google Cloud Console**.
2. Sign in with your Google account.
3. Click the **project dropdown** at the top.
4. Select **New Project**, give it a name, and click **Create**.

### 1.2 Configure the OAuth Consent Screen
1. In the console, go to **APIs & Services > OAuth consent screen**.
2. Choose **External** for user type and click **Create**.
3. Fill in:
   - **App name:** your app’s name
   - **User support email:** your email
   - **Developer contact email:** your email
4. Click **Save and Continue**.

### 1.3 Create OAuth Client Credentials
1. Go to **APIs & Services > Credentials**.
2. Click **Create Credentials** → **OAuth client ID**.
3. Choose **Web application**.
4. Under **Authorized redirect URIs**, add:
   - `http://localhost:3000/auth/google/callback`
5. Click **Create**.
6. Copy the **Client ID** and **Client Secret**.

---

## ✅ Step 2: Initialize the Node.js Project

### 2.1 Create the project directory
```bash
mkdir google-auth-jwt
cd google-auth-jwt
```

### 2.2 Initialize npm
```bash
npm init -y
```

### 2.3 Install dependencies
```bash
npm install express passport passport-google-oauth20 jsonwebtoken dotenv
```

---

## ✅ Step 3: Configure Environment Variables

Create a file named `.env` in the project root and add:

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
JWT_SECRET=your-jwt-secret
```

> Replace the placeholders with the values from the Google Cloud Console.

---

## ✅ Step 4: Set Up the Express App

Create `app.js` in the project root and add the following:

```js
require('dotenv').config();
const express = require('express');
const passport = require('passport');
const jwt = require('jsonwebtoken');
const { Strategy: GoogleStrategy } = require('passport-google-oauth20');

const app = express();
const PORT = process.env.PORT || 3000;

app.use(passport.initialize());

passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      callbackURL: '/auth/google/callback',
    },
    (accessToken, refreshToken, profile, done) => {
      // In a real app, find/create the user in your database.
      done(null, profile);
    }
  )
);

app.get(
  '/auth/google',
  passport.authenticate('google', { scope: ['profile', 'email'] })
);

app.get(
  '/auth/google/callback',
  passport.authenticate('google', { session: false }),
  (req, res) => {
    const token = jwt.sign(
      { id: req.user.id, displayName: req.user.displayName },
      process.env.JWT_SECRET,
      { expiresIn: '1h' }
    );

    res.json({ token });
  }
);

app.listen(PORT, () => {
  console.log(`Server running: http://localhost:${PORT}`);
});
```

---

## ▶️ Run the App

Start the server:

```bash
node app.js
```

Then visit:

- `http://localhost:3000/auth/google` to start login

---

## 🔐 Notes

- Make sure `.env` is **not** committed to source control.
- In production, use HTTPS and secure session handling.
