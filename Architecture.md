# 🏗️ Architecture

Technical overview of how the Discord Bot is designed and structured.

## Table of Contents

- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Database Design](#database-design)
- [File Descriptions](#file-descriptions)
- [Git Workflow](#git-workflow)

## Project Structure

Discord-Bot/
│
├── bot.py                  # Main bot script (entry point)
├── requirements.txt        # Python dependencies
├── README.md              # Project readme
├── .env.example           # Example environment file (template)
├── .env                   # Local environment (NOT tracked by Git)
├── discord_bot.db         # SQLite database
├── pycache/           # Python cache files (NOT tracked)
└── .git/                  # Git repository files
### Key Files Explained

| File | Purpose | Tracked? |
|------|---------|----------|
| `bot.py` | Main bot script with all logic | ✅ Yes |
| `requirements.txt` | List of Python dependencies | ✅ Yes |
| `README.md` | Project documentation | ✅ Yes |
| `.env.example` | Template for `.env` file | ✅ Yes |
| `.env` | Your actual Discord token | ❌ No (in `.gitignore`) |
| `discord_bot.db` | Database with user data | ✅ Yes |
| `__pycache__/` | Python cache files | ❌ No (in `.gitignore`) |

---

## How It Works

### High-Level Flow Diagram

┌─────────────────┐
│  User types     │
│  command in     │
│  Discord chat   │
└────────┬────────┘
│
▼
┌─────────────────┐
│  Discord.py     │
│  detects event  │
└────────┬────────┘
│
▼
┌─────────────────┐
│  bot.py checks  │
│  if it's a      │
│  command        │
└────────┬────────┘
│
▼
┌─────────────────┐
│  Find matching  │
│  command        │
│  handler        │
└────────┬────────┘
│
▼
┌─────────────────┐
│  Execute        │
│  command logic  │
└────────┬────────┘
│
▼
┌─────────────────┐
│  Access/update  │
│  database if    │
│  needed         │
└────────┬────────┘
│
▼
┌─────────────────┐
│  Send response  │
│  back to user   │
│  in Discord     │
└─────────────────┘
### Detailed Process Flow

1.BOT INITIALIZATION
├── Load environment variables from .env
├── Create bot instance
├── Connect to Discord servers
└── Load event handlers
2.EVENT DETECTION
├── on_ready() - Bot connected
├── on_message() - User sends message
├── on_member_join() - User joins server
└── on_member_remove() - User leaves server
3.MESSAGE PROCESSING
├── Check if message starts with "!"
├── Extract command name
├── Extract arguments
└── Find matching handler
4.COMMAND EXECUTION
├── Verify user permissions
├── Execute command logic
├── Access/update database
└── Generate response
5.RESPONSE HANDLING
├── Send message to Discord
├── Log command usage
└── Update statistics
---

## Technology Stack

### Core Technologies

| Technology | Purpose | Version |
|------------|---------|---------|
| **Python** | Programming language | 3.8+ |
| **discord.py** | Discord API library | Latest |
| **SQLite** | Database | 3.x |
| **python-dotenv** | Environment config | Latest |
| **Git** | Version control | 2.x |

### Why These Technologies?

- **Python**: Easy to learn, great community, perfect for bots
- **discord.py**: Official Discord library for Python, well-documented
- **SQLite**: Lightweight, no setup required, perfect for small projects
- **python-dotenv**: Safely manage sensitive information (tokens)
- **Git**: Track changes, collaborate, professional workflow

---

## Database Design

### SQLite Database (`discord_bot.db`)

The database stores persistent data between bot restarts.

### Tables

#### Users Table
```sql
CREATE TABLE users (
    user_id INTEGER PRIMARY KEY,
    username TEXT NOT NULL,
    join_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_seen TIMESTAMP,
    message_count INTEGER DEFAULT 0,
    warnings INTEGER DEFAULT 0
);
```

**Example Data:**
<html>
<body>
<!--StartFragment-->
user_id | username | join_date | last_seen | message_count | warnings
-- | -- | -- | -- | -- | --
12345 | John | 2025-01-01 | 2025-01-15 | 150 | 0
67890 | Alice | 2025-01-05 | 2025-01-14 | 320 | 1

<!--EndFragment-->
</body>
</html>
#### Server Settings Table
```sql
CREATE TABLE server_settings (
    server_id INTEGER PRIMARY KEY,
    prefix TEXT DEFAULT '!',
    log_channel INTEGER,
    mod_role INTEGER
);
```

#### Command Logs Table
```sql
CREATE TABLE command_logs (
    log_id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    command TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    success BOOLEAN
);
```

### Database Operations

READ
├── Get user info: SELECT * FROM users WHERE user_id = ?
├── Get user stats: SELECT COUNT(*) FROM command_logs WHERE user_id = ?
└── Get leaderboard: SELECT username, message_count FROM users ORDER BY message_count DESC
WRITE
├── Create user: INSERT INTO users VALUES (?, ?, ...)
├── Update stats: UPDATE users SET message_count = ? WHERE user_id = ?
└── Log command: INSERT INTO command_logs VALUES (?, ?, ...)
DELETE
├── Ban user: DELETE FROM users WHERE user_id = ?
└── Clear logs: DELETE FROM command_logs WHERE timestamp < ?

---

## File Descriptions

### bot.py

The main bot script containing:
```python
# 1. Imports
import discord
from discord.ext import commands
from dotenv import load_dotenv
import os
import sqlite3

# 2. Configuration
load_dotenv()  # Load .env file
TOKEN = os.getenv('DISCORD_TOKEN')  # Get token

# 3. Bot Setup
bot = commands.Bot(command_prefix='!')

# 4. Event Handlers
@bot.event
async def on_ready():
    """Called when bot connects to Discord"""
    print(f'Logged in as {bot.user}')

@bot.event
async def on_message(message):
    """Called when any message is sent"""
    if message.author == bot.user:
        return  # Ignore own messages
    await bot.process_commands(message)

# 5. Command Handlers
@bot.command(name='ping')
async def ping(ctx):
    """Ping command"""
    await ctx.send(f'Pong! {round(bot.latency * 1000)}ms')

# 6. Bot Run
bot.run(TOKEN)
```

### requirements.txt

Lists all Python packages needed:

discord.py==2.0.0
python-dotenv==0.21.0

When you run `pip install -r requirements.txt`, it installs exactly these versions.

### .env.example

Template for environment variables:
DISCORD_TOKEN=your_token_here_replace_me
Users copy this to `.env` and add their actual token.

---

## Git Workflow

### Branch Strategy

We follow **GitHub Flow**:
main (always deployable)
├── feature/commands
├── feature/database
└── feature/documentation

### Development Process
1.Create feature branch git checkout -b feature/new-feature
2.Make changes and commit git add . git commit -m "Add new feature"
3.Push to GitHub git push origin feature/new-feature
4.Create Pull Request

.Go to GitHub
.Click "Compare & Pull Request"
.Add description


5.Review and merge

.Maintainer reviews code
.Merge into main


6.Deploy

.Pull latest from main
.Restart bot
### Commit Message Format

[TYPE] - Brief description
Detailed explanation if needed.
Example:
fix - Fixed bot crash on invalid commands
feature - Added leaderboard command
docs - Updated README with setup instructions

---

## Scalability Considerations

### Current Design

- ✅ Works for small to medium servers (< 10,000 users)
- ✅ Simple, easy to understand and modify
- ✅ SQLite suitable for this scale

### Future Improvements

If the bot grows:
---

## Scalability Considerations

### Current Design

- ✅ Works for small to medium servers (< 10,000 users)
- ✅ Simple, easy to understand and modify
- ✅ SQLite suitable for this scale

### Future Improvements

If the bot grows:

---

## Security Considerations

### Token Protection
```python
# ✅ CORRECT - Token in .env (not tracked)
DISCORD_TOKEN=abc123xyz

# ❌ WRONG - Token hardcoded in code
TOKEN = "abc123xyz"

# ❌ WRONG - Token in README
# Use token: abc123xyz
```

### Permission Checks
```python
# Verify user has permission before executing command
@bot.command()
@commands.has_role("Moderator")
async def ban(ctx, user):
    """Only mods can ban"""
    await ctx.send(f"Banned {user}")
```

### Error Handling
```python
# Gracefully handle errors
try:
    await ctx.send("Processing...")
    result = await some_operation()
except discord.Forbidden:
    await ctx.send("I don't have permission to do that")
except Exception as e:
    print(f"Error: {e}")
    await ctx.send("An error occurred")
```

---

## Performance Tips

### Optimize Database Queries
```python
# ❌ SLOW - Query in a loop
for user_id in user_list:
    user = db.query(f"SELECT * FROM users WHERE id = {user_id}")

# ✅ FAST - Single query
users = db.query("SELECT * FROM users WHERE id IN (?)", user_ids)
```

### Cache Frequently Accessed Data
```python
# Cache user data for 1 hour
@cache.cached(timeout=3600)
def get_user_stats(user_id):
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")
```

### Use Async Operations
```python
# ✅ GOOD - Non-blocking
async def get_data():
    data = await fetch_from_api()
    return data

# ❌ BAD - Blocks entire bot
def get_data():
    data = requests.get(url)  # Blocks!
    return data
```

---

## Debugging

### Enable Debug Logging
```python
import logging

logging.basicConfig(level=logging.DEBUG)
```

### Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Commands not working | Bot not online | Check `!ping` |
| Database errors | Locked database | Close other instances |
| Permission denied | Bot doesn't have role | Update bot permissions |
| Memory leak | Cache not cleared | Implement cache expiration |

---

## Version History

- **v1.0.0** (Current)
  - Core bot functionality
  - Basic commands
  - Database integration
  - Error handling

- **v1.1.0** (Planned)
  - More commands
  - Improved UI
  - Better error messages
  - Performance optimization

---

**For more information, see the [Setup Guide](Setup-Guide) or [Commands](Commands).**


