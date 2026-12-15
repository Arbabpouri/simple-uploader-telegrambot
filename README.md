🌐 **English** · [فارسی](README.fa.md)

# Telegram Uploader Bot

A lightweight Telegram media uploader bot built with Python and Telethon. Post media to a designated storage channel to generate unique deep links, enforce channel membership before download, and auto-delete delivered files after a configurable delay.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-MTProto-2CA5E0?logo=telegram&logoColor=white)

## Features

- **Automatic Link Generation**: Posting any message in the configured `PostChannel` automatically creates a unique `t.me/<UserNameBot>?start=Vid19KoSi<message_id>` deep link and notifies creators and admins.
- **Auto-Deleting Media Delivery**: Sends requested media to users and automatically deletes the delivered message after `SleepForDelPost` seconds (default: `8` seconds).
- **In-Memory Caching**: Caches forwarded posts in memory (`AllPost`) and falls back to `PostChannel` when not yet cached.
- **Forced Channel Join**: Optionally requires users to join one or more Telegram channels before receiving files, with an inline join-verification button.
- **Role-Based Admin Panel (`/panel`)**:
  - **Creators**: View member count, broadcast messages (`Video`, `Voice`, `Text`, etc.) to all users, reload config/clear cache (`ReStart`), add/remove/list forced-join channels, and add/remove/list admins.
  - **Admins**: View member count and close the panel.
- **Group Auto-Leave**: Automatically leaves any group chat the bot is added to.
- **File Logging**: Records runtime logs to `log.txt`.

![Admin Panel](./readme/admin_panel.png)

## Tech Stack

- **Language**: Python 3
- **Telegram Library**: [Telethon](https://github.com/LonamiWebs/Telethon)
- **Storage**: Local JSON (`Database/Config.json`)

## Project Structure

```text
simple-uploader-telegrambot/
├── Database/
│   ├── Config.json       # Stores admins, channels, users, posts, and PostChannel
│   └── Database.py       # JSON persistence helper class
├── readme/
│   └── admin_panel.png   # Admin panel screenshot
├── log.txt               # Runtime log file
├── main.py               # Bot entrypoint, handlers, and configuration
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.x
- A Telegram Bot Token from [@BotFather](https://t.me/BotFather)
- Telegram `ApiID` and `ApiHash` from [my.telegram.org](https://my.telegram.org)

### Installation

```bash
git clone https://github.com/Arbabpouri/simple-uploader-telegrambot.git
cd simple-uploader-telegrambot
pip install telethon
```

## Configuration

### 1. Bot Credentials & Settings (`main.py`)

Edit lines 12–18 of `main.py`:

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `UserNameBot` | Bot username without `@` | `'MohamamdMahdiArbabpouri'` |
| `Creator` | List of creator numeric Telegram user IDs | `[2056493966]` |
| `ApiID` | Telegram API ID | `123456789` |
| `ApiHash` | Telegram API Hash | `''` |
| `Token` | Bot token from `@BotFather` | `''` |
| `SleepForDelPost` | Seconds before delivered media is auto-deleted | `8` |

### 2. Database & Source Channel (`Database/Config.json`)

| Key | Description |
| :--- | :--- |
| `PostChannel` | Numeric ID of the channel monitored for new uploads (e.g. `-1001820187992`) |
| `Admins` | List of admin user IDs |
| `ChannelsID` | List of forced-join channel IDs |
| `ChannelsLink` | List of forced-join channel invite links |
| `Users` | List of user IDs who have interacted with the bot |
| `Post` | List of active post deep-link codes (`Vid19KoSi<id>`) |

> **Note:** Make sure the bot is added as an administrator in `PostChannel` (and in any forced-join channels so it can check membership and fetch invite links).

## Usage

Run the bot:

```bash
python main.py
```

### Bot Commands & Workflow

- `/panel` — Opens the inline admin panel in private chat (available to `Creator` and `Admins`).
- `/start Vid19KoSi<id>` — Deep link generated for each upload; verifies forced-join channels and delivers the media.
- `/cancel` — Cancels an active multi-step action inside the admin panel (e.g., broadcasting, adding a channel, or adding/removing an admin).

> **Note:** Use of this bot must comply with Telegram's Terms of Service and applicable intellectual property laws.
