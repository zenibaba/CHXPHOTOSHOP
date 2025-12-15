# CHX Photoshop - AI Creative Suite 🚀

CHX Photoshop is a world-class, neomorphic AI-powered photo editing suite. It leverages the latest **Google Gemini 2.5** models to provide professional-grade image manipulation directly in the browser.

## ✨ Core Features

*   **Time Travel (AI Restoration):** Repair old photos, colorize B&W memories, and sharpen faces using neural reconstruction.
*   **Magic Expand:** Hallucinate borders and expand canvas aspect ratios seamlessly.
*   **Ghost Eraser:** Object removal with high-fidelity inpainting.
*   **Light Forge:** Change the direction and quality of light in any scene using 3D-aware relighting.
*   **Face Fusion:** Professional identity transfer and face swapping.
*   **Product Stage:** E-commerce focused background generation with coherent shadows and reflections.
*   **Social Synth:** Create aesthetic, high-resolution social media mockups for X (Twitter) and LinkedIn.
*   **Studio Pro:** Full-featured layer-based editor with filters, text, and AI artistic stylization.
*   **Plus:** Passport grid generation (A4 print-ready), PFP maker, Smart Crop, 4K Upscaler, and Background Remover.

## 🛠 Prerequisites

-   **Node.js:** v18 or higher.
-   **Google AI API Key:** Obtain a free key from [Google AI Studio](https://aistudio.google.com/).

## 🚀 Getting Started

### 1. Installation

Clone the repository and install dependencies:

```bash
npm install
```

### 2. Environment Configuration

Create a `.env` file in the root directory.

**`.env` Example:**
```env
# REQUIRED: Your Google Gemini API Key
API_KEY=your_gemini_api_key_here

# OPTIONAL: Environment configuration
NODE_ENV=development
```

### 3. Development

Start the local development server:

```bash
npm run dev
```

## 🌐 Hosting & Deployment

The application is a standard React + Vite (ESM) project and can be hosted on any modern static hosting provider.

### Vercel (Recommended)
1. Push your code to GitHub.
2. Connect your repository to [Vercel](https://vercel.com).
3. **Important:** Add `API_KEY` to the "Environment Variables" section in your Project Settings.
4. Deploy.

### Netlify
1. Create a new site from your Git provider.
2. In the build settings, set the build command to `npm run build` and the publish directory to `dist`.
3. Add your `API_KEY` in the Site Settings > Environment Variables.

## 🔑 Important Technical Details

### API Security
This application makes calls to the Google Generative AI SDK directly from the frontend. For production environments where you expect high traffic, it is recommended to proxy these requests through a backend to prevent API key exposure.

### Model Usage
The suite dynamically switches between models based on the task:
-   **Image Generation/Editing:** `gemini-2.5-flash-image` (Nano Banana)
-   **Assistant/Logic:** `gemini-2.5-flash`
-   **High-Quality Rendering:** `imagen-4.0-generate-001`

### Permissions
The app requests **Camera** permissions via `metadata.json` for live capture features. Ensure your hosting provider serves the site over HTTPS to enable browser camera access.

## 🎨 Design Philosophy
The UI follows a **Neomorphic-Glassmorphic** hybrid approach, optimized for high contrast in dark mode (Red/Black) and a clean, fresh look in light mode (Blue/Green).

---
*Built with ❤️ by the CHX Engineering Team.*
