<div align="center">

# 🌍 LanguaAid

**Breaking Information Barriers for Immigrants & Refugees**

*Upload any document. Get it translated, simplified, and explained — instantly.*

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Lingo.dev](https://img.shields.io/badge/Lingo.dev-blueviolet?style=for-the-badge&logo=i18next&logoColor=white)](https://lingo.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Groq](https://img.shields.io/badge/Groq-orange?style=for-the-badge&logo=google-cloud&logoColor=white)](https://groq.com/)

</div>

---


https://github.com/user-attachments/assets/1d07a07c-f51c-4285-8874-ebd235b0ca27




## 💡 Why LanguaAid?

Millions of immigrants and refugees receive critical official documents — such as eviction notices, hospital discharge papers, school registrations, and government correspondence — in languages they do not speak fluively. Misinterpreting these high-stakes notices can lead to severe, life-altering consequences.

Unlike traditional machine translation services that do word-for-word conversions, **LanguaAid** is a multi-step semantic platform designed specifically for civic equity. It:
1. **Translates** the official document with extreme context preservation.
2. **Simplifies** the language to remove confusing legal jargon and complex terminology.
3. **Highlights Key Points** so the reader immediately grasps the primary meaning.
4. **Surfaces Urgent Actions** to ensure they do not miss crucial response windows or deadlines.

---

## ✨ Features

- **📂 Seamless Drag & Drop**: Upload official PDF documents directly or copy-paste raw text into the interactive console.
- **🧠 Context-Aware Translations**: High-performance semantic translation leveraging **Lingo.dev** to preserve delicate cultural, medical, and legal nuances.
- **⚡ Groq-Powered Explanations**: Automated jargon simplification, key bullet points generation, and response time-frame tracking using state-of-the-art **Llama 3.3** models via Groq.
- **🍳 Selection Translator Bubble (Easter Egg)**: Highlight any word, sentence, or section inside the translated results to instantly trigger a translation popup in 50+ languages without reloading or re-submitting the document.
- **🔒 Privacy First**: Secure end-to-end document parsing. Files are processed locally, encrypted, and only visible to authorized account owners.
- **📊 Interactive Dashboard**: Keep track of translation history, total documents simplified, and core languages used.

---

## 📁 Technical Architecture & Directory Structure

LanguaAid is built as a premium Next.js serverless application.

```mermaid
graph TD
    A[LanguaAid Workspace] --> B[app]
    A --> C[components]
    A --> D[lib]
    
    B --> B1[api]
    B --> B2[auth]
    B --> B3[dashboard]
    B --> B4[translate]
    
    B1 --> B1_1[extract-pdf/route.ts]
    B1 --> B1_2[simplify/route.ts]
    B1 --> B1_3[translate/route.ts]
    
    C --> C1[AuthModal.tsx]
    C --> C2[Navbar.tsx]
    C --> C3[SelectionTranslator.tsx]
    C --> C4[ui]
    
    D --> D1[supabase/client.ts & server.ts]
```

- **`app/api/extract-pdf`**: Serverless handler using `pdf-parse` to clean and extract readable string tokens from government or medical PDFs.
- **`app/api/translate`**: Primary translation endpoint that processes document text using premium translation engines (with Groq and mock fallbacks).
- **`app/api/simplify`**: Leverages Groq JSON-mode to format standard API responses containing fields like `simple_explanation`, `key_points`, and `urgent_actions`.

---

## 🚀 Getting Started

Follow these steps to configure LanguaAid on your local machine:

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/yourusername/LanguaAid.git
cd LanguaAid
npm install
```

### 2. Configure Environment Variables
Create a `.env.local` file in the root directory:
```env
# ── Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anonymous-key

# ── Groq API Key
GROQ_API_KEY=gsk_your_groq_api_key

# ── Lingo.dev Key (Optional / Falls back to Groq)
LINGODOTDEV_API_KEY=lingo_sk_your_lingo_key
```

### 3. Setup Supabase Database Schema
Run the following SQL DDL scripts inside your **Supabase SQL Editor** to initialize the database tables with Row Level Security (RLS) policies:

```sql
-- 1. Original documents table
create table public.documents (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade not null,
  original_text text not null,
  file_name text not null,
  document_type text not null, -- 'healthcare', 'legal', 'housing', 'civic', 'other'
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

alter table public.documents enable row level security;

create policy "Users can perform all operations on their own documents" 
on public.documents for all using (auth.uid() = user_id);

-- 2. Translations & Simplifications table
create table public.translations (
  id uuid default gen_random_uuid() primary key,
  document_id uuid references public.documents(id) on delete cascade not null,
  user_id uuid references auth.users(id) on delete cascade not null,
  source_language text default 'en' not null,
  target_language text not null,
  translated_text text not null,
  simplified_text text not null,
  key_points text[] default '{}'::text[] not null,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

alter table public.translations enable row level security;

create policy "Users can perform all operations on their own translations" 
on public.translations for all using (auth.uid() = user_id);
```

### 4. Run Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your web browser.

---

## 🔒 Security & Privacy

- **Data Ownership**: Document texts and translated summaries are stored directly in your private Supabase database and secured with standard PostgreSQL RLS rules.
- **API Boundaries**: Groq API calls are conducted entirely server-side, completely shielding API keys from client-side vulnerability leaks.

---

<div align="center">

*Built with ❤️ to break barriers and foster global civic accessibility.*

</div>
