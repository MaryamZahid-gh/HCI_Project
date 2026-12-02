# Haven — A Safety Companion for Women, at Home and Beyond
**CS3014 Applied Human Computer Science — Phase 4 Working Application**  
**National University of Computer and Emerging Sciences**  
**Submitted to:** Prof. Hannan Farooq

---

## 👥 Group Members & Contributions

| Sr. | Roll Number | Name | Section | Contributions |
|-----|-------------|------|---------|---------------|
| 1 | 24F-0658 | **Maryam Zahid** | 5F | Built the full working application — front end (`index.html`, `css/styles.css`, `js/state.js`, `js/screens.js`, `js/app.js`), Python + SQLite backend (`server.py`, `.env.example`, `.gitignore`), `run_app.bat`, and `README.md`; plus Figma Design System & screens S-01 to S-07. |
| 2 | 24F-0721 | **Arfa Rashid** | 5F | Figma hi-fi screens (S-08 to S-13), A/B versions, Figma vs app comparison, and prototype flow T3. |
| 3 | 24F-0561 | **Zainab Khurram** | 5F | Figma hi-fi screens (S-14 to S-19), app-wide states, demo video, and prototype flow T2. |

---

## 🚀 How to Install and Run

Haven uses a **zero-dependency Python 3 + SQLite backend** (`server.py`) paired with an **HTML5 / CSS3 / ES6 JavaScript front end** matching the Android `360 × 800` frame.

### Prerequisites
- **Python 3.10+** (verified with Python `3.11.9`, using built-in `http.server` and `sqlite3` — no `pip install` needed).
- Any modern web browser (Chrome, Edge, or Firefox).

### Option 1: One-Click Launcher (Windows)
1. Double-click `run_app.bat`.
2. This starts `python server.py` on `http://127.0.0.1:8000` (creating and seeding `haven.db` automatically) and opens the app in your browser.

### Option 2: Terminal / Cross-Platform
```bash
# 1. Clone the repository and enter the project folder
cd HCI_Project

# 2. (Optional) Copy .env.example to .env to customize port/DB path/secret
# HAVEN_PORT=8000
# HAVEN_DB_PATH=haven.db
# HAVEN_SECRET=your-local-secret

# 3. Start the backend + static app server
python server.py
```
Then open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. The evaluator toolbar badge will display **`SQLite Backend Connected`**.

---

## 🔑 Test Logins & Gestures (Demo Guide)

| Credential / Gesture | Value | What It Does |
|----------------------|-------|--------------|
| **Demo Account Phone** | `03000000000` | Pre-seeded demo user in SQLite (`users` table); you can also sign up a new phone + PIN under **Settings → Alert account**. |
| **Default PIN** | `1234` | Verified via `POST /api/auth/login` against PBKDF2-HMAC-SHA256 hash in SQLite; unlocks Haven (S-05) and Evidence Vault (S-11). |
| **Decoy PIN** | `9999` | Opens a harmless, empty decoy **Notes** view to protect user safety under coercion. |
| **Stealth Doorway** | **Hold `=` for 2 seconds** | On the calculator screen (S-02), hold the amber `=` button for 2 full seconds to open PIN entry (S-05). Releasing earlier only calculates. |
| **Silent Alert Gesture** | **Volume button ×3** or **Shake** | Sends `POST /api/alerts` silently, shows a discrete 32px `✓` checkmark for 2s with no sound, banner, or vibration (FR-06), and logs to `alerts` in SQLite (or queues offline until back online). |

---

## 🗄️ Section 7.6 Back End Architecture

- **Privacy Guarantee:** Vault entries (`S-11`, `S-12`, `S-13`) stay **strictly on the device** in `localStorage` (`haven_app_state_v1`) and are **never uploaded** to the backend server.
- **Server-Side Validation:** All `POST` / `DELETE` endpoints validate phone numbers (`03\d{9}`), 4-digit PINs, duplicate circle contacts, max 5 circle members, and future check-in times.

### API Endpoints
| Endpoint | Method | Purpose | Screen(s) |
|----------|--------|---------|-----------|
| `/api/health` | `GET` | Checks backend & SQLite availability | Toolbar status badge |
| `/api/state` | `GET` | Hydrates user profile, Safety Circle, Past Alerts, and active check-in | App startup |
| `/api/auth/signup` | `POST` | Creates a new user account with salted PBKDF2-SHA256 PIN hash | S-18 (Alert account) |
| `/api/auth/login` | `POST` | Verifies PIN against SQLite hash and issues session token (`"Try again."` on failure) | S-05, S-18 |
| `/api/auth/pin` | `POST` | Sets or updates user PIN hash | S-05, S-18 |
| `/api/auth/erase` | `POST` | Erases user's circle, alerts, and check-ins on Forgot PIN | S-05 |
| `/api/circle` | `GET` / `POST` | Lists or adds trusted contacts (server enforces `03...` format, uniqueness, max 5) | S-06, S-07 |
| `/api/circle/:id` | `DELETE` | Removes a trusted person from the circle | S-06 |
| `/api/alerts` | `GET` / `POST` | Logs silent/check-in alerts and dispatches to all trusted circle members | S-03, S-09, S-10 |
| `/api/checkins` | `POST` | Starts a Trip Check-in with arrival time | S-10 |
| `/api/checkins/safe` | `POST` | Marks the active Trip Check-in as safe | S-06 |
| `/api/help-places?city=` | `GET` | Returns national helplines + city shelters/legal aid (`Lahore`, `Karachi`, `Islamabad`, `Chiniot`) | S-14 |
| `/api/stories` | `GET` | Returns Stories of Strength with transcripts | S-17 |

### SQLite Database Tables (`haven.db`)
| Table | Main Fields | Purpose |
|-------|-------------|---------|
| `users` | `id`, `phone`, `pin_hash`, `pin_salt`, `created_at` | User account for alerts (salted PBKDF2-HMAC-SHA256 PIN) |
| `sessions` | `token`, `user_id`, `created_at` | Bearer session tokens after login/signup |
| `circle_contacts` | `id`, `user_id`, `name`, `phone`, `relationship`, `created_at` | Trusted contacts (max 5 per user) |
| `alerts` | `id`, `user_id`, `type`, `sent_at`, `location`, `recipients`, `status` | Sent alert history log |
| `check_ins` | `id`, `user_id`, `arrive_by`, `duration_minutes`, `status`, `created_at` | Active & completed trip check-ins |
| `help_places` | `id`, `city`, `type`, `name`, `phone`, `hours`, `distance` | Helplines, shelters, and legal aid directory |
| `stories` | `id`, `title`, `duration`, `icon`, `color_bg`, `color_fg`, `transcript` | Stories of Strength list & transcripts |

---

## 🔒 Security & Secrets Declaration
- **No passwords, API keys, or production credentials** are committed to this repository.
- Server configuration uses environment variables (`HAVEN_PORT`, `HAVEN_DB_PATH`, `HAVEN_SECRET` — see `.env.example`), with `.env` and `haven.db` excluded in `.gitignore`.
- User PINs are hashed with **PBKDF2-HMAC-SHA256** and a per-user random salt before storage.
