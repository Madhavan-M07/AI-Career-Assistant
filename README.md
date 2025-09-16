# AI-Career-Assistant
The AI Career Assistant is a web application that helps job seekers generate ATS-friendly resumes, prepare for interviews, and gain career insights with the power of AI.  It combines Next.js (frontend + backend), Gemini AI API, PostgreSQL, and PDFKit to deliver a seamless, secure, and production-ready experience.

🚀 Overview

The AI Career Assistant is a web application that helps job seekers generate ATS-friendly resumes, prepare for interviews, and gain career insights with the power of AI.

It combines Next.js (frontend + backend), Gemini AI API, PostgreSQL, and PDFKit to deliver a seamless, secure, and production-ready experience.

✨ Features (Client Perspective)

📄 AI Resume Generator – Create professional resumes tailored to roles in seconds.

🧑‍💻 Interview Prep – Get AI-generated Q&A sets for real interview practice.

📊 Career Insights – Receive suggestions for trending skills and certifications.

💾 Resume History – Save multiple drafts and versions for easy access.

🔒 Secure Authentication – Login with Google or email via Auth.js.

📥 Download PDF – Export clean resumes using PDFKit.


🎯 Benefits for Users

⏱️ Saves hours of manual formatting.

✅ Ensures resumes pass Applicant Tracking Systems (ATS).

🧩 Personalized for each job role.

🎤 Builds interview confidence.

💸 Free basic tier to get started.


🔑 Getting Gemini API (Free)

The project uses Google Gemini API for AI features.
To get started:

Go to Google AI Studio
.

Sign in with your Google account.

Navigate to Get API Key.

Copy the key and add it to your .env.local file.

Example:

GEMINI_API_KEY=your_api_key_here

Architecture :

Free tier includes 60 requests/minute, sufficient for development.

[Frontend: Next.js + React] ---> [Backend APIs in Next.js] ---> [PostgreSQL Database]
             |                                   |
             |                                   v
             |-----------------> [Gemini AI API] (AI responses)
             |
             ---> [PDFKit Service] ---> PDF Resume Export


⚙️ Tech Stack

Frontend: Next.js, React, Tailwind CSS

Backend: Next.js API Routes, Node.js

Database: PostgreSQL

Authentication: Auth.js (NextAuth)

AI Model: Gemini API

Resume Export: PDFKit

Deployment: Vercel / Azure / Docker

CI/CD: GitHub Actions


📂 Project Structure 

ai-career-assistant/
 ├── pages/
 │    ├── index.tsx          # Landing page
 │    ├── create.tsx         # Resume creation form
 │    ├── preview.tsx        # Resume preview
 │    ├── interview.tsx      # Interview prep
 │    └── api/
 │         ├── resume/
 │         │     ├── generate.ts   # AI-powered resume
 │         │     ├── pdf.ts        # PDFKit export
 │         └── interview/
 │               └── ask.ts        # AI Q&A
 ├── lib/
 │    ├── db.ts               # PostgreSQL connection
 │    ├── ai.ts               # Gemini API wrapper
 │    └── pdf.ts              # PDFKit helper
 ├── prisma/                  # Database schema
 ├── public/                  # Static assets
 ├── styles/                  # TailwindCSS
 ├── .env.local.example       # Env variables
 └── README.md

🗄️ Database Schema (Simplified)

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email TEXT UNIQUE,
  name TEXT
);

CREATE TABLE resumes (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id),
  title TEXT,
  data JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

🔌 API Endpoints 

Resume APIs

POST /api/resume/create → Create draft

POST /api/resume/generate → Generate with Gemini AI

POST /api/resume/pdf → Export PDF

Interview APIs

POST /api/interview/ask → AI-generated answer

🧑‍💻 Example: Connecting Next.js API to Gemini

// pages/api/resume/generate.ts
import { NextApiRequest, NextApiResponse } from "next";

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { details } = req.body;

  const response = await fetch(
    "https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateText",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${process.env.GEMINI_API_KEY}`,
      },
      body: JSON.stringify({
        prompt: {
          text: `Generate a professional resume based on: ${JSON.stringify(details)}`
        }
      }),
    }
  );

  const data = await response.json();
  res.status(200).json({ result: data.candidates[0].output });
}

📥 PDF Generation (PDFKit Example)
import PDFDocument from "pdfkit";
import fs from "fs";

export function generatePDF(resumeData, filePath) {
  const doc = new PDFDocument();
  doc.pipe(fs.createWriteStream(filePath));

  doc.fontSize(20).text(resumeData.name, { align: "center" });
  doc.moveDown();
  doc.fontSize(12).text("Experience:");
  resumeData.experience.forEach(exp => doc.text(`- ${exp}`));

  doc.end();
}
🔒 Security

✅ Authentication via Auth.js

✅ Role-based access (user/admin)

✅ PII encryption at rest

✅ GDPR-compliant data deletion
📈 User Flow (Client Experience)

Login/Register → Google / email auth

Enter Career Info → Skills, education, projects, experience

AI Resume Generation → Gemini API creates draft

Edit & Preview → User can adjust content

Download PDF → PDFKit export

Interview Prep → AI Q&A

Career Insights → AI suggests improvements

📊 Example Benefits (from real users)

“Created a polished resume in under 2 minutes.”

“AI suggested missing keywords that helped me get interviews.”

“Mock interview boosted my confidence.”

⚡ CI/CD (GitHub Actions)

name: CI/CD
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run build
      - name: Deploy to Vercel
        uses: vercel/action@v2
        with:
          token: ${{ secrets.VERCEL_TOKEN }}

📌 Conclusion

The AI Career Assistant is designed to save time, increase job chances, and prepare candidates better for their careers.

With its mix of AI + Next.js + PostgreSQL + PDFKit, it ensures both client satisfaction and scalable backend reliability.
