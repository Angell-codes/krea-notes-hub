# Prompt: Build "Krea Notes Hub" – a peer note-sharing web app for Krea University

> Copy everything below this line into your AI coding tool (Claude, Cursor, v0, Lovable, Bolt, etc.).

---

## S — Situation

I am a student at **Krea University** (Sri City, Andhra Pradesh, India), a liberal arts and sciences university where students choose majors, double majors, minors and concentrations. Today, course notes are scattered across WhatsApp groups, personal Google Drive folders and one-off PDFs that get lost every term. Juniors keep asking seniors for the same notes, and there is no single, trusted place, organised by Krea's own majors and courses, where students can find or contribute study material.

I want to build a **web app, used only by Krea students, for sharing notes**. It should be organised by **Major → Course**, using Krea's real curriculum. For the first version it will cover four majors: **Data Science, Economics, Biological Sciences and Psychology**. Other majors (Computer Science, Mathematics, Physics, Chemistry, History, Literature, Politics, Philosophy, Environmental Studies, Economics & Finance, Business Studies & Finance, etc.) should be easy to add later.

## T — Target user

- **Primary users:** current Krea undergraduate students (first to fourth year), in any major, including students doing a double major, minor or concentration who need notes for courses outside their own major.
- **Contributors:** any verified Krea student can upload notes. There are no special "note-taker" roles.
- **Readers:** any verified Krea student can browse, search and download all notes.
- **Admins/moderators (small group):** 1–3 student maintainers who can remove inappropriate or copyrighted content, merge duplicate courses and add new majors or courses.
- **Not allowed:** anyone without a Krea email address. There is no public access, no guest browsing and no indexing by search engines.

User mindset: busy and usually on a phone or laptop the night before an exam. They want to find "Econometrics – I notes" in under 10 seconds.

## A — Aim (problem, and what exists today)

### The problem
1. Notes are **fragmented** (WhatsApp, Drive, email) and disappear when seniors graduate.
2. There is **no structure that matches Krea's curriculum**, so students can't browse by major and course.
3. There is **no trust or access control**: public sites are open to anyone and are not specific to Krea.
4. There is **no way to judge quality**: you can't tell which notes are complete, recent or useful.

### Existing solutions and their gaps
| Solution | What it does | Why it doesn't fit Krea |
|---|---|---|
| **Studocu** | Large public library of student-uploaded notes; works on an "upload to unlock" model | Public, not limited to Krea, quality varies, Krea course list is incomplete or missing, paywalls |
| **Course Hero** | Paid study platform with uploaded notes, study guides and practice docs | Expensive subscription, US-centric, not organised around Krea's courses |
| **OneClass** | Note sharing based on credits, with a subscription for non-uploaders | Commercial, not organised for Krea, has had regulatory/spam complaints |
| **Google Drive / WhatsApp groups** | Informal sharing per batch | No search, no structure, links break, lost each year, no verification |
| **Notion / shared docs** | Manual wikis | Need an owner to maintain them, become outdated, no upload flow or moderation |

### What this app must do better
- **Krea only**, enforced by email verification.
- **Pre-loaded with Krea's real majors and courses**, so it is structured from day one.
- **Free, with no paywall, no "upload to unlock" and no selling of notes.**
- **Lightweight quality signals** (upvotes, term/year, tags) so the best notes surface.
- **Persists across batches**, so notes from seniors stay available for juniors.

## R — Requirements (features)

### 1. Authentication and email validation
- Sign-in is allowed **only with a Krea email address**. Configure an allow-list of domains in one config file: `ALLOWED_EMAIL_DOMAINS = ["krea.ac.in", "krea.edu.in"]`. *(Krea uses Google Workspace. Students and staff appear under both `krea.ac.in` and `krea.edu.in`, so confirm which domain student accounts use and keep only the domains you need.)*
- Preferred method: **"Sign in with Google"** restricted to the Krea Workspace domain (check the `hd` claim **on the server**, not just in the UI).
- Fallback: an **email magic link / OTP** sent to the Krea address. Reject any other domain both before sending and again on the server.
- On first login, collect: display name (it may differ from the real name), batch/graduation year, primary major, optional second major/minor.
- Option to upload **anonymously** (other students see "Anonymous Krea student"; admins can still see the real uploader for moderation).
- Sessions persist; add a sign-out option.

### 2. Curriculum structure (seed data)
Model it as **Major → Course → Notes**. Each course can belong to several majors (cross-listed). Store a `type` for each course: `required`, `elective`, `core-basic`, `core-foundation`, `capstone`. Seed the database with the data below, taken from Krea's SIAS website, and make it editable by admins.

