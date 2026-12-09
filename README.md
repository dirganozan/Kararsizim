# 🤔 Kararsızım — Sosyal Karar Verme Platformu

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5%2B-092E20?style=flat-square&logo=django&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

> **EN:** Full-stack social polling & decision-making web application built with **Django**, **Supabase PostgreSQL**, and **Vanilla JS (`Fetch API`)**. Users create 2–5 option polls, vote in real time without page reloads, and benefit from dual session/account duplicate-vote protection.

**Kararsızım**, günlük hayatta kararsız kalınan konularda (*"Bugün sinemaya mı gitsem restorana mı?"*, *"Hangi telefonu alsam?"*) topluluğa danışarak hızlıca anket oluşturulabilen ve diğer kullanıcıların bu anketleri anlık oylayabildiği modern bir web uygulamasıdır.

---

## 🚀 Özellikler / Features

- **Topluluk Akışı:** Takip etme zorunluluğu olmadan en yeniden en eskiye kronolojik anket keşfi.
- **Hızlı Anket Oluşturma (2–5 Seçenek):**
  - Açılır modal veya bağımsız sayfa üzerinden soru, seçenekler ve süre tanımlama.
  - Dinamik seçenek ekleme/çıkarma (Vanilla JS, minimum 2 – maksimum 5 seçenek kuralı).
- **Canlı Oylama (Real-Time AJAX):**
  - Sayfa yenilenmeden tek tıkla oy kullanma (`Fetch API`).
  - Animasyonlu yüzdelik çubuklar (Progress Bars) ve anlık toplam oy güncellemesi.
  - Kullanıcının seçtiği şıkkı gösteren özel rozet (`✓ Senin Oyun`).
- **Çift Oy Engelleme:**
  - Üye kullanıcılar için veritabanı seviyesinde `request.user` kontrolü.
  - Misafir kullanıcılar için Django `session_key` / `voter_token` ve `localStorage` koruması.
- **Gizlilik ve Güvenlik:** Benzersiz e-posta ile kayıt; herkese açık akışta yalnızca `@kullanici_adi` görünür.
- **Modern & Duyarlı (Responsive) Tasarım:** Plus Jakarta Sans tipografisi, açık tema ve mobil uyumlu arayüz.

---

## 🛠️ Teknoloji Yığını / Tech Stack

| Katman | Teknolojiler |
| :--- | :--- |
| **Backend** | Python 3.12+, Django, WhiteNoise |
| **Veritabanı** | Supabase (PostgreSQL) & SQLite (yerel geliştirme) |
| **Frontend** | Django Templates, Semantic HTML5, Modern CSS3, Vanilla JavaScript (`Fetch API`) |
| **Dağıtım** | Vercel Serverless Python (`vercel.json`, `build_files.sh`) |

---

## 💻 Yerel Geliştirme / Local Setup

1. **Depoyu klonlayın ve klasöre girin:**
   ```bash
   git clone https://github.com/dirganozan/Kararsizim.git
   cd Kararsizim
   ```

2. **Sanal ortamı oluşturun ve aktif edin:**
   ```bash
   python -m venv .venv
   # Windows:
   .\.venv\Scripts\activate
   # macOS / Linux:
   source .venv/bin/activate
   ```

3. **Bağımlılıkları yükleyin:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Ortam değişkenlerini ayarlayın:**
   `.env.example` dosyasını `.env` olarak kopyalayıp değerleri doldurun:
   ```env
   SECRET_KEY=your-secret-key
   DEBUG=True
   ALLOWED_HOSTS=*
   # Supabase PostgreSQL kullanmak için (boş bırakılırsa yerel SQLite kullanılır):
   DATABASE_URL=postgresql://postgres:[password]@db.[project-ref].supabase.co:5432/postgres
   ```

5. **Veritabanı migrasyonlarını uygulayın ve statik dosyaları toplayın:**
   ```bash
   python manage.py migrate
   python manage.py collectstatic --noinput
   ```

6. **Geliştirme sunucusunu başlatın ve testleri çalıştırın:**
   ```bash
   python manage.py runserver
   python manage.py test
   ```
   Tarayıcıdan `http://127.0.0.1:8000/` adresine gidin.

---

## ☁️ Vercel Deployment

1. Depoyu [vercel.com](https://vercel.com) hesabınıza import edin.
2. **Environment Variables** bölümüne `SECRET_KEY`, `DEBUG=False`, `ALLOWED_HOSTS`, `DATABASE_URL` ve `CSRF_TRUSTED_ORIGINS` değişkenlerini tanımlayın.
3. **Deploy** işlemiyle proje otomatik olarak derlenir (`vercel.json` & `build_files.sh`).

---

## 👨‍💻 Geliştirici / Developer

**Dırgan Özan** — [GitHub](https://github.com/dirganozan) · [Portfolio](https://dirganozan-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/d%C4%B1rgan-%C3%B6zan-45082435b)
