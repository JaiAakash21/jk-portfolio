# Jai Aakash S · Engineering portfolio

The Next.js portfolio for [www.jaiaakash.xyz](https://www.jaiaakash.xyz). The homepage features an interactive walkthrough of RelayForge’s recorded Kafka outage test. It also includes ten statically generated project case studies, internship experience, education and a downloadable résumé.

## Run locally

Use the Node version in `.nvmrc` and the committed npm lockfile.

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000).

## Verify and deploy

```sh
npm run lint
npx tsc --noEmit
npm run build
npm start
```

The GitHub Actions workflow runs installation, lint, type checking and a production build for pushes and pull requests. Use the existing Vercel project with the Next.js preset and the repository root as its root directory. The site requires no environment variables, database or API keys. A standard Node host can serve the same production build with `npm start`.

## Update content

- `src/lib/projects.ts` contains the case studies, source links and featured project selection. New slugs automatically generate a detail page, a share image and a sitemap entry.
- `src/lib/profile.ts` contains skills, education, achievements and work history.
- `src/lib/site.ts` contains the canonical origin, contact links and navigation.
- `src/components/DeliveryTrace.tsx` contains the illustrative replay of the recorded recovery test. It runs entirely in the browser.
- `public/JaiAakash_S_Resume.pdf` is the résumé served by every download link.
- `resume/Jai_Aakash_S_Resume.tex` is the complete Overleaf-ready backend LaTeX source. [Resume editing and evidence notes](resume/README.md) document verified claims, training credentials and compilation steps. The role-specific revision selects the credentials and project evidence relevant to each application; the evidence register retains additional training for future tailoring.
- [Role-specific resume pack](resume/README.md) includes seven one-page versions: Software Developer, Full-Stack, Frontend/React, backend, AI/GenAI, workflow automation/API integration and ML/computer vision, with standalone LaTeX and PDFs. The [role guide](resume/ROLE_GUIDE.md) records research, matching projects/credentials and honest skill gaps. The portfolio's default download remains the backend version.

## Project demos

- [CareBridge](https://web-production-fa225239.up.railway.app/login) presents synthetic care plans in a read-only public demo using the offline extractor. Its case study distinguishes the current MySQL team application from Jai's earlier Firestore contribution and links the public source repository.
- [Bike Share Shift Planner](https://rap-bike-share-shift-planner.streamlit.app/) compares next-day rental forecasts and explains crew preparation windows. The project register links its source and reports the recorded chronological holdout result, rather than implying live station forecasts.
- [CheckMate](https://jai-checkmate-local.belovedbaton2.chatgpt.site/) is a free, same-device two-player chess demo. The repository also contains the Socket.IO multiplayer application, which needs a running server.
- [FraudLens](https://jaiaakash21.github.io/acentra-Goodfellas/) is a free, browser-hosted reviewer console using sample transactions. Live fraud scoring and persistence need its FastAPI service.
- Case studies show a live demo only when a working public deployment exists. Projects that depend on unavailable credentials, datasets, or server infrastructure retain their source links without implying they are hosted.

## Visual design

The desktop masthead pairs Jai’s introduction with the interactive RelayForge assembly. Featured projects and archive entries expose available demos directly. Case studies pair each project summary with its system drawing and open the narrative with Jai’s contribution.

The copper monogram introduces the biography. A toolkit register connects technologies to RelayForge, and a timeline presents the internships alongside education and awards. The contact band groups email, copy and résumé actions. The footer holds site navigation and external profiles.

The introduction recedes into a stack of illustrated project covers. Copper, sage and graphite distinguish the projects as each cover slides over the previous one. Short screens and reduced-motion settings use a normal list. Keyboard focus also releases the stack so each focused action is visible.

Scrolling changes the perspective of the RelayForge assembly, inks the featured project schematics from left to right and traces the internship timeline. These effects use native CSS view timelines. Reduced-motion settings and browsers without view timeline support get the complete static drawings and the same controls.

Licensed under the [MIT License](LICENSE).
