# Welcome to Novel Translation Tool (NCA for short)!

This guide is prepared step-by-step from scratch so that even someone who has never used the application and has never dealt with terms like "API" or "token" can easily follow it. The user interface of the application has been completely revamped in recent versions, so forget the old wiki — every step below is based on the latest version.

---

## 1. What is NCA and What Does It Do?

NCA takes the raw text of a novel in a foreign language (English, Chinese, Korean, etc.) and:

1. Splits it into chapters defined by you,
2. Translates it into your target language using **Artificial Intelligence** (Google Gemini, OpenAI-compatible models) or **traditional translation services** (DeepL, Yandex Translate, Google Translate),
3. Ensures that names and terms are translated **consistently** throughout the novel,
4. Combines all chapters and delivers them to you as an **E-Book (EPUB)** or plain text (TXT) that you can read on your phone/tablet.

**Important Note:** In older versions, NCA could also automatically download novels from the internet. This feature has been removed — now you provide the raw text yourself (for example, by downloading it with a browser extension or copying it directly) and paste it into the program, and NCA does the chapter splitting for you. We explain how to do this in Section 5 below.

---

## 2. Installation and Launching the Program

For most users, the easiest way is to download the pre-packaged release:

- **Portable ZIP:** Download and extract it to a folder, then double-click `CeviriUygulamasi.exe` inside the folder to run it directly. No installation required.
- **MSI Installer File:** Double-click and install like a standard Windows program, then open it from the Start menu.

You can download both from: **https://github.com/utkucanc/yznvltranslate/releases/latest**

> For those who want to run from source code (using Python): You can install Python 3.13, run `pip install -r requirements.txt` in the project folder, and then run `python main_window.py`. Most users will not need this.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/1.png?raw=true)

When the program opens for the first time, it displays a short loading screen; this means the program is preparing in the background, not freezing.
### Running from Source Code (Optional — for developers)

If you'd rather run the app directly from source instead of using the pre-built ZIP/MSI (for example, to always have the latest code, or to modify something yourself), you'll need [[Git](https://git-scm.com/downloads)](https://git-scm.com/downloads) and [[Python 3.13](https://www.python.org/downloads/)](https://www.python.org/downloads/) installed first. When installing Python, make sure to check the **"Add Python to PATH"** box on the first setup screen — otherwise the commands below won't work.

1. **Clone the repository** — open a terminal (Command Prompt / PowerShell / Terminal) anywhere you'd like the project folder to be created, and run:
   ```bash
   git clone https://github.com/utkucanc/yznvltranslate.git
   ```
   This downloads the full project into a new `yznvltranslate` folder.

2. **Move into the project folder:**
   ```bash
   cd yznvltranslate
   ```

3. **Install the required libraries:**
   ```bash
   pip install -r requirements.txt
   ```
   This reads the `requirements.txt` file and automatically downloads everything the app needs. It can take a minute or two the first time — just wait for it to finish.

4. **Launch the app:**
   ```bash
   python main_window.py
   ```
```bash
   or use start.bat
   ```

   A black terminal window will stay open in the background while the app runs — this is normal (see Section 14 for details) and can be minimized, just don't close it.

> Tip: The next time you want to run the app, you don't need to `git clone` or `pip install` again — just open a terminal in the `yznvltranslate` folder and run `python main_window.py`. Re-run `pip install -r requirements.txt` only if you pull new updates and the app complains about a missing dependency, and use `git pull` inside the folder to update to the latest version from GitHub.

---

## 3. Getting to Know the Interface (What is Where?)

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/2.png?raw=true)

- **Dashboard:** The home page that greets you upon launch. Here you can see a summary of all your projects, recent activities, and a daily request/translation statistics graph.
- **Left Menu (Sidebar):** Where you switch between Dashboard, Projects, Terminology, and Text Editor pages. In older versions, Terminology and Text Editor opened in separate windows; now they open as pages **inside** the main screen just like Dashboard — no window clutter.
- **Project Page and Right Detail Panel:** When you click on a project, you see the chapter/file list of that project in the center, and buttons for project operations (start translation, save EPUB, etc.) on the right panel.
- **Top Menus:** General operations such as changing themes, AI/API connection settings, and application settings are done from here.

---

## 4. Starting a New Novel (New Project)

1. Click the **"New Project"** button on the project list page.
2. **Project Name:** Type the name of the novel you will translate (e.g. `Lord_of_the_Rings`), taking care not to leave spaces. **(Required.)**
3. Other fields presented to you (API Key selection, Prompt selection, MCP source, etc.) are optional, you can leave them blank — we explain how to fill these in the following sections. The program will warn you about these missing settings, but it will not prevent you from creating a project.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/3.png?raw=true)

---

## 5. Adding Novel Text to the Project (Paste & Split)

NCA no longer automatically downloads from the internet; you provide the raw text to the program yourself. Steps:

1. Copy the raw text of the novel you are going to translate (in its original foreign language) from somewhere — a source website, a document, doesn't matter.
2. Open the **"Add / Split Chapter"** (Split) feature on the project page and select the file of your copied text from here.
3. For the program to understand where chapters start and end, you need to specify a **delimiter** (e.g. a fixed phrase placed before every chapter title or the word "Chapter"). You can customize this delimiter to your preference via **Settings**; the default delimiter is **## Chapter - {num} ##** ({num} represents the chapter number. It will be automatically detected).
4. When you click the **"Split"** button, the program automatically splits the long text you pasted into separate chapter files, and they begin appearing individually in your project list.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/4.png?raw=true)

> Tip: You don't have to paste the entire novel at once — you can copy and paste a few chapters, start the translation, and repeat the same process as new chapters arrive.

---

