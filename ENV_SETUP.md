# Environment Setup Guide

## API Keys Setup

This project supports both **Gemini** and **OpenAI** APIs. Follow these steps to set up your API keys securely.

### Step 1: Create a `.env.local` file

Copy the `.env.example` file to `.env.local` in the root directory:

```bash
cp .env.example .env.local
```

### Step 2: Add Your API Keys

Edit `.env.local` and add your API keys:

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
VITE_OPENAI_API_KEY=your_openai_api_key_here
```

### Getting Your API Keys

#### Gemini API Key
1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Click "Get API Key"
3. Create a new API key
4. Copy the key to `.env.local`

#### OpenAI API Key
1. Go to [OpenAI Platform](https://platform.openai.com/api-keys)
2. Click "Create new secret key"
3. Copy the key to `.env.local`

### Important Security Notes

⚠️ **NEVER commit `.env.local` to version control!**

- `.env.local` is already in `.gitignore`
- Keep your API keys private
- Rotate keys regularly if they're exposed
- For production, use your hosting platform's secret management (Vercel, Netlify, etc.)

### Using the APIs in Code

```typescript
// Access Gemini API key
const geminiKey = import.meta.env.VITE_GEMINI_API_KEY;

// Access OpenAI API key
const openaiKey = import.meta.env.VITE_OPENAI_API_KEY;
```

### Running the Application

After setting up `.env.local`:

```bash
npm install
npm run dev
```

The environment variables will be loaded automatically!