#### 2a. Data Science (DATA)
**Requirements**
| Track | 3-year | 4-year (Capstone) | 4-year (no Capstone) |
|---|---|---|---|
| Major | 60 cr (44 required + 16 electives) | 80 cr (44 req + 24 elec + 12 capstone) | 80 cr (44 req + 36 elec) |
| Double Major | 48 cr (44 req + 4 elec) | 64 cr (44 req + 8 elec + 12 capstone) | 64 cr (44 req + 20 elec) |
| Minor | 24 cr | 32 cr (28 required + 4 elective) | — |
| Concentration | 16 cr | 16 cr | — |

- Capstone is available only in the 4-year degree.
- **Concentration courses:** Python for Data Science, Mathematical Foundations of Data Science, Data Structures and Algorithms, Applied Statistics.
- **Minor required (3-yr):** Python for Data Science, Mathematical Foundations of Data Science, Data Structures and Algorithms, Applied Statistics, Introduction to Statistical Learning, Machine Learning. **(4-yr)** adds Introduction to Linear Algebra.

**Core – Basic:** Introduction to Data Science · Python for Data Science
**Core – Foundations:** Data Analytics Foundations · Computational Foundations · Mathematical Foundations · Applied Statistics · Data Structures and Algorithms · Mathematical Foundations of Data Science · Statistical Learning (Introduction to Statistical Learning) · Data Management · Introduction to Linear Algebra · Machine Learning · Introduction to Calculus
**Electives:** Optimization for Data Science · Natural Language Processing · Big Data Analytics · Computer Vision · History of Data Science · Sports Data Science · Game Theory · Econometrics · Simulation and Modeling · High Performance Computing · Data Visualization

#### 2b. Economics (ECON)
**Requirements**
| Programme | Track | Total | Required | Elective |
|---|---|---|---|---|
| 3-Year | Single Major | 60 | 44 | 16 |
| 3-Year | Double Major | 48 | 40 | 8 |
| 3-Year | Minor | 24 | 24 | 0 |
| 3-Year | Concentration | 16 | 16 | 0 |
| 4-Year | Single Major | 80 | 60 | 20 |
| 4-Year | Double Major | 64 | 52 | 12 |
| 4-Year | Minor | 32 | 32 | 0 |
| 4-Year | Concentration | 16 | 16 | 0 |

- For the 4-year single major, the 20 elective credits come from 5 electives, or 2 electives plus a 12-credit Capstone.
- Principles of Economics is mandatory for the Minor and the Concentration. Advanced courses have prerequisites (Economics is taught as a hierarchical sequence).

**Courses:** Principles of Economics · Mathematical Methods for Economics – I · Statistics for Economics · Introduction to Statistical Programming · Microeconomics – I · Macroeconomics – I · Econometrics – I · Microeconomics – II · Macroeconomics – II · History of Economic Thought · Indian Economy · Microeconomics – III · Econometrics – II · Mathematical Methods for Economics – II · Macroeconomics – III
**Electives:** vary by academic year, so let users and admins add elective courses (marked `elective`) as they are offered.
**Prerequisite chain (show it as a small graph on the course page):** Principles → Micro I → Micro II → Micro III; Macro I → Macro II → Macro III; Statistics for Economics → Econometrics I → Econometrics II; Math Methods I → Math Methods II.

#### 2c. Biological Sciences (BIOS)
**Requirements**
- **Major:** 66 credits (cohort 2022–25) or 64 credits (cohort 2021–24), including the Capstone. 10 required courses (9 for the older cohort), plus either a Capstone thesis (two 4-credit courses) and at least 5 BIOS/cross-listed electives, **or** at least 7 electives with no Capstone. Chemistry and Physics for Biologists can be replaced by three CHEM courses: Carbon-based molecules, Mathematical Methods I, Quantum theory.
- **Minor:** 7 courses / 28 credits. Required: Life at Different Scales, General Chemistry (CHEM213/BIOS213), General Physics (CHEM210/BIOS210), Biochemistry, Genetics, Evolution, Form and Function, plus at least one BIOS/cross-listed elective.
- **Concentration:** 4 courses / 16 credits: Life at Different Scales, Biochemistry, plus 2 BIOS/cross-listed electives.

