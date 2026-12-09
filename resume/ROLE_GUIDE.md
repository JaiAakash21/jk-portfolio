# Role-specific resumes

Prepared 9 December 2026 from Jai's recorded contributions, project documentation, LinkedIn credentials and current employer role descriptions. All four versions use the same verified contact, education and employment facts. Project selection, bullet order, skills and credentials change by role.

## Which version to use

| Role | Source | Projects and emphasis | Relevant earned credentials |
|---|---|---|---|
| Backend / software engineering intern | [Existing main source](Jai_Aakash_S_Resume.tex) | RelayForge, CareBridge, FraudLens; Java/Python, APIs, transactions, messaging, failure recovery and tests | IBM Cybersecurity Fundamentals; Google Cloud Compute Basics skill badge |
| AI application / GenAI engineering intern | [AI/GenAI source](ai-genai/main.tex) | InfraMind internship retrieval/drafting; CareBridge review gates; bike-share evaluation; RelayForge reliability | Google Gemini/Imagen, AI Studio prototypes, speech/language APIs |
| Workflow automation / API integration intern | [Automation source](automation/main.tex) | CareBridge state transitions and approvals; RelayForge event-driven integrations; Python security-reporting CLI | UiPath Academy training; IBM Make Agentic AI Work for You; IBM SkillsBuild/BharatCares bootcamp |
| Applied ML / computer vision intern | [ML/vision source](ml-vision/main.tex) | Bike-share forecasting first, industrial defect inspection second; data cutoff, model selection, evaluation and error analysis | MANGO workshop/practical assessment; Google Gemini/Imagen skill badge |

PDFs are in [pdf/](pdf/). Each source is a standalone file: paste its complete contents into a blank Overleaf project's `main.tex` and use pdfLaTeX. There are no shared style files or external assets to upload. The existing main source stays the backend document in the current editor; the other three are separate projects requested by Jai.

## Planned credentials are separate

Jai selected **OCI Architect Associate** and the **full Hugging Face AI Agents Course** to complete. No completion or enrollment has been confirmed. A separate bottom line labels relevant study as **Planned learning -- not yet earned**. It is never mixed into the earned credential section or presented as in progress.

The requested drafts show that line. For applications where planned study adds little, change `\showplannedtrue` to `\showplannedfalse` and recompile. When a credential is actually earned, replace the relevant planned entry with its exact issued name, date and verification URL. Passing HF Unit 1 does not establish full-course completion. Until practical work is done, neither planned course adds new project claims or skills to these resumes.

## Research and selection rationale

These are role-family resumes, not applications to the companies below. Listings are examples of skills employers describe, not evidence that Jai meets a particular employer's location, graduation-year or work-authorization requirements. No application was submitted. Some source pages are indexed but inaccessible or expired; those limitations are explicit below.

### Backend

