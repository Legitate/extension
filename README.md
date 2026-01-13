# YouTube to Infographic Generator (NotebookLM)

This project is a Chrome Extension with a Python backend server.
It allows users to generate infographics from YouTube videos using NotebookLM.

The extension works directly on YouTube video pages and shows an in-page UI.

--------------------------------------------------
REQUIREMENTS
--------------------------------------------------

1. Software
- Google Chrome (latest version)
- Python 3.9 or higher
- pip (Python package manager)
- pip requests

2. Accounts
- Google account
- Access to NotebookLM (logged in)


--------------------------------------------------
STEP 1: RUN THE BACKEND SERVER
--------------------------------------------------

The backend server must be running before using the extension.

Open a terminal in the project folder and run:

python server.py

If the server starts successfully, you will see a message like:
Server running on http://localhost:8000

If the server is not running, the extension will show an error.

--------------------------------------------------
STEP 2: INSTALL THE CHROME EXTENSION
--------------------------------------------------

1. Open Google Chrome
2. Go to chrome://extensions
3. Enable Developer Mode (top-right corner)
4. Click "Load unpacked"
5. Select the chrome-extension folder

The extension is now installed.

--------------------------------------------------
STEP 3: USING THE EXTENSION
--------------------------------------------------

1. Open YouTube
2. Open any YouTube video
   (Do NOT stay on the YouTube home page)
3. An in-page panel will appear with:
   "Generate Infographic"

If this is your first time, you will be asked to connect NotebookLM.

--------------------------------------------------
STEP 4: GET COOKIE AND AT TOKEN (ONE-TIME SETUP)
--------------------------------------------------

These are required to connect to NotebookLM.

Important:
- Cookies and tokens cannot be auto-collected
- This is required due to Chrome security rules
- You can update them anytime if they expire

--------------------------------------------------
A. LOGIN TO NOTEBOOKLM
--------------------------------------------------

1. Open https://notebooklm.google.com
2. Login with your Google account

--------------------------------------------------
B. OPEN DEVELOPER TOOLS
--------------------------------------------------

1. Press F12 or right-click and choose Inspect
2. Go to the Network tab
3. Enable "Preserve log"

--------------------------------------------------
C. GET THE COOKIE
--------------------------------------------------

1. Perform any action in NotebookLM (open a notebook)
2. Click any request in the Network tab
3. In Request Headers, find:

cookie:

4. Copy the full cookie value
5. Paste it into the Cookie field in the extension UI

--------------------------------------------------
D. GET THE AT TOKEN
--------------------------------------------------

1. In the Network tab, search for:
   batchexecute
2. Click the request
3. In the Request Payload, find:

at=XXXXXXXX

4. Copy the value after "at="
5. Paste it into the AT Token field in the extension UI

--------------------------------------------------
SAVE CREDENTIALS
--------------------------------------------------

Click "Save & Continue".

Credentials are stored locally in your browser.

--------------------------------------------------
GENERATING AN INFOGRAPHIC
--------------------------------------------------

1. Open a YouTube video
2. Click "Generate Infographic"
3. Status messages will appear:
   - Creating notebook
   - Adding source
   - Generating infographic
4. After completion:
   - Image preview is shown
   - "Open Infographic" link is available
   - "Generate Again" option is available

--------------------------------------------------
TOKEN EXPIRY HANDLING
--------------------------------------------------

If the session expires:
- You will see a message asking to re-enter credentials
- Paste the Cookie and AT Token again
- No code changes are required

--------------------------------------------------
COMMON ERRORS AND FIXES
--------------------------------------------------

1. Server not running
Message:
"Backend server is not running"

Fix:
Run python server.py

2. YouTube home page
Message:
"Please open a video to generate an infographic"

Fix:
Open a YouTube video

3. Invalid or expired token
Message:
"Authentication failed"

Fix:
Re-enter Cookie and AT Token

--------------------------------------------------
SECURITY NOTES
--------------------------------------------------

- Cookies and tokens are never auto-extracted
- Stored only locally in Chrome
- Not logged or shared
- Can be cleared anytime