**Required:** Life at Different Scales · Chemistry and Physics for Biologists (or General Chemistry + General Physics) · Contemporary Biology · Biochemistry · Cell and Molecular Biology · Genetics · Evolution · Ways of Knowing: Methods and Communication · Ways of Knowing: Instrumentation in Biology · Form and Function
**Electives:** History of Biology · Ecology and Conservation Biology · Biostatistics · Molecular Biophysics · Animal Behaviour · Systems Biology · Mass Extinctions · Microbiology · Immunology · Plant Diversity and Reproduction · Advanced Evolutionary Theory · Brain and Behaviour · Science, History, and Theatre · Introduction to Human Brain and Mind · Bio-inspired Design · Ecology and Biodiversity · Advanced Neuroscience · Conservation Studies · Bioinformatics · Mathematical Biology · Developmental Biology · Animal Physiology · Biology of Disease · Neuroscience of Brain Disorders · Plant Anatomy and Physiology · Protein Folding and Dynamics · Global Change Biology
**Capstone:** BIOS Capstone Thesis I & II

#### 2d. Psychology (PSYC)
**Requirements** (all PSYC courses are 4 credits)
- **3-year BSc:** 60 credits (15 courses)
- **4-year BSc (Hons):** 80 credits (20 courses), optional Capstone Project
- **Minor:** 28 credits / 7 courses (3-yr) or 32 credits / 8 courses (4-yr)
- **Concentration:** 16 credits, any 4 Psychology courses

**Required:** Introduction to Psychology · Brain and Behaviour · Statistics for Psychologists · Qualitative Approaches · Experimental Research Design · Cognitive Development · Social Psychology · Introduction to Clinical Psychology · Writing like a Psychologist · Thinking like a Psychologist
**Electives:** School Psychology · The Psychology of Sexuality and Gender · History and Systems of Psychology · Health and Sports Psychology · Culture and Subjectivity · A General Introduction to Psychoanalysis · Educational Psychology · Political Psychology · Testing and Measurement in Psychology · Introduction to Counselling Theories
**Earlier-year electives (keep them, marked "may not be offered currently"):** Consumer, Psychology, Economy · Environment and Psyche · Motherhood, Family, and Childcare in India · Community Mental Health · Child and Adolescent Psychology · The Question of Reality in Literature and Psychoanalysis

#### 2e. Cross-listing
Link shared courses so their notes appear under every major that uses them. For example, **Brain and Behaviour** (BIOS + PSYC), **Econometrics** and **Game Theory** (DATA + ECON), and statistics courses (Applied Statistics / Statistics for Economics / Statistics for Psychologists / Biostatistics, shown as "related courses").

> ⚠️ This curriculum was taken from Krea's public website in December 2026 and changes between batches. Put it in a `seed/curriculum.json` file, not hard-coded in components, and add an admin "Edit curriculum" screen.