## 6. Connecting AI to the Program (API Key)

The program's default translation engine is Google's "Gemini" AI. To use it, you need to get a free API key.

1. Click **"MCP Server Settings"** from the top menu.
2. Go to `aistudio.google.com` in your browser and sign in with your Google/Gmail account.
3. Create and copy your key by clicking "Get API Key" → "Create API Key".
4. Add this key to the **"API Key Editor"** screen in NCA by giving it a name (enter any name you want in the NAME section, and paste your copied key in the KEY section).

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/5.png?raw=true)

> Note: Google has a free usage tier limit. If you receive a "Quota Exceeded" (429) warning, the program waits a short while and continues — it is not a crash. If you get and add keys from multiple Gmail accounts, the program automatically switches to another key when one gets exhausted and continues without waiting.

### Alternative: Classic Translation Services

Instead of (or alongside) AI, you can also use **DeepL**, **Yandex Translate**, or **Google Translate**. You can enable these services from the relevant settings screen in the top menu and enter proxy (HTTP/HTTPS/SOCKS) information if necessary. These services are generally faster, but do not provide translations as "natural" as AI; you can choose according to your speed/quality preference.

---

## 7. What is Prompt Generator?

An instruction text telling the AI how to behave while translating is called a "prompt". You don't have to write it yourself:

1. Click the **"Prompt Generator"** button on the project page.
2. Enter how many chapters to read in the "Chapter sampling count" box (default 2 is sufficient — more uses unnecessary tokens/quota).
3. Click the **"Generate Prompt"** button; the program presents you with 3 different options (Literal, Natural, Balanced).
4. Select the one you like and click the **"Save and Use Selected"** button.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/6.png?raw=true)
![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/6-1.png?raw=true)

---

## 8. Preventing Name Inconsistencies: Terminology System

AI can sometimes translate the same character or location name differently from chapter to chapter (e.g. "Sword City" might be translated differently across chapters). The way to prevent this:

1. Open the **Terminology** page from the left menu — this is your novel's "personal dictionary".
2. You don't need to add terms manually one by one: Click the **"Extract Terminology with AI"** button and specify which chapter range to scan, and the AI will find important names and terms in those chapters and add them to the dictionary itself.
3. When translation starts, the program automatically checks this dictionary and translates saved terms the same way every time.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/7.png?raw=true)

> Note: The terminology extraction process consumes from your AI usage limit, be careful not to use it too frequently.

---

## 9. Starting the Translation

1. Click the **"Start Translation"** button on the project page.
2. The bottom progress bar starts filling up, and the status text next to chapters changes to "Translating...".
3. The program splits long texts into small chunks internally, reducing the chance of the AI hallucinating or skipping text.
4. When "Completed" appears next to a chapter, that chapter has been translated.

**For faster translation from Project Settings:**
- **Async Translation (Thread count):** Translates multiple chapters simultaneously. For example, you can set it up to 2 for models like `gemini-2.5`, and up to 10 for lighter models (e.g. `gemma`-based).
- **Batch Translation (Batch Mode):** Combines and translates multiple chapters in a single request, allowing you to use your daily request limit more efficiently.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/8.png?raw=true)

---

## 10. Automatic Quality Control

When translation finishes, the program automatically checks the files:

- It checks whether the translated text remains **too similar** to the source text (i.e. looking as if it wasn't translated at all).
- It verifies whether the text is actually translated into the target language using automatic language detection.
- It flags files containing significantly fewer lines than expected (i.e. potentially incomplete).

Files that appear problematic are marked with a distinct badge in the list, so you can immediately see which files need to be reviewed without reading thousands of chapters one by one.
![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/8-1.png?raw=true)

---

## 11. Fixing Minor Errors (Text Editor)

If you spot a typo in a translated file, double-click on that file in the list. You can fix the error and save it using a simple built-in text editor — no need to open a separate program.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/9.png?raw=true)

**Quickly Jump to a Chapter:** Even if there are thousands of chapters in the list, you can jump to that line instantly and see it highlighted by typing the chapter number into the top search/jump box — no need to filter the list.

---

## 12. Finishing the Book: Exporting EPUB/TXT

1. Select the chapters whose status is "Completed" from the list.
2. Click the **"Save as EPUB"** (or TXT) button on the right panel.
3. The program combines your selected chapters into a single file. The file name is automatically given as `[ProjectName]-[FirstChapter]-[LastChapter].epub` (e.g. `TestProject-1-500.epub`), so you can tell which chapters are included from the file name.
4. You can locate the generated file above the project list and right-click to open its folder.

![alt](https://github.com/utkucanc/yznvltranslate/blob/main/wikiimg/10.png?raw=true)

---

## 13. Other Useful Details

- **Deleting Files:** When you right-click a file in the list to delete it, the program displays a confirmation dialog, eliminating the risk of accidental deletion.
- **Legacy Projects:** When you open a project created in a previous version, the program automatically migrates it in the background; the project continues to work seamlessly without you needing to do anything.
- **Theme:** You can toggle between dark and light themes from the top menu.

---

## 14. Simple Issues That Look Scary

**"429 Quota Exceeded" warning pops up, is the program broken?**
No. This is Google saying "you asked me too many questions today, slow down a bit". The program understands this, waits a few minutes, and resumes automatically. If you add multiple API keys, this waiting period virtually never occurs.

**Application seems like it's "Not Responding"?**
A heavy background process (such as splitting a long text or translating many chapters at once) might be ongoing. Do not close the program, wait a few minutes; the screen returns to normal once the task finishes.

**For users running via Python:** The text scrolling in the black terminal screen is not an error, it is a normal log kept by the program saying "I did this, saved that"; you can leave it in the background without closing.