[Amazon's official student SDE guidance](https://www.amazon.jobs/content/en/career-programs/university/sde) identifies programming, data structures, algorithms and object-oriented design as core competencies and discusses building systems. The source was accessible via its redirect. The [indexed Software Dev Engineer Intern posting](https://amazon.jobs/en/jobs/10524610/software-dev-engineer-intern) also names Java/Python and CS fundamentals, but the detail page could not be opened during this review.

The backend resume therefore leads with delivered software and reproducible failure behavior, rather than a long tools list. RelayForge's outbox/retry/concurrency evidence is stronger than an introductory badge for this role. Certifications support that engineering evidence. This version is the recommended default for Jai's primary backend/SDE direction.

Interview prompts: explain the transaction boundary; at-least-once versus exactly-once; a conditional SQL delivery claim; worker leases; the difference between unit and real-container integration tests; personal CareBridge and FraudLens ownership.

### AI application / GenAI

The accessible [Enterpret Machine Learning Intern listing in Bengaluru](https://job-boards.greenhouse.io/enterpret/jobs/7723230003) describes retrieval/agent features, evaluation rubrics, testable Python, debugging system boundaries and substantial ownership. [Bosch's indexed GenAI quality internship](https://jobs.smartrecruiters.com/BoschGroup/744000158794999-extracurricular-internship-devops-genai-engineer-for-quality-f-m-div-) similarly mentions Python, APIs and microservices. The second listing was used only at search-summary level.

Jai's defensible AI evidence is InfraMind's LLM-assisted drafting with keyword/field matching and project evaluation work. That is not described as vector retrieval, fine-tuning, an agent benchmark or deployed autonomous AI. CareBridge shows workflow safety and review, not personal ownership of every AI component in team main. Google badges supply explicitly labeled lab exposure to Gemini, Imagen and Vertex AI.

Interview prompts: describe incident retrieval before generation; schema validation; false or unsupported output handling; a workflow versus an agent; why a temporal holdout differs from random splitting; what was personally implemented versus learned in a badge lab.

Gap: there is no independently verified completed HF final agent, vector-RAG evaluation or fine-tuning experiment. Those remain future learning opportunities, not resume claims.

### Automation

The indexed employer [Aumovio Application Automation Engineer Intern brief](https://jobs.aumovio.com/typo3temp/assets/tx_conjobs/pdf_export/REF6147G-p-7dc6460be9406ed842c5e4f7d64acf52-de-744000103638975.pdf) mentions applications/RPA and Python/Node.js/Java/UiPath; the PDF was not accessible when opened. [Singapore public-service Finance Process Automation internship](https://sggovterp.wd102.myworkdayjobs.com/en-US/publicservicecareers/job/SLA-REVENUE-HOUSE-LEVEL-11/intern_JR-10000036273) was indexed with UiPath script development and financial data handling. These are role-scope references, not India vacancy recommendations. The [Bosch Automation & AI Intern page](https://jobs.smartrecruiters.com/BoschGroup/744000157422450-automation-ai-intern-f-m-) explicitly said expired when opened, so it is not treated as an available opening.

The resume headline is **Workflow Automation & API Integration**. The implementation evidence is Python/Java workflow software: approvals, audit records, retries and reports. UiPath experience is labeled training. No UiPath Orchestrator deployment, unattended bot, production RPA or stakeholder savings is invented.

Interview prompts: state transitions and invalid transitions; authorized approval; audit events; retry boundaries; duplicate processing; structured JSON/CSV reporting; UiPath variables/control flow from training.

Gap: a concrete UiPath bot with exception handling and execution evidence would materially improve the fit for pure UiPath RPA positions. Until then, prioritize API/workflow automation internships over roles requiring independent production bot experience.

### ML / computer vision

The indexed employer [Simbe Robotics Computer Vision / Applied AI internship](https://jobs.lever.co/SimbeRobotics/d8e862ca-212d-4a88-af74-de400b0c6bf8) describes Python, developing/testing/evaluating vision solutions, dataset quality and error mining. Its detail page could not be opened. The accessible [Enterpret listing](https://job-boards.greenhouse.io/enterpret/jobs/7723230003) also supports the emphasis on evaluation, testability and debugging rather than model names alone. These are different ML subfields; the resume emphasizes Jai's actual forecasting and inspection work.

The bike-share source supports eight tuning settings, chronological validation before a December holdout, 670 observed hours, boosting MAE 53.62 versus 62.87 for the weekly baseline and boosting RMSE 86.24. The failure example is an observed Christmas peak-timing miss. These are historical dataset results, not live station-demand accuracy or a new run.

The industrial inspection repository supports ResNet18 features, Random Forest, product-view classes, heatmaps and PR-AUC analysis. It does not support a numeric accuracy claim in the resume, real-time inspection, defect segmentation or Grad-CAM; several are listed as future work in the source README.

Interview prompts: issue-time leakage; seasonal baselines; model selection versus holdout evaluation; MAE/RMSE tradeoffs; missed peaks; frozen feature extraction; why precision--recall matters; what a heatmap does and does not establish.

## Credential evidence and limits

| Credential | Source and verification depth |
|---|---|
| Google Gemini/Imagen badge | [Credly](https://www.credly.com/badges/e5624e59-c2fc-47d2-aa5c-abf7ea477394/public_url), previously read in the browser: JAI AAKASH S, issued 12 Sep 2026, foundational level and hands-on challenge-lab criterion. A skill badge, not Google Cloud Professional certification. |
| UiPath Associate Training | [Issuer record](https://credentials.uipath.com/db7d1610-858f-44d2-a0df-09083692da04), previously read: JAI AAKASH S, issued 15 Aug 2026, expires 15 Aug 2028. Exact title includes **Training**. |
| Google AI Studio, speech/language, compute badges; IBM Cybersecurity Fundamentals | Exact titles, dates and credential destinations read from Jai's signed-in LinkedIn certification section. Credly links are included. Direct web-tool reads were inaccessible in this review; no additional claims about their assessment formats are made. |
| IBM Make Agentic AI Work for You | Listed in the signed-in LinkedIn certification section, Jun 2026. Link points to that section; individual issuer record not separately verified. |
| MANGO workshop and IBM/BharatCares bootcamp | Existing placement evidence and original LinkedIn posts. Training/participation with project work, not professional certification or employment at IBM/IIT Madras. |

The [LinkedIn certification section](https://www.linkedin.com/in/jaiaakash21/details/certifications/) was reviewed earlier on 9 December. None of these resumes upgrades a badge, training diploma or participation certificate into a professional certification. Previously documented TANSAM AR/VR training remains in the evidence register; it was omitted from these four role-specific pages to preserve space for closer matches. Internship titles/dates, CGPA and contact facts remain based on existing verified records.

## Project sources

- [RelayForge](https://github.com/JaiAakash21/RELAYFORGE) and local `Placements/RelayForge/docs/TESTING.md`: historical local tests and controlled failure demos, not newly rerun in this resume task.
- [CareBridge personal branch](https://github.com/JaiAakash21/Acentra-Goodfellas-PS-2/tree/jk-branch): earlier Firestore contribution, distinct from the team's MySQL/LangGraph main application.
- [FraudLens contribution commit](https://github.com/JaiAakash21/acentra-Goodfellas/commit/5e29327c): integration/evidence mapping/reviewer changes/tests, not authorship of teammates' original engine.
- [Bike-share planner](https://github.com/JaiAakash21/rap-bike-share-demand-planner) and local README: exact forecasting protocol and recorded results.
- [Industrial inspection workflow](https://github.com/JaiAakash21/Industrial-Defect-Detection-Workflow): README fetched and read for this task; no real-time or accuracy claim added.
- [Security scanner](https://github.com/JaiAakash21/automated-web-security-scanner): existing portfolio project register documents HTTPS, six security headers, CORS and JSON/CSV export.

## Delivery checks

All four saved sources passed the built-in LaTeX compiler and were exported with Tectonic. Every final page was rendered and visually inspected. Text extraction, links, page bounds, metadata, planned-status wording and overflow warnings were checked. This verifies document integrity, not job eligibility or a guaranteed ATS score.

Before each application: read the actual job description, choose the closest version, remove irrelevant skills, keep supportable ownership, and rehearse every listed project. The ML and automation variants do not change Jai's primary placement direction unless he explicitly decides to do so.
