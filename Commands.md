# 🎮 Available Commands

This page documents all available commands in the Discord Bot. Commands are prefixed with `!` by default.

## Table of Contents

- [General Commands](#general-commands)
- [User Commands](#user-commands)
- [Admin Commands](#admin-commands)
- [Command Format](#command-format)

## General Commands

### !ping

| Attribute | Value |
|-----------|-------|
| **Description** | Check if the bot is online and responsive |
| **Usage** | `!ping` |
| **Response** | `Pong! {latency}ms` |
| **Permissions** | None (everyone can use) |
| **Example** | User types: `!ping` → Bot responds: `Pong! 45ms` |

**Use Case**: Quick check to see if the bot is working properly.

---

### !help

| Attribute | Value |
|-----------|-------|
| **Description** | Display all available commands |
| **Usage** | `!help` or `!help [command]` |
| **Response** | List of all commands or detailed info about one command |
| **Permissions** | None (everyone can use) |
| **Example** | User types: `!help` → Bot lists all commands |

**Use Case**: When users want to see what the bot can do.

---

### !info

| Attribute | Value |
|-----------|-------|
| **Description** | Show bot information and statistics |
| **Usage** | `!info` |
| **Response** | Bot version, uptime, server count |
| **Permissions** | None (everyone can use) |
| **Example** | User types: `!info` → Bot displays version and stats |

**Use Case**: Check bot version and how long it's been running.

---

## User Commands

### !profile

| Attribute | Value |
|-----------|-------|
| **Description** | View your Discord profile information tracked by the bot |
| **Usage** | `!profile` or `!profile @user` |
| **Response** | User's profile card with stats |
| **Permissions** | None (everyone can use) |
| **Example** | User types: `!profile` → Shows their profile |

**Use Case**: Check your tracked statistics and information.

---

### !stats

| Attribute | Value |
|-----------|-------|
| **Description** | View your activity statistics |
| **Usage** | `!stats` or `!stats @user` |
| **Response** | Bar chart or text showing user statistics |
| **Permissions** | None (everyone can use) |
| **Example** | User types: `!stats` → Shows activity statistics |

**Use Case**: See how active you've been on the server.

---

### !leaderboard

| Attribute | Value |
|-----------|-------|
| **Description** | View top active users on the server |
| **Usage** | `!leaderboard [limit]` |
| **Response** | Top 10 users (or specified number) ranked by activity |
| **Permissions** | None (everyone can use) |
| **Example** | User types: `!leaderboard 5` → Shows top 5 users |

**Use Case**: See who's most active in the server.

---

## Admin Commands

### !ban

| Attribute | Value |
|-----------|-------|
| **Description** | Ban a user from the server |
| **Usage** | `!ban @user [reason]` |
| **Response** | Confirmation of ban |
| **Permissions** | Administrator |
| **Example** | `!ban @spammer Spam behavior` |

**Use Case**: Remove rule-breaking users from the server.

---

### !kick

| Attribute | Value |
|-----------|-------|
| **Description** | Kick a user from the server (they can rejoin) |
| **Usage** | `!kick @user [reason]` |
| **Response** | Confirmation of kick |
| **Permissions** | Administrator |
| **Example** | `!kick @user Repeated warnings` |

**Use Case**: Remove a user temporarily.

---

### !warn

| Attribute | Value |
|-----------|-------|
| **Description** | Give a user a warning |
| **Usage** | `!warn @user [reason]` |
| **Response** | Confirmation of warning (user notified) |
| **Permissions** | Moderator or Administrator |
| **Example** | `!warn @user Inappropriate language` |

**Use Case**: Issue warnings before taking action.

---

## Command Format

### Basic Structure
!command [argument1] [argument2] [optional_argument]

### Rules

- Commands are **case-insensitive** (you can type `!PING` or `!ping`)
- Arguments in `[brackets]` are required
- Arguments in `(parentheses)` are optional
- Use `@mention` to target specific users
- Quote text with spaces: `!warn @user "This is a reason"`

### Examples
!ping                          # No arguments
!profile                       # No arguments
!profile @username             # With user mention
!warn @user Breaking rules     # With reason
!leaderboard 10                # With number argument
---

## Command Permissions

| Level | Can Use | Description |
|-------|---------|-------------|
| **Everyone** | All users | Public commands (ping, help, info, profile, stats) |
| **Moderator** | Moderators+ | Warn, mute, timeout |
| **Administrator** | Admins only | Ban, kick, configure bot |
| **Owner** | Bot owner only | Shutdown, reload, update settings |

---

## Troubleshooting Commands

### Command not working?

**Try these steps:**

1. **Check the prefix**: Make sure you're using `!` at the start
2. **Check permissions**: Some commands require special roles
3. **Check syntax**: Make sure you're using the right format
4. **Use !help**: Type `!help [command]` for command help
5. **Check bot status**: Type `!ping` to verify bot is online

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "Command not found" | Bot doesn't recognize command | Check spelling and prefix |
| "You don't have permission" | Insufficient permissions | Ask an admin to give you the role |
| "Bot not responding" | Bot is offline | Wait and try again |
| "Invalid user mention" | User not found | Check the username spelling |

---

## Future Commands

These commands are planned for future releases:

- `!remind` - Set reminders
- `!poll` - Create polls
- `!weather` - Get weather info
- `!joke` - Tell a random joke
- `!music` - Music player commands

---

**For more help, see the [Setup Guide](Setup-Guide) or check the [Architecture](Architecture) page.**
