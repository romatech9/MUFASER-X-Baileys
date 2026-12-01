# MUFASER-X WhatsApp Bot

> WhatsApp Multi-Device Bot powered by [@whiskeysockets/baileys](https://github.com/WhiskeySockets/Baileys)  
> Developer: **ROMA-TECH**

---

## Quick Start

### 1. Install dependencies

```bash
cd whatsapp-bot
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
PORT=3000
OWNER_NUMBER=256712345678      # Your number in international format (no + or spaces)
SESSION_ID=                    # Leave blank for first run; fill in after pairing
```

### 3. Start the bot

```bash
npm start
```

### 4. Pair your phone

Open `http://localhost:3000/pair` in your browser.

1. Enter your phone number (international format, e.g. `256712345678`).
2. Click **Get Code** – an 8-digit code appears.
3. Open WhatsApp → **Settings → Linked Devices → Link with phone number**.
4. Enter the 8-digit code.
5. The page will automatically show **Connected ✅**.

After pairing, the bot will:
- Print the `SESSION_ID` to the console.
- Send the `SESSION_ID` to your `OWNER_NUMBER` via WhatsApp (once only).

---

## Deploy to Katabump / Railway / Render

Set these environment variables in your hosting dashboard:

| Variable       | Required | Description                                      |
|----------------|----------|--------------------------------------------------|
| `PORT`         | Yes      | Port to run Express on (default: 3000)           |
| `OWNER_NUMBER` | Yes      | WhatsApp number to receive the Session ID        |
| `SESSION_ID`   | Yes*     | Base64 session string (copy from console output) |

> *`SESSION_ID` is required for automated deployments. Run locally first to get it.

The bot will decode `SESSION_ID`, restore `./session/creds.json`, and connect automatically.

---

## Commands

| Command | Description          |
|---------|----------------------|
| `.menu` | Show the bot menu    |
| `.ping` | Check if bot is live |

### Adding new commands

Create a file in `commands/`:

```js
// commands/hello.js
module.exports = {
  name: 'hello',
  description: 'Say hello',
  async execute(sock, msg, jid, args, sender) {
    await sock.sendMessage(jid, { text: `Hello, ${sender.name}!` }, { quoted: msg });
  },
};
```

The command is loaded automatically on next start – no other changes needed.

---

## Project Structure

```
whatsapp-bot/
├── index.js           Main entry – Express server + startup
├── connection.js      Baileys socket, message routing, session handling
├── config.js          All settings from .env
├── commands/
│   ├── menu.js        .menu command
│   └── ping.js        .ping command
├── lib/
│   └── sessionHelper.js  Base64 encode/decode helpers
├── utils/
│   └── index.js       RAM, CPU, uptime, platform helpers
├── public/
│   └── index.html     Pairing web page
├── session/           Auto-created; stores Baileys credentials
├── .env.example       Template env file
└── package.json
```

---

## Notes

- The bot **never crashes** due to network loss – it reconnects automatically after 5 s.
- The bot **does not reconnect** after an intentional logout (session is cleared instead).
- The Session ID is sent to the owner **exactly once** after a fresh pairing.
- All logs use `console.log` / `console.error`; Baileys internal logs are silenced.
