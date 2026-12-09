# Jai Aakash S - resume

Seven role-specific resumes target software development, full-stack development, frontend/React, backend engineering, AI/GenAI applications, workflow automation/API integration, and applied ML/computer vision. Updated 9 December 2026. The [role guide](ROLE_GUIDE.md) explains project/credential choices, job-market research, evidence limits and interview preparation.

| Version | Standalone LaTeX | PDF |
|---|---|---|
| Backend / SDE (default portfolio download) | [Source](Jai_Aakash_S_Resume.tex) | [PDF](pdf/Jai_Aakash_S_Backend_Resume.pdf) |
| Software Developer (general SDE roles) | [Source](software-developer/main.tex) | [PDF](pdf/Jai_Aakash_S_Software_Developer_Resume.pdf) |
| Full-Stack Developer | [Source](full-stack/main.tex) | [PDF](pdf/Jai_Aakash_S_Full_Stack_Resume.pdf) |
| Frontend / React Developer | [Source](frontend/main.tex) | [PDF](pdf/Jai_Aakash_S_Frontend_Resume.pdf) |
| AI / GenAI applications | [Source](ai-genai/main.tex) | [PDF](pdf/Jai_Aakash_S_AI_GenAI_Resume.pdf) |
| Workflow automation / API integration | [Source](automation/main.tex) | [PDF](pdf/Jai_Aakash_S_Automation_Resume.pdf) |
| ML / computer vision | [Source](ml-vision/main.tex) | [PDF](pdf/Jai_Aakash_S_ML_Vision_Resume.pdf) |

Each version selects relevant completed credentials. Planned HF/OCI study is clearly separated as **not yet earned**, with no new agent/cloud project claims. Set `\showplannedfalse` in a source to omit that bottom line for applications. All versions are one-page A4 with selectable text, credential/source links and 10.5-point body text. No standalone UiPath bot, unverified vision accuracy or personal team AI integration ownership is claimed.

## Use in Overleaf

