# HTMLForge

### 1. Save Locally or Deploy to GitHub Pages
- **Open directly:** Save the complete code above as `index.html` and double-click it to open in any modern browser. All 9 modules, 36 lessons, quizzes, live sandboxed preview, and local progress tracking work immediately without any server or API key.
- **Deploy on GitHub Pages:**
  1. Create a GitHub repository (e.g., `htmlforge`) and upload `index.html` to the root of the `main` branch.
  2. Go to **Repository → Settings → Pages**.
  3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` / `/ (root)`, and click **Save**.
  4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

### 2. Get and Add a Groq API Key (Optional, for AI Tutor & Progress Coach)
1. Create a free account at [console.groq.com](https://console.groq.com/) and generate an API key in **API Keys**.
2. Open **HTMLForge → Settings → Groq AI Tutor Settings**.
3. Paste your key (e.g., `gsk_...`), pick a model such as `openai/gpt-oss-120b`, click **Save Groq Settings**, and click **Test Connection**.
4. Your key is stored **only in your browser's `localStorage`** and calls `https://api.groq.com/openai/v1/chat/completions` directly from your browser.

### 3. Configure Google Sign-In (Optional)
1. In [Google Cloud Console](https://console.cloud.google.com/), open **APIs & Services → Credentials → Create Credentials → OAuth client ID**.
2. Choose **Web application**.
3. Under **Authorized JavaScript origins**, add your exact site origin (for example `https://<your-username>.github.io` or `http://localhost:8080`). Note: Google OAuth does not work on `file://` URLs.
4. Copy the generated **Client ID** (`...apps.googleusercontent.com`) and paste it into **HTMLForge → Settings → Account & Google Sign-In**.
5. Signed-in users get separate local progress per Google User ID in that browser's `localStorage` (cross-device sync requires adding a backend such as Firebase later).

### 4. Security Warning
- **Never commit** your Groq API key, Google OAuth Client Secret, or any private credentials into `index.html` or your GitHub repository. Only public OAuth Client IDs belong in frontend apps, and every learner should enter their own Groq API key in Settings.
