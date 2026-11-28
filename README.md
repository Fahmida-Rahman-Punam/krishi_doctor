# KrishiDoctor (কৃষি ডাক্তার)

An AI crop doctor for Bangladeshi farmers. Upload or capture a photo of a
diseased leaf and get a diagnosis, treatment advice, and prevention tips in
Bangla (with an English toggle). A built-in chatbot, "Krishi Sahayak", answers
follow-up farming questions.

Built for the GDG Sonargaon "Build with AI" workshop.

## Problem
Farmers lose crops to disease because agriculture experts are often far away.
KrishiDoctor gives quick first-step guidance from a phone photo.

## Features
- Leaf photo upload or camera capture (images only, max 5MB, resized before sending)
- Optional crop selection, or auto-detect
- Two-step Gemini pipeline: (1) identify crop, disease, and confidence from the
  image, (2) generate causes, treatment steps, organic options, and prevention
- Bangla and English interface
- Chatbot that knows your latest diagnosis and answers farming questions
- Safe handling of errors, non-plant photos, and low-confidence results
- It never gives exact pesticide doses; it tells the farmer to ask a local
  agriculture officer

## How it was built
- Single file: `index.html` (HTML, CSS, JavaScript, Tailwind via CDN, no backend)
- Code written with Google Antigravity
- App intelligence powered by the Gemini API
- See `MODELS.md` for the models used

## Run it
1. Download `index.html`.
2. Get a free API key from Google AI Studio (aistudio.google.com).
3. Open `index.html` in a text editor. Near the top of the script, replace the
   placeholder key and set the model names.
4. Open the file in Chrome.

## Security note
This demo keeps the API key in the browser file, so never publish your real
key. In production, the key must sit behind a small server proxy.

## Disclaimer
AI advice only. Always confirm with a local agriculture officer.
