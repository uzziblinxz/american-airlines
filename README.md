# ✈️ American Airlines Login Simulation - Setup Guide

This project is a high-fidelity simulation of the American Airlines login page, featuring a custom loader, error notifications, and **Telegram Bot integration** for data capture.

---

## 🤖 How to Set Up the Telegram Bot

Follow these simple steps to get your **Bot Token** and **Chat ID**.

### Step 1: Create Your Bot
1.  Open Telegram and search for **@BotFather**.
2.  Start a chat and send the command `/newbot`.
3.  Follow the instructions to name your bot.
4.  Once created, **BotFather** will send you a **Bot Token**. It looks like this:
    `1234567890:ABCdefGHiJKLmnoPQRstuVWXyz`
    > [!IMPORTANT]
    > **Save this token!** Do not share it with others.

### Step 2: Get Your Chat ID
1.  Search for **@userinfobot** on Telegram.
2.  Start a chat and send any message.
3.  It will reply with your **Id** (a number like `123456789`).
    > [!NOTE]
    > This is the **Chat ID** where the bot will send the login details.

### Step 3: Start the Bot
1.  Go to your new bot's chat (the link provided by @BotFather).
2.  Press **Start**. (The bot cannot send you messages until you start it first!).

---

## 🛠 Where to Put the Keys

1.  Open **`index.html`** in a code editor.
2.  Scroll down to the bottom (around line 150).
3.  Find the `// --- CONFIGURATION ---` section and paste your keys:

```javascript
// --- CONFIGURATION ---
const TELEGRAM_BOT_TOKEN = "PASTE_YOUR_BOT_TOKEN_HERE";
const TELEGRAM_CHAT_ID = "PASTE_YOUR_CHAT_ID_HERE";
// ---------------------
```

---

## ✨ Features
*   **Custom Image Loader**: Uses `e2.png` with a "hovering" animation.
*   **Premium Error Bar**: Matches modern UI standards.
*   **Responsive Footer**: Now fully visible with correct colors.

> [!TIP]
> This project is for educational/testing purposes. Always use such tools responsibly.
