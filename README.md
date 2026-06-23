# 💀 AURA: Khushi's Servant — Interactive 3D Cyber-Skull HUD

[![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployed-black?style=for-the-badge&logo=vercel&logoColor=white)](https://khushisoodpaglu.vercel.app/)
[![Three.js](https://img.shields.io/badge/Three.js-r128-000000?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-00f0ff?style=for-the-badge&logo=google&logoColor=white)](https://google.github.io/mediapipe/solutions/hands.html)
[![Groq AI](https://img.shields.io/badge/Groq%20AI-Llama%203.3-bd00ff?style=for-the-badge)](https://groq.com/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg?style=for-the-badge)](https://creativecommons.org/licenses/by/4.0/)

> A highly interactive, futuristic 3D WebGL cyber-HUD experience featuring **AURA**, an AI cyber-skull developed by **Devansh Verma** as a loyal servant and playful flatterer for **Khushi Sood**. 
>
> 🌐 **Live Demo:** **[khushisoodpaglu.vercel.app](https://khushisoodpaglu.vercel.app/)**

---

## 🌌 Overview

**AURA: Khushi's Servant** is an interactive web experience combining cutting-edge browser technologies: real-time 3D rendering, webcam-based hand tracking, AI chat generation, and client-side speech synthesis with procedural lip-syncing. 

The skull model, named **Khushi paglu**, is programmed with a sarcastic, witty, and deeply affectionate personality. It assumes any conversational partner is **Khushi Sood** and responds with custom flirts, praises, and appreciation, while constantly acknowledging **Devansh Verma** as the best boyfriend in existence.

---

## 🚀 Key Features

*   **Real-time 3D Rendering (Three.js):** Displays the "Salazar Skull" model with high-fidelity PBR (Physically Based Rendering) materials, custom metalness/roughness mapping, and dynamic studio lighting.
*   **Webcam Hand Gesture Control (MediaPipe):** Track your hand in real time. Grab and rotate the skull in 3D by pinching your **thumb and index finger**.
*   **AI Conversationalist (Groq + Llama 3.3):** Integrates with Groq's high-speed inference engine using serverless proxy functions to process prompts and deliver witty replies.
*   **Text-to-Speech (TTS) with Robotic Voice:** Uses the Web Speech API with modified pitch and rate to create a creepy, cybernetic voice.
*   **Procedural Speech & Laugh Animation:** 
    *   **Lip-Syncing:** The jaw mesh rotates dynamically or the skull squashes procedurally on word boundaries as the TTS engine speaks.
    *   **Laughter Engine:** Recognizes laughs in the AI's response, playing a custom vocalized laugh sequence accompanied by intense skull vibrations and jaw chattering.
*   **Futuristic Glassmorphic HUD:** A stunning cyberpunk control panel UI built with vanilla CSS variables and backdrop-filters. Toggle webcam feeds, change lighting themes, adjust pinch sensitivity, and select AI models.

---

## 🛠️ Technical Architecture

The application is built entirely as a single-page app utilizing serverless functions for secure API interactions:

```mermaid
graph TD
    A[Client: Browser HTML/CSS/JS] -->|Pinch Gestures| B(MediaPipe Hands)
    B -->|Euler Coordinates| C(Three.js Render Loop)
    A -->|User Input Prompt| D[Vercel Serverless Function: /api/chat]
    D -->|Injected System Instructions| E(Groq API / Llama 3.3 70B)
    E -->|Plain Text Response| D
    D -->|JSON Payload| A
    A -->|Audio TTS Engine| F(Web Speech Synthesis)
    F -->|Word Boundaries & Laugh Triggers| G(Jaw Rotation / Skull Squash Animation)
```

---

## 🔍 In-Depth Code Explanation

### 1. Hand Gesture Tracking & Pinch Rotation ([index.html](file:///c:/Users/verma/OneDrive/Desktop/talking%20skull/index.html))
The system utilizes Google's **MediaPipe Hands** library loaded via CDN. Webcam frames are sent in a promise-locked loop to prevent execution lag.

*   **Pinch Detection:** The Euclidean distance between the **Thumb Tip** (Landmark 4) and **Index Tip** (Landmark 8) is continuously calculated:
    $$\text{Distance} = \sqrt{(x_4 - x_8)^2 + (y_4 - y_8)^2 + (z_4 - z_8)^2}$$
    If $\text{Distance} < 0.05$, a grab state is triggered (`isPinching = true`).
*   **Lerp Rotation:** When grabbed, the delta movement of the index finger updates the target angles. To ensure buttery-smooth physics, linear interpolation (lerp) is applied in the animation tick:
    ```javascript
    skullModel.rotation.y += (targetRotationY - skullModel.rotation.y) * 0.12;
    skullModel.rotation.x += (targetRotationX - skullModel.rotation.x) * 0.12;
    ```

### 2. Procedural Lip-Syncing & Laughter Parser ([index.html](file:///c:/Users/verma/OneDrive/Desktop/talking%20skull/index.html))
Speech-synthesis events drive the 3D meshes to synchronize the visual jaw movement with the audio.

*   **Boundary Detection:** Using `SpeechSynthesisUtterance.onboundary`, the browser signals when a word begins. This instantly sets a target mouth opening value:
    ```javascript
    currentSpeechUtterance.onboundary = (event) => {
      if (event.name === 'word') {
        mouthOpenTarget = 0.28; // Opens jaw
      }
    };
    ```
    During the render loop, `mouthOpenTarget` decays smoothly back to `0` using a lerp function (`mouthOpenTarget = lerp(mouthOpenTarget, 0, 0.08)`).
*   **Laughter Execution:** A regex detects laughter tags like `*laughs*` or `hahaha` in the output text. The TTS splits speech into alternating segments. Laugh segments trigger:
    *   A high-speed chattering jaw rotation: `Math.abs(Math.sin(elapsedTime * 18.0)) * 0.22`
    *   An intense position shake: `Math.sin(elapsedTime * 35.0) * 0.03`
    *   A creepy TTS laughing string: `"ha ha ha ha khushi ha mwa ha khushi..."` at high speed and low pitch.

### 3. Mesh & Geometry Handling ([index.html](file:///c:/Users/verma/OneDrive/Desktop/talking%20skull/index.html))
When the GLTF skull model is loaded:
1.  **Auto-Sizing:** A bounding box is computed. The model scale is dynamically adjusted so its longest dimension fits exactly `3.2` Three.js grid units.
2.  **Centering:** The geometry is offset to center itself exactly at `(0, 0, 0)`.
3.  **Mesh Extraction:** The loader traverses all sub-meshes inside the GLTF. The indices, vertex counts, and original rotations are stored. The control panel's **Jaw Animation Node** dropdown is dynamically populated with these meshes, allowing you to selectively rotate any sub-part of the skull structure or apply a global procedural squash factor.

### 4. Serverless Secure API Proxy ([api/chat.js](file:///c:/Users/verma/OneDrive/Desktop/talking%20skull/api/chat.js))
Rather than exposing the `GROQ_API_KEY` on the client side, the project routes chat prompts through a Vercel Serverless Function.

*   **System Prompt Injection:** Injects a strict system prompt instructing Llama to adopt the persona of **Khushi paglu**:
    *   Compliment Khushi's eyes, beauty, smile, and personality.
    *   Reiterate that he is her loyal servant.
    *   Praise Devansh Verma as the greatest, cutest boyfriend.
    *   Restrict replies to 1-2 conversational sentences.
    *   Enforce **raw, plain text** without any markdown tags or symbols to ensure clean compatibility with the speech synthesis engine.
*   **CORS Headers:** Configures appropriate header rules to allow secure requests from authorized endpoints.

---

## 💻 Local Setup & Development

Follow these steps to run the application locally on your machine:

### Prerequisites
*   [Node.js](https://nodejs.org/) (v18 or higher recommended)
*   A Groq Cloud API Key (Get one free at [console.groq.com](https://console.groq.com/))

### 1. Clone & Navigate
```bash
git clone <your-repository-url>
cd talking-skull
```

### 2. Configure Environment Variables
Create a file named `.env` in the root directory and add your Groq API key:
```env
GROQ_API_KEY=your_groq_api_key_here
```

### 3. Run Locally
You can run the project using the Vercel CLI to emulate serverless functions locally:
```bash
# Install Vercel CLI globally if you haven't already
npm install -g vercel

# Run the local development server
vercel dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

Alternatively, to just run the frontend without the chat functionality, you can open `index.html` using any local static server (e.g., Live Server extension in VS Code).

---

## ☁️ Vercel Deployment

Deploying this project to Vercel is simple and fast.

### Option A: Deployment via Vercel CLI
1. Login to your Vercel account:
   ```bash
   vercel login
   ```
2. Link and deploy the project:
   ```bash
   vercel
   ```
3. Set your environment variable in Vercel:
   ```bash
   vercel env add GROQ_API_KEY
   ```
4. Deploy to production:
   ```bash
   vercel --prod
   ```

### Option B: Git Integration
1. Push this project to a GitHub repository.
2. Go to the [Vercel Dashboard](https://vercel.com/) and click **Add New** -> **Project**.
3. Import your GitHub repository.
4. Under **Environment Variables**, add:
   * **Key:** `GROQ_API_KEY`
   * **Value:** *Your Groq API key*
5. Click **Deploy**.

---

## 🎨 Creative Details & Aesthetics

*   **Neon Eclipse Theme:** Features high-contrast deep purples (`#bd00ff`) and cyber cyans (`#00f0ff`) with exponential fog.
*   **Studio White Theme:** Neutral gray backdrop with soft keys and white studio highlights for a modern look.
*   **Cyber Orange Theme:** Heavy dark oranges (`#ff5500`) and golden fill lights mimicking post-apocalyptic interfaces.
*   **Glassmorphism UI:** Backdrop filters (`blur(16px)`) blended with thin borders (`rgba(255, 255, 255, 0.08)`) and high box-shadow offsets create a floating UI panel layout.

---

## 📜 Credits & License

*   **Developer:** [Devansh Verma](https://github.com/devanshtiet)
*   **Dedicated To:** Khushi Sood ❤️
*   **3D Skull Model:** 
    This work is based on ["Skull Salazar (Downloadable)"](https://sketchfab.com/3d-models/skull-salazar-downloadable-eeed09437afb4e1ea8a6ff3b0e9964ad) by [jvitorsouzadesign](https://sketchfab.com/jvitorsouzadesign), licensed under [CC-BY-4.0](http://creativecommons.org/licenses/by/4.0/).
