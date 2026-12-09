# 🤔 Kararsızım — Social Polling & Decision-Making Platform

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5%2B-092E20?style=flat-square&logo=django&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**Kararsızım** (*"I'm Undecided"*) is a full-stack social polling web application where users ask the community for help with everyday decisions (e.g., *"Cinema or restaurant tonight?"*, *"Which smartphone should I buy?"*) by creating quick multi-option polls and voting in real time.

---

## ✨ Key Features

- **Community Poll Feed:** Browse active polls in reverse-chronological order without needing to follow accounts.
- **Fast Poll Creation (2–5 Options):**
  - Create polls via a popup modal or dedicated page with optional expiration times.
  - Dynamically add or remove options in Vanilla JS (enforcing a 2–5 option range).
- **Real-Time AJAX Voting:**
  - Single-click voting via the `Fetch API` with zero page reloads.
  - Animated percentage progress bars, live total vote counters, and a highlight badge for the user's chosen option.
- **Dual Duplicate-Vote Protection:**
  - Authenticated users are protected at the database level via `request.user`.
  - Guest voters are protected via Django `session_key` / `voter_token` and `localStorage`.
- **Privacy-First Accounts:** Unique email registration while publicly displaying only `@username` across polls.
- **Responsive Modern UI:** Clean light theme with Plus Jakarta Sans typography, mobile-first layout, and vibrant accent colors.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.12+, Django, WhiteNoise |
| **Database** | Supabase (PostgreSQL) & SQLite (local development) |
| **Frontend** | Django Templates, Semantic HTML5, Modern CSS3, Vanilla JavaScript (`Fetch API`) |
| **Deployment** | Vercel Serverless Python (`vercel.json`, `build_files.sh`) |

---

## 💻 Local Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dirganozan/Kararsizim.git
   cd Kararsizim
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows:
   .\.venv\Scripts\activate
   # macOS / Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your settings:
   ```env
   SECRET_KEY=your-secret-key
   DEBUG=True
   ALLOWED_HOSTS=*
   # Optional: Supabase PostgreSQL (falls back to local SQLite if left blank)
   DATABASE_URL=postgresql://postgres:[password]@db.[project-ref].supabase.co:5432/postgres
   ```

5. **Run migrations and collect static files:**
   ```bash
   python manage.py migrate
   python manage.py collectstatic --noinput
   ```

6. **Start the development server and run tests:**
   ```bash
   python manage.py runserver
   python manage.py test
   ```
   Open `http://127.0.0.1:8000/` in your browser.

---

## ☁️ Vercel Deployment

1. Import this repository into [vercel.com](https://vercel.com).
2. Add the environment variables: `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS`, `DATABASE_URL`, and `CSRF_TRUSTED_ORIGINS`.
3. Deploy — `vercel.json` and `build_files.sh` handle static asset collection and WSGI packaging automatically.

---

## 👨‍💻 Developer

**Dırgan Özan** — [GitHub](https://github.com/dirganozan) · [Portfolio](https://dirganozan-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/d%C4%B1rgan-%C3%B6zan-45082435b)