### 3. Browsing and discovery
- **Home:** search bar, "My courses" (based on the user's majors), recently added notes and top-voted notes this term.
- **Major page:** requirement summary (the credit tables above, collapsible), then course cards grouped by *Required / Core / Electives / Capstone*, each showing a note count.
- **Course page:** course name, type, majors it belongs to, prerequisites, and a list of notes with filters (term/year, professor, note type, sort by newest / most upvoted / most downloaded).
- **Global search** across course names, note titles, tags and professor names, with fuzzy matching (e.g. "econo 1" finds "Econometrics – I").
- **Requirement tracker (nice to have):** the user ticks off courses taken and sees progress toward a Major / Minor / Concentration using the credit rules above.

### 4. Uploading notes (any verified student)
- Upload form fields: course (searchable dropdown), title, description, **term and year** (e.g. Monsoon 2025), professor (optional), **note type** (Lecture notes, Summary/Cheat-sheet, Problem-set solutions, Exam prep, Reading notes, Lab notes), tags, anonymous toggle.
- File types: **PDF, DOCX, PPTX, images (JPG/PNG), Markdown**, plus an external link option (Google Drive / Notion). Maximum 25 MB per file; multiple files per upload.
- **Online markdown editor** for typing notes directly (with LaTeX math support for DS/Econ).
- Automatic PDF thumbnail/preview generation.
- Duplicate warning if a very similar file title already exists for the same course and term.
- An honour-code checkbox on upload: *"These are my own notes or I have the right to share them. I am not uploading exam papers, answer keys or a professor's copyrighted material without permission."*

### 5. Accessing notes
- Any verified student can view (in-browser preview for PDF, images and markdown) and download.
- Track views and downloads per note.
- **Bookmarks / "Saved"** list.
- "Request notes" button on courses with no notes, so others can see the demand.

### 6. Community and quality
- Upvote (one per user per note), comments/Q&A under each note.
- Contributor profile: number of uploads and upvotes received, with optional badges ("Top contributor – Monsoon 2026").
- **Report** button (reasons: wrong course, low quality, copyright, offensive, academic-integrity concern).

### 7. Admin / moderation
- Admin dashboard: reported items queue, hide/delete notes, ban users, edit majors/courses, merge duplicate courses, view upload stats.
- Admin role set by email in config (`ADMIN_EMAILS`).
- Soft-delete with a 30-day restore window.

### 8. Non-functional requirements
- **Privacy:** no public URLs. Files are served through signed, expiring URLs only to authenticated users. Add `noindex` to every page.
- **Security:** all access rules enforced on the server / in database row-level security, not only in the UI. Validate file types and scan uploads with a basic MIME check.
- **Performance:** course pages load in under 2 s on campus Wi-Fi; paginate note lists.
- **Accessibility:** WCAG AA contrast, keyboard navigable, alt text on images.
- **Mobile-first** responsive layout.
- **Low cost:** must run on free tiers for a few hundred users.

### 9. Data model (starting point)
```
users(id, email, display_name, batch_year, primary_major_id, secondary_major_id, role, created_at)
majors(id, code, name, description, requirements_json)
courses(id, name, code, type, credits, description, offered_note)
major_courses(major_id, course_id, category)      -- many-to-many, supports cross-listing
course_prereqs(course_id, prereq_course_id)
notes(id, course_id, uploader_id, is_anonymous, title, description, term, year,
      professor, note_type, tags[], content_md, created_at, deleted_at)
note_files(id, note_id, storage_path, mime_type, size_bytes)
votes(user_id, note_id)      bookmarks(user_id, note_id)
comments(id, note_id, user_id, body, created_at)
reports(id, note_id, reporter_id, reason, status, created_at)
note_requests(id, course_id, user_id, created_at)
```

## T — Tone and Technology

### Look and feel
- **Tone:** friendly, peer-to-peer, calm, like a well-organised senior's study folder, not a corporate LMS. Use short, helpful microcopy ("No notes yet. Be the first to help your batch ✨").
- **Visual style:** clean, minimal and academic. Lots of whitespace, card-based course grid, clear hierarchy. Light and dark modes.
- **Colour:** a neutral base (off-white / near-black) with **one accent colour per major** so students can recognise their major at a glance (e.g. Data Science teal, Economics amber, Biology green, Psychology violet). Use a warm Krea-inspired primary accent, but **do not copy Krea's official logo or branding**; this is an unofficial student project. Add a footer note: *"Student-run. Not an official Krea University service."*
- **Typography:** a readable sans-serif for UI (Inter / Geist) and a monospace font for code snippets in DS notes. Body text 16 px.
- **Interactions:** fast and snappy: instant search results, skeleton loaders, drag-and-drop upload, toast confirmations. No clutter and no ads.

### Technology (recommended stack)
- **Frontend:** Next.js (App Router) + TypeScript + Tailwind CSS + shadcn/ui.
- **Auth:** Supabase Auth with Google OAuth (restricted to the Krea Workspace domain) + email OTP fallback, with a server-side domain check. *(Firebase Auth or Clerk are acceptable alternatives.)*
- **Database:** Supabase Postgres with **Row Level Security** policies so only authenticated Krea users can read, only the owner or an admin can edit/delete, and only admins can edit the curriculum.
- **File storage:** Supabase Storage (private bucket, signed URLs).
- **Search:** Postgres full-text search + `pg_trgm` for fuzzy matching.
- **Markdown/Math:** `react-markdown` + `remark-math` + KaTeX.
- **PDF preview:** `react-pdf` / PDF.js.
- **Hosting:** Vercel (frontend) + Supabase (backend), both on free tiers.
- **Testing:** Playwright for core flows (non-Krea email is rejected, upload, browse, download).

### Deliverables I want from you
1. Project structure and setup instructions (`.env.example` with `ALLOWED_EMAIL_DOMAINS`, `ADMIN_EMAILS`, Supabase keys).
2. SQL migration for the schema + RLS policies.
3. `seed/curriculum.json` with all four majors, courses, categories, credit requirements and prerequisites above, plus a seed script.
4. All pages: Login, Onboarding, Home, Major, Course, Note detail, Upload, Saved, Profile, Admin.
5. A short README explaining how to add a new major and how to deploy.

Build it step by step: first auth + email-domain validation, then curriculum seed + browsing, then upload/download, then community features, then admin.
