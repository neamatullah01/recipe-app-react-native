# 🍽️ React Native Recipe App 🍽️

A modern **Recipe Mobile Application** built using **React Native (Expo)** with a powerful backend powered by **Express** and **PostgreSQL**. This app allows users to explore recipes, watch tutorials, and manage their favorite dishes — all with a clean UI and smooth performance.

---

## 🚀 Features

### 🔐 Authentication (Clerk)

- Secure **Signup & Login**
- **6-digit email verification system**
- Fully managed authentication using Clerk (no custom auth needed)

### 🍳 Recipe Browsing

- Browse **featured recipes**
- Filter recipes by **categories**
- Clean and responsive UI

### 🔍 Search & Details

- Search recipes instantly
- View **detailed cooking instructions**
- Get ingredient lists and preparation steps

### 🎥 Video Tutorials

- Each recipe includes **YouTube video tutorials**
- Helps users follow along visually

### ❤️ Favorites System

- Add/remove recipes to **Favorites**
- Access saved recipes from a dedicated tab

### 🌈 UI & Themes

- Includes **8 different color themes**
- Easily customizable UI

### ⚡ Tech Stack

- **Frontend:** React Native + Expo
- **Backend:** Express.js
- **Database:** PostgreSQL (Neon DB recommended)

### 🆓 Free & Developer Friendly

- Uses **100% free tools**
- No paid services required to run the project

---

## 📁 Project Structure

```
root/
│
├── backend/     # Express + PostgreSQL API
├── mobile/      # React Native (Expo) App
└── README.md
```

---

## 🧪 Environment Variables Setup

### 🔧 Backend (`/backend/.env`)

Create a `.env` file inside the `backend` folder and add:

```env
PORT=5001
DATABASE_URL=your_neon_postgresql_connection_string
NODE_ENV=development
```

✅ **Explanation:**

- `PORT` → Backend server port
- `DATABASE_URL` → Your PostgreSQL database URL (Neon recommended)
- `NODE_ENV` → Environment mode (development/production)

---

### 📱 Mobile App (`/mobile/.env`)

Create a `.env` file inside the `mobile` folder and add:

```env
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

✅ **Explanation:**

- This key connects your app with Clerk authentication service

---

## 🔧 How to Run the Backend

```bash
cd backend
npm install
npm run dev
```

✅ This will:

- Install dependencies
- Start the Express server (usually on `http://localhost:5001`)

---

## 📱 How to Run the Mobile App

```bash
cd mobile
npm install
npx expo start
```

✅ This will:

- Start Expo development server
- Open options to run on:
  - Android Emulator
  - iOS Simulator
  - Physical Device (via QR code)

---

## 📌 Notes

- Make sure backend is running **before** using the mobile app
- Ensure correct `.env` values are set
- Use tools like:
  - **Postman** → for testing API
  - **Neon DB** → for free PostgreSQL hosting

---

## 🎯 Future Improvements (Optional Ideas)

- 📝 Add recipe creation (user-generated content)
- 💬 Add comments/reviews system
- 📊 Add nutrition information
- 🔔 Push notifications for new recipes
- 🌍 Multi-language support

---

## 🙌 Contribution

Feel free to:

- Fork the repo
- Improve UI/UX
- Add new features
- Fix bugs

---

## 📄 License

This project is open-source and free to use.

---

## 💡 Final Words

This project is perfect for:

- Learning **React Native with Expo**
- Understanding **full-stack mobile development**
- Practicing **authentication, APIs, and database integration**

Happy Coding! 🚀
