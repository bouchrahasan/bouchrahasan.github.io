# How to update your portfolio website

Your website: **https://bouchrahasan.github.io**

The website comes from a copy of your files that is stored on GitHub. When you change a file on your laptop, the website doesn't change until you send the new version to GitHub. That sending step is one button in VS Code, and it's explained below.

---

## Part 1: One-time setup (about 10 minutes)

You only do this once on each laptop.

### 1. Install two apps
- **VS Code**: https://code.visualstudio.com
- **Git**: https://git-scm.com/downloads
  - On a Mac, you can skip this. If VS Code asks you to install Git later, click **Install**.
  - On Windows, run the installer and click **Next** on every screen.

### 2. Sign in to GitHub inside VS Code
1. Open VS Code.
2. Click the **person icon** at the bottom of the left sidebar.
3. Choose **Sign in with GitHub to use Source Control** (or **Backup and Sync Settings**).
4. A browser opens. Sign in as **bouchrahasan** and click **Authorize**.

### 3. Download your website project into VS Code
1. In VS Code, press **Cmd + Shift + P** (Mac) or **Ctrl + Shift + P** (Windows).
2. Type **Git: Clone** and press Enter.
3. Choose **Clone from GitHub**.
4. Pick **bouchrahasan/bouchrahasan.github.io**.
5. Choose a folder to save it in, such as Documents.
6. When VS Code asks "Would you like to open the cloned repository?", click **Open**.
7. If VS Code asks "Do you trust the authors?", click **Yes, I trust**.

The setup is done. From now on, open this folder in VS Code (**File → Open Recent**) whenever you want to change the website.

---

## Part 2: Every time you change the website

### Before you start: get the latest version
Click the **🔄 sync icon** in the bottom-left corner of VS Code. This downloads any changes made from another laptop, so you don't overwrite them.

### Make your change
- **Small text change:** open `index.html`, edit it, and press **Cmd + S** (Mac) or **Ctrl + S** (Windows) to save.
- **New version of the whole page:** your new file must be named exactly `index.html`. Drag it into the project folder and choose **Replace**.

### Publish it ⭐ (this is the step people forget)
1. Click the **Source Control icon** in the left sidebar. It looks like a branch with three dots, and it shows a blue number when you have unsaved-to-GitHub changes.
2. In the message box at the top, type a short note about what you changed, such as `updated about me`.
3. Click the blue **Commit** button.

That's all. The project is set up to upload to GitHub automatically right after you commit. Your website updates in **1–2 minutes**. To see the change, refresh the site with **Cmd + Shift + R** (Mac) or **Ctrl + Shift + R** (Windows).

> 💡 **How to tell if you forgot:** if the Source Control icon on the left shows a **blue number**, you have changes that aren't on the website yet. Do step 3 above.

---

## If something goes wrong

| What you see | What to do |
|---|---|
| A popup asks "Would you like to stage all your changes and commit them directly?" | Click **Always**. |
| A popup asks to "Sync" or "Publish Branch" | Click **OK** or **Publish**. |
| The site didn't change after 5 minutes | Check that the Source Control icon has no blue number. Then refresh with Cmd/Ctrl + Shift + R. |
| An error mentions "sign in" or "authentication" | Do Part 1, step 2 again. |
| Anything else that looks scary | Don't delete anything. Take a screenshot and ask for help 🙂 |

---

### Words you might hear
- **Commit**: saving a snapshot of your changes, with a note.
- **Push / Sync**: uploading those snapshots to GitHub, which updates the website.
- **Pull**: downloading the latest version from GitHub.
- **Repo (repository)**: your project folder, as it's stored on GitHub.
