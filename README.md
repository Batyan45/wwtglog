# wwtglog

A simple command-line utility to log command output to a Telegram bot. Prefix any command with `wwtglog` to stream its output to Telegram in real-time.

## Features

- **Real-time Logging:** Sends command output to Telegram periodically (default: 30s).
- **Status Tracking:** Sends status messages at the start (🔄 Running) and end (✅ Finished / ❌ Error) of the process.
- **Smart Message Handling:** Fits output into Telegram's 4096 char limit, creates new messages when needed.
- **Smart Progress Bar Handling:** Filters `\r` characters to avoid spamming Telegram with progress bars, keeping only the latest status.
- **Terminal Emulation:** Uses PTY to capture output, preserving colors and formatting from the command.
- **No Duplicate Output:** Careful buffering ensures output is never duplicated.
- **Local + Remote:** Output is shown locally AND sent to Telegram.
- **Config File or CLI:** Set token/chat_id in `~/.wwtglog` or pass via arguments.

## Installation

1. Download the script:
```bash
curl -o wwtglog https://raw.githubusercontent.com/Batyan45/wwtglog/main/wwtglog
# OR just copy the python code into a file named 'wwtglog'
```

2. Make it executable:
```bash
chmod +x wwtglog
```

3. Move it to your path:
```bash
sudo mv wwtglog /usr/local/bin/
```

## Configuration

Create `~/.wwtglog` with your Telegram bot credentials:

```json
{
    "token": "123456789:ABCdefGHIjklMNOpqrsTUVwxyz",
    "chat_id": "987654321",
    "interval": 30
}
```

**Get your token:** Message [@BotFather](https://t.me/BotFather) on Telegram.

**Get your chat_id:** Message [@userinfobot](https://t.me/userinfobot) on Telegram.

## Usage

### Basic Usage

```bash
wwtglog -- echo "Hello World"
```

### Long-running Commands

```bash
wwtglog -- ./build.sh
wwtglog -- python train_model.py
```

### Custom Interval

Send updates every 10 seconds:
```bash
wwtglog -i 10 -- make build
```

### Override Config via CLI

```bash
wwtglog -t BOT_TOKEN -c CHAT_ID -- command
```

### All Options

```
wwtglog [OPTIONS] -- command [args...]

Options:
  -t, --token TOKEN      Telegram bot token
  -c, --chat-id ID       Chat/User ID for messages
  -i, --interval SEC     Send interval (default: 30)
  -h, --help             Show help
```

## Telegram Messages

### Initial Status Message

Sent at the start of execution:
```
🔄 Running

📌 `make build`
🖥 `my-server`
🕐 Started: `2024-01-15 14:30:00`
🔢 PID: `12345`
```

### Output Messages

Command output in code blocks:
```
[building...]
Compiling main.c
Linking...
```

### Final Message

```
✅ Process completed

📌 `make build`
📊 Exit code: `0`
⏱ Duration: `45s`
```

## Requirements

- Python 3.6+
- No external dependencies (uses only stdlib)
- Telegram bot with valid token
