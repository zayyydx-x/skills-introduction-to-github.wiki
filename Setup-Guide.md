# 🛠️ Setup Guide

Complete step-by-step instructions for installing and configuring the Discord Bot.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Bot](#running-the-bot)
- [Troubleshooting](#troubleshooting)

## Prerequisites

Before starting, make sure you have:

- **Python 3.8 or higher** ([Download here](https://www.python.org/downloads/))
- **pip** (comes with Python)
- **Git** ([Download here](https://git-scm.com/))
- **Discord Account** ([Create here](https://discord.com/))
- **Discord Server** (to test the bot)
- **Discord Bot Token** (we'll create this below)

### Check Your Setup
```bash
# Check Python version
python --version

# Check pip version
pip --version

# Check Git version
git --version
```

If all three show versions, you're ready to proceed!

---

## Creating a Discord Bot Token

This is **IMPORTANT**. The bot needs a token to authenticate with Discord.

### Step 1: Go to Discord Developer Portal

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **"New Application"**
3. Enter a name: `Discord Bot` (or any name)
4. Click **"Create"**

### Step 2: Create a Bot User

1. In the left sidebar, click **"Bot"**
2. Click **"Add Bot"**
3. Under the bot's name, you'll see a **TOKEN** section
4. Click **"Copy"** to copy your token

⚠️ **IMPORTANT**: Keep this token SECRET! Never share it or commit it to Git!

### Step 3: Get Bot Invite Link

1. Click **"OAuth2"** → **"URL Generator"**
2. Under "SCOPES", select:
   - `bot`
3. Under "PERMISSIONS", select:
   - `Send Messages`
   - `Read Messages/View Channels`
   - `Manage Messages`
   - `Ban Members`
   - `Kick Members`
4. Copy the generated URL
5. Open it in a browser to invite the bot to your server

---

## Installation

### Step 1: Clone the Repository
```bash
# Open PowerShell or Terminal
# Navigate to where you want the bot
cd d:\

# Clone the repository
git clone https://github.com/yourusername/Discord-Bot.git

# Enter the directory
cd Discord-Bot
```

### Step 2: Create Virtual Environment

A virtual environment keeps the bot's dependencies separate.

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

**Linux/Mac:**
```bash
python -m venv .venv
source .venv/bin/activate
```

You should see `(.venv)` at the start of your command prompt.

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

This installs:
- `discord.py` - Discord bot library
- `python-dotenv` - Environment variable management
- Any other required packages

---

## Configuration

### Step 1: Create Environment File
```bash
# Copy the example file
cp .env.example .env

# On Windows (PowerShell)
Copy-Item .env.example .env
```

### Step 2: Edit .env File

Open `.env` in your text editor and add your Discord token:

DISCORD_TOKEN=your_token_here
Replace `your_token_here` with the token you copied earlier.

**Example:**
DISCORD_TOKEN=MzJ0NTI4NDEwMDI1MDUyMTky.Cvhz0A.8SZSZeY0jJ-M8lbXC0_V_z-vQaE
⚠️ **IMPORTANT**: 
- Do NOT commit `.env` to Git (it's in `.gitignore`)
- Do NOT share your token with anyone
- Each person running the bot needs their own token

### Step 3: Verify Configuration

Check that your `.env` file looks like:
DISCORD_TOKEN=<your actual token here>
---

## Running the Bot

### Start the Bot

Make sure you're in the project directory with the virtual environment activated:
```bash
# If not activated, activate it first:
.\.venv\Scripts\Activate.ps1  # Windows
source .venv/bin/activate      # Linux/Mac

# Run the bot
python bot.py
```

### What to Look For

When the bot starts successfully, you'll see:
Logged in as: YourBotName#1234
Bot is ready!
Connected to Discord
Listening for commands...
### Test the Bot

Go to your Discord server and type:
!ping
The bot should respond with:
Pong! 45ms
If you see this, **your bot is working!** 🎉

### Stop the Bot

Press `Ctrl+C` in your terminal to stop the bot.

---

## Troubleshooting

### "No module named 'discord'"
```bash
# Make sure virtual environment is activated
# Then reinstall dependencies
pip install -r requirements.txt
```

### "Invalid token" or "Token not found"

1. Check that `.env` file exists in the project folder
2. Check that your token is in `.env` (not commented out with #)
3. Check that you copied the full token with no extra spaces
4. Generate a new token in Discord Developer Portal

### "Bot goes offline immediately"

1. Check your token is valid
2. Check your internet connection
3. Verify bot permissions in Discord Server settings
4. Check Discord API status at [Discord Status](https://status.discord.com/)

### "Command not working"

1. Type `!ping` first - if this works, bot is online
2. Check command spelling
3. Verify you have permission to use the command
4. Check the bot has permission to send messages in that channel

### "ModuleNotFoundError"
```bash
# Make sure virtual environment is activated
# You should see (.venv) at the start of your prompt

# If not, activate it:
.\.venv\Scripts\Activate.ps1  # Windows

# Then try running again:
python bot.py
```

### Bot Permission Issues

If the bot can't perform actions:

1. Go to Discord Server → Server Settings → Roles
2. Make sure the bot role is ABOVE the user roles
3. Give the bot role the necessary permissions
4. Example permissions needed:
   - Send Messages
   - Manage Messages
   - Ban Members
   - Kick Members

---

## Advanced Configuration

### Running Bot in Background (Windows)

Create a file called `run_bot.bat`:
```batch
@echo off
cd /d D:\Discord-Bot
.venv\Scripts\python.exe bot.py
pause
```

Double-click to run the bot.

### Running Bot on Schedule

Use Task Scheduler (Windows) or cron (Linux/Mac) to run the bot automatically.

### Using Different Token Per Deployment

Create different `.env` files for different environments:
.env.dev      # Development token
.env.prod     # Production token
.env.test     # Test token
Load the appropriate one based on environment:
```python
# In bot.py
import os
from dotenv import load_dotenv

env_file = os.getenv('BOT_ENV', '.env')
load_dotenv(env_file)
```

---

## Next Steps

1. **Explore commands**: Type `!help` in Discord to see all available commands
2. **Read the [Architecture](Architecture)** to understand how the bot works
3. **Check [Commands](Commands)** for detailed command documentation
4. **Join our community** for support and updates

---

**Need more help? Check the [Home](Home) page for links to other resources.**