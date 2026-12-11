# Krea Notes Hub: UX design file

Built from the roadmap.sh UX Design roadmap. Each section matches a roadmap step.

## 1. Understanding the product

| | |
|---|---|
| **Target outcome** | Krea students understand their courses better and feel less panic before exams. |
| **Target actor** | A Krea undergraduate (any year, any major) who studies from notes. |
| **Target action (study)** | Open a course, work through a note, tick off chapters before the exam. |
| **Target action (contribute)** | Upload notes after class, name the chapters, fix flagged mistakes. |

**Behaviour type (Fogg Behavior Grid):** studying is a *path behaviour* we want to repeat (do it more, on a schedule). Uploading is a *new behaviour* for most students (do it once, then make it a habit).

### Personas

**Riya, 2nd-year Economics, the night-before studier**
- Goal: find complete, trustworthy notes for Econometrics I in the next ten minutes.
- Pain: notes are scattered across WhatsApp groups; she can't tell which are good.
- Needs: search by course, ratings, "reviewed" badges, study-time estimates, a countdown to her exam.

**Arjun, 3rd-year Data Science, the careful note-taker**
- Goal: share his well-organised notes and be recognised for them.
- Pain: he shares notes privately and gets nothing back; mistakes spread without being fixed.
- Needs: easy upload (PDF, notebooks, code), chapter splitting, ratings, leaderboard, a way to fix flagged errors.

**Meera, 1st-year Psychology, a visual learner who missed a class**
- Goal: catch up on one lecture she missed.
- Pain: handwritten notes from friends are hard to read; long text is hard to follow.
- Needs: handwriting-to-typed conversion, simple explanations, narrated slide talklets.

## 2. Business model

### Lean Canvas
| Block | Krea Notes Hub |
|---|---|
| Problem | Notes are scattered, unstructured, unverified and lost each year. |
| Customer segments | Krea undergraduates (first: Data Science, Economics, Biology, Psychology). |
| Unique value proposition | Every Krea course's best notes in one place, organised by Krea's own curriculum, with AI study help. |
| Solution | Course-structured library, review queue, AI Study helper, progress tracking. |
| Channels | Batch WhatsApp groups, CfE Launch Sprint, word of mouth, student societies. |
| Revenue streams (future) | Premium master notes; campus partnerships. Coins stay non-monetary for now. |
| Cost structure | Hosting, AI usage, moderator time. |
| Key metrics | Weekly active studiers, notes approved per week, chapters completed, 7-day retention. |
| Unfair advantage | Built by Krea students with Krea's real course and faculty structure. |

### Competitor analysis
| | Studocu | Course Hero | WhatsApp / Drive | Krea Notes Hub |
|---|---|---|---|---|
| Krea-specific courses | No | No | Partly | **Yes** |
| Free to read | Partly | No | Yes | **Yes** |
| Quality control | Votes | Some | None | **Review + AI check + corrections** |
| Study tools | Some | Some | None | **Study helper, talklets, progress** |
| Private to Krea | No | No | Yes | **Yes** |

### SWOT
- **Strengths:** campus-specific, free, AI study tools, built by students.
- **Weaknesses:** depends on enough uploads; needs moderators; runs on Claude's platform for now.
- **Opportunities:** extend to all majors, partner with CfE and faculty, master notes as a premium product.
- **Threats:** academic-integrity concerns, copyright issues, students sticking with WhatsApp.

### Five forces (short)
Low supplier power (students supply notes). High substitute threat (WhatsApp, friends). Low buyer power individually. Low barriers to copy the tech, but high barriers to copy a campus community.

## 3. Conceptual design

### Product backlog (user stories)
| # | As a… | I want to… | So that… | Status |
|---|---|---|---|---|
| 1 | student | sign up with my Krea email and a nickname | only Krea students see notes, and my email stays private | Done |
| 2 | studier | find notes by course | I don't scroll through chats | Done |
| 3 | studier | see how long a chapter takes | I can plan my evening | Done |
| 4 | studier | set my exam date and see a daily target | I don't leave everything to the last night | Done |
| 5 | studier | tick off chapters and see progress | I feel progress and stay motivated | Done |
| 6 | visual learner | turn notes into a narrated talklet | I can watch instead of read | Done |
| 7 | contributor | split a PDF into named chapters | classmates can jump to what they need | Done |
| 8 | contributor | get told when someone flags a mistake | I can fix it | Done |
| 9 | contributor | see my rank and coins | my effort is recognised | Done |
| 10 | moderator | review uploads with AI help | quality stays high without hours of work | Done |
| 11 | student | import notes from Google Drive | I don't have to download and re-upload | Done |
| 12 | student | get email or phone reminders | I don't forget my plan | Not yet (needs a server) |

### Key flow (simple flowchart)
```mermaid
flowchart LR
  A[Sign up with Krea email] --> B{Mode}
  B -->|Studying| C[Find course] --> D[Open note] --> E[Tick chapters] --> F[Progress, streak, exam countdown]
  D --> G[Study helper or talklet]
  B -->|Contributing| H[Upload notes] --> I[Name chapters and topics] --> J[AI and moderator review] --> K[Published, coins earned]
  K --> L[Flags and comments in inbox] --> M[Fix and reply]
```

## 4. "Things to look out for" checklist
| Rule | How the site does it |
|---|---|
| Keep it short and simple | One main action per screen; three-tip onboarding card |
| Easy to understand and complete | Defaults everywhere (course pre-filled, suggested username, chapter rows pre-filled) |
| Make progress visible | Checklists, progress bars on cards, course progress, weekly goal bar |
| Make progress meaningful | Time left until the exam, "X min a day", streaks, coins |
| Make completion clearly visible | Ticks, "Done", "🎉 goal reached", 100% bars |

## 5. Not yet done
- Wireframes in Figma, Adobe XD, Sketch or Balsamiq (we prototyped directly in code).
- Customer experience map, EPC or BPMN diagrams.
- A/B and multivariate testing, plus usage analytics to measure impact.
- Real user interviews and usability tests with Krea students.