1. Create a blank project at [Overleaf](https://www.overleaf.com/).
2. Replace all of `main.tex` with the complete source of the chosen version above.
3. Select **pdfLaTeX** and recompile. The file contains its formatting and content; no images, fonts or other files need uploading.
4. Download the PDF. For each application, reorder projects and relevant skills against the actual job description without adding unsupported claims.

Local alternative: `tectonic resume/Jai_Aakash_S_Resume.tex --outdir <build-directory>`. Copy the reviewed result to `public/JaiAakash_S_Resume.pdf` to update the portfolio download.

## Evidence and editorial decisions

| Claim | Evidence | Scope |
|---|---|---|
| Contact, education, CGPA and Zenvic internships | Existing placement resume; `src/lib/site.ts`, `src/lib/profile.ts`; earlier reviewed InfraMind internship report | CGPA 9.17 is the latest recorded value; internship dates retained from reviewed records. |
| RelayForge failure recovery and tests | RelayForge README, `docs/TESTING.md`, placement milestone note and recorded local verification | 180 unit, 34 container integration and 21 browser tests are historical local results, not a fresh run during resume editing. The outage and duplicate-message observations describe controlled tests, not an exactly-once guarantee or production performance. |
| CareBridge personal contribution | [Jai's branch](https://github.com/JaiAakash21/Acentra-Goodfellas-PS-2/tree/jk-branch), portfolio case study and placement evidence note | Describes Jai's earlier FastAPI/Firestore contribution. Current team main uses MySQL. No personal claim to the team's LangGraph/Gemini integration. |
| FraudLens contribution | [Integration commit](https://github.com/JaiAakash21/acentra-Goodfellas/commit/5e29327c), placement evidence note | Integration, evidence mapping, reviewer console and tests. A LinkedIn post claims broader engine ownership; retain the narrower repository-backed scope until reconciled. |
| TANSAM internship completion | [LinkedIn activity](https://www.linkedin.com/in/jaiaakash21/recent-activity/all/), first post and attached certificate read in the signed-in browser on 8 December 2026 | Exact programme: **AR/VR Content Creation and Application Development**, **13-21 August 2026**. Certificate **TCOE/2026-08/intern/C2AB9RK**. Post describes Blender mug/basic architecture models and Unity workflows. Internship training, not professional certification. |
| IBM cybersecurity training | Same LinkedIn activity page, next original post and attached training certificate | **2-Week IBM SkillsBuild Cybersecurity BootCamp**, conducted in association with **BharatCares**, **5-19 October 2026**. Certificate **BHIBMCSB00306**. Python scanner checks HTTPS, security headers and CORS. Does not establish employment at IBM or a professional security certification. |
| Acentra finalist | LinkedIn original Build to Care 2026 finalist post and existing placement records | Team Goodfellas finalist; no unsupported rank, finalist count or team-lead title. |
| AI Nexus finalist | Existing reviewed resume and portfolio profile/project records | CrimeLens AI backend/dashboard contribution; no unsupported competition ranking. |

## Additional verified material for tailoring

The LinkedIn activity review also showed the following. Keep completion, participation and awards distinct, and avoid crowding the application resume with every workshop.

- **Actionpackd 7PM Dev Challenge:** organizer posts naming Jai Aakash S as first-place winner, reposted on his activity page. Included as a concise achievement. No exact event date, task scope or entrant count verified; do not invent those details.
- **Bharatiya Antariksh Hackathon 2026:** original post reports participation, presented by ISRO and powered by Hack2Skill. No finalist or winner claim.
- **HACKHAZARDS 2026:** original post reports participation; results were pending at the time of that post.
- **National Data Science Olympiad 2026:** original post reports participation at Pinnacle Excellence Conclave, SRM IST. No placing verified.
- **UiPath learning:** original post lists Introduction to Automation, Get Started with UiPath Studio Web, Variables and Arguments in Studio Web, Control Flow in Studio Web, and User Interface Automation with Studio Web. Learning-module completions, not UiPath professional certification.
- **Edge AI workshop:** original posts describe Edge Impulse/TinyML work and exploration of YOLO and Ollama. Workshop exposure does not imply production proficiency.
- **IBM SkillsBuild Academic Internship 2026 - AI Automation & Intelligent Solutions:** an offer/selection post is visible. Completion was not verified; do not present it as completed employment.
- **Intellect Hack 2026:** a teammate's participation post tags Jai. This alone does not verify his own certificate or project ownership.
- Additional project-backed skills in the portfolio include Node.js, Express, React Native, IndexedDB and service workers. Select these when relevant to the job instead of expanding the skills list indefinitely.

The resume uses no invented interests, unsupported speedup percentages, inflated seniority, skill ratings or ATS-score guarantees. Professional focus is conveyed through the headline and project selection. Technical interests can be added after Jai confirms the exact wording.

## Format research

- [Harvard College Guide to Creating a Strong Resume](https://careerservices.fas.harvard.edu/resources/create-a-strong-resume/): specific, active, fact-based language; clear hierarchy and readable spacing.
- [Jake's Resume on Overleaf](https://www.overleaf.com/latex/templates/jakes-resume/syzfjbzwjncs): reference for a simple software resume structure. This source file is an original implementation using standard LaTeX packages.

The document uses a single text column, ordinary section headings, visible contact URLs and selectable text. These choices support extraction; they do not guarantee compatibility with every applicant tracking system or selection for an interview.

## Validation, 9 December 2026

All seven exact sources passed the built-in desktop LaTeX compiler and were exported with Tectonic 0.17.0. Every rendered page was visually inspected. Each PDF is one A4 page with 10.5-point body text, clean extracted text, correct author/role metadata and no overfull-box warnings or text outside the margins. Clickable-link counts: backend 9, AI/GenAI 10, automation 9, ML/vision 7, Software Developer 9, Full-Stack 9 and Frontend 9. Relevant planned study is explicitly labeled not yet earned; the Frontend version omits unrelated planned study. The sources are configured for pdfLaTeX on Overleaf; that separate compiler was not run locally. Earlier portfolio/project URL checks returned HTTP 200; credential verification depth and job-page access limitations are recorded in the role guide.
