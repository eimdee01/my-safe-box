# My Safe Box

A private, PIN-protected vault built as a **Telegram Mini App**.

Store your personal photos, videos, and documents in your own isolated folder, accessible only with your Telegram account and your personal PIN. No separate app to install.

![Status](https://img.shields.io/badge/status-active-success)
![License](https://img.shields.io/badge/license-MIT-blue)
![Built with](https://img.shields.io/badge/built%20with-JavaScript%20%2B%20Supabase-purple)
## Screenshots

## Screenshots

| Lock Screen | Attempts Remaining | Recovery Code |
| :---: | :---: | :---: |
| <img src="screenshots/01-lockscreen.png" width="220"> | <img src="screenshots/02-lockscreen.png" width="220"> | <img src="screenshots/pin-reset-screen.png" width="220"> |

| Dashboard Tabs | Change PIN | Uploaded Files |
| :---: | :---: | :---: |
| <img src="screenshots/dashboardtabs.png" width="220"> | <img src="screenshots/change-pin-screen.png" width="220"> | <img src="screenshots/uploaded-files.png" width="220"> |  
</p>

## Features

- **Private vault per user** - Files are isolated by Telegram user ID
- **PIN protection** - Create your own 4-6 digit PIN on first use
- **Photo, video & document support** - Upload and preview your files in a clean gallery
- **Download & delete** - Full control over your files at any time
- **Mobile-first** - Designed to run smoothly inside Telegram on any phone
- **Free to self-host** - Deploy your own copy with GitHub, Vercel, and Supabase free tiers

## Tech Stack

- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Platform:** Telegram WebApp API
- **Backend / Storage:** Supabase (Storage + Database)
- **Hosting:** Vercel

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/eimdee01/my-safe-box.git
```

### 2. Set up Supabase
1. Create a project at [supabase.com](https://supabase.com)
2. Create a Storage bucket named `My Safe Box`
3. In the SQL Editor, run:
```sql
create table user_pins (
  telegram_id text primary key,
  username text,
  pin text
);
```

### 3. Configure
In `index.html`, replace the placeholders with your own values:
```js
const SUPABASE_URL = "https://your-project.supabase.co";
const SUPABASE_KEY = "your-anon-public-key";
```

### 4. Deploy
Deploy the repo to Vercel, then add the live URL as your Mini App / Menu Button URL in [@BotFather](https://t.me/BotFather).

## Security Notes

This is an early-stage open-source project and is actively being improved. Planned security upgrades include Row Level Security policies, hashed PINs, and encrypted uploads. Do not store highly sensitive documents until you have reviewed and secured your own deployment.

## Roadmap

- [ ] Row Level Security for per-user file access
- [ ] Hashed PIN storage
- [ ] Encrypted uploads
- [ ] Better video and PDF previews
- [ ] Search and folders
- [ ] Refactor into a multi-file codebase

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to fork the project and submit a pull request.

## License

MIT License - free to use, modify, and self-host.

---

Built and maintained by [@eimdee01](https://github.com/eimdee01)
