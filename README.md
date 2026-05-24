# 🤖 YIP AI Assistant

Welcome to the **YIP AI Assistant**! This is a simple, modern, and beginner-friendly AI chatbot built to help participants and students get information about the **YIP 2.0 Event**.

Built with **Next.js 14**, **TailwindCSS**, **Google Gemini 1.5 Flash**, and **Vercel AI SDK**.

---

## 🚀 Quick Start (For Beginners)

### 1. Prerequisites
Before you start, make sure you have **Node.js** installed on your computer.
- **Download Node.js:** [https://nodejs.org/](https://nodejs.org/) (Choose the "LTS" version)

### 2. Open Your Terminal
- **Windows:** Search for "PowerShell" or "Command Prompt".
- **Mac/Linux:** Open the "Terminal" app.

### 3. Setup the Project
Navigate to the project folder in your terminal and run:

```bash
# Install the necessary packages
npm install

# Run the project locally
npm run dev
```

Now, open [http://localhost:3000](http://localhost:3000) in your browser to see the app!

---

## 🔑 Environment Variables

To make the AI work, you need to connect it to **Google Gemini** and **Upstash Redis** (for rate limiting).

1. Create a file named `.env.local` in the root folder of this project.
2. Copy the content from `.env.example` into `.env.local`.
3. Fill in your keys:

### Get Google Gemini Key (FREE)
1. Go to [Google AI Studio](https://aistudio.google.com/).
2. Click **"Get API key"**.
3. Copy the key into `GOOGLE_GENERATIVE_AI_API_KEY`.

### Get Upstash Redis Keys (FREE)
1. Go to [Upstash](https://upstash.com/) and create a free account.
2. Create a new **Redis** database.
3. Scroll down to the **"REST API"** section.
4. Copy the `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`.

---

## 🛡️ Security Note
**Why are we using .env.local?**
In web development, API keys are like passwords. If you put them directly in your frontend code (the code the user sees), anyone can steal them and use your credits.
- Next.js keeps variables in `.env.local` **Server-Side only**.
- This means the user's browser never sees your keys.
- **NEVER** commit your `.env.local` file to GitHub.

---

## ☁️ Deployment to Vercel

### 1. Push Code to GitHub
First, initialize your git repository:

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

### 2. Connect to Vercel
1. Go to [Vercel](https://vercel.com/) and sign in with GitHub.
2. Click **"Add New"** -> **"Project"**.
3. Import your `yip-ai-assistant` repository.
4. **IMPORTANT:** Before clicking "Deploy", expand the **"Environment Variables"** section.
5. Add your keys here just like in your `.env.local`:
   - `GOOGLE_GENERATIVE_AI_API_KEY`
   - `UPSTASH_REDIS_REST_URL`
   - `UPSTASH_REDIS_REST_TOKEN`
6. Click **Deploy**!

---

## 📂 Project Structure
- `/app/api/chat/route.ts`: The "brain" that talks to Google Gemini.
- `/components/ChatInterface.tsx`: The visual chat window.
- `/lib/context.ts`: **THE KNOWLEDGE BASE.** Paste your event info here!
- `/lib/ratelimit.ts`: Logic to prevent spam (30 messages per 6 hours).

---

## 🛠️ Customizing the AI Info
To change what the AI knows, open `lib/context.ts` and update the `EVENT_CONTEXT` string with your own event details.

---

Made with ❤️ for YIP 2.0
