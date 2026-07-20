# Full-Stack Portfolio Application (Express + React Vite)

This is a unified full-stack web application designed to run seamlessly in **Visual Studio Code**. The project integrates an **Express backend** and a **React + Vite frontend** into a single cohesive workspace.

In development mode, Express hosts Vite as a middleware. This allows both the server (API endpoints, WebSockets) and the client (frontend) to run concurrently on a single port (`http://localhost:3000`), avoiding any CORS configuration hurdles.

---

## 🚀 Quick Start in Visual Studio Code

### 1. Prerequisites
Make sure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v18.0.0 or higher recommended)
- [Visual Studio Code](https://code.visualstudio.com/)

### 2. Project Installation
1. Open Visual Studio Code.
2. Open the project root folder: `File` ➔ `Open Folder...` (select the directory containing this `README.md` and `package.json`).
3. Open the integrated terminal (`Ctrl+`` or `Terminal` ➔ `New Terminal`).
4. Run the installation command:
   ```bash
   npm install
   ```
   > **Note:** The root `package.json` includes a custom `postinstall` script that automatically runs `npm install` inside the `/client` directory too. You do not need to navigate into folders to install dependencies!

### 3. Environment Setup
1. Copy the template `.env.example` file to a new file named `.env` in the root directory:
   - On Linux/macOS: `cp .env.example .env`
   - On Windows (CMD): `copy .env.example .env`
   - Or right-click `.env.example` in VS Code ➔ `Copy` ➔ `Paste` and rename it to `.env`.
2. Configure the variables:
   - **PORT**: Default is `3000`.
   - **MONGODB_URI**: Paste your MongoDB connection string here to persist data. If left blank, the app will **automatically fallback to an in-memory/simulated database** so you can run it out-of-the-box!
   - **SMTP Mail Settings**: (Optional) For contact form email delivery. If omitted, emails will gracefully simulate output inside the server console log.

---

## ⚙️ Running & Debugging in VS Code

We have pre-configured a VS Code run profile for you.

### Method A: One-Click VS Code Debugger (Recommended)
1. Click the **Run and Debug** icon in the Activity Bar on the side of VS Code (or press `Ctrl+Shift+D` / `Cmd+Shift+D`).
2. At the top of the pane, select **"Debug Unified Server (Express + Vite)"** from the dropdown menu.
3. Click the green **Play (Start Debugging)** button (or press `F5`).
4. Open your browser and go to: **`http://localhost:3000`**

### Method B: Terminal Command
1. Open the VS Code integrated terminal.
2. Run the development script:
   ```bash
   npm run dev
   ```
3. Open your browser and go to: **`http://localhost:3000`**

---

## 📂 Project Structure

- **`/` (Root)**: Core Node.js configuration, environment templates, and the main Express server bootloader.
- **`/server`**: The Express.js backend.
  - `/server/server.ts`: Initializes the HTTP server, WebSockets, Mongoose connection, and integrates Vite middleware in development.
  - `/server/src`: Express routers, models, middleware, controllers, and services.
- **`/client`**: The React + Vite frontend.
  - `/client/src/App.jsx`: Main routing and application layout.
  - `/client/src/pages/`: Frontend pages (Portfolio main pages, Admin Dashboard, etc.).
  - `/client/src/components/`: Modular Tailwind UI components.
  - `/client/src/services/`: Client-side state and HTTP/WebSocket services.

---

## 🛠️ Production Build and Deployment

To compile the application for production, run:
```bash
npm run build
```
This builds the client static files into the client's output folder, and is ready for host deployment. To run the production server locally, execute:
```bash
npm start
```
This runs the Express server in production mode, serving pre-built static client files from the `dist` folder.
