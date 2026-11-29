# portfolio-salesforce

Hi, I'm Rida Najjari, a Salesforce Consultant in Paris working as a developer, administrator and business analyst. I turn business needs into specs, then build and deploy solutions that hold up in production: Lightning Web Components, Apex and Flow on Sales Cloud and Service Cloud at Vulcain Engineering Group, after nearly two years as a Salesforce Consultant on Service Cloud at Dell Technologies. I hold 3 Salesforce certifications: Platform Administrator, Platform App Builder and Platform Foundations.

This repo is the code of my personal website. I wanted one place where a recruiter or a tech lead can quickly see my background and open the code of the Salesforce projects I've built, instead of only reading a PDF.

**You can visit it here: [rida-najjari.netlify.app](https://rida-najjari.netlify.app/)**

![Home page](docs/screenshot-hero.png)

## What's on the site

- A short intro that says what I do in one headline and one paragraph, with a 3D cloud that follows the mouse and a button to download my CV
- A light and a dark theme. The site follows your device setting and remembers your choice if you switch

![Home page in the light theme](docs/screenshot-hero-light.png)

- An About section with a few numbers and how I work
- My experience (Vulcain Engineering Group, Dell Technologies, Sofrecom), shown as a timeline that scrolls sideways on desktop, and my education (Institut F2i, EMSI, Lycée Technique de Settat)
- A live demo: two of my Apex projects replayed in the browser on a screen that looks like Salesforce Lightning, with the same rules as the Custom Metadata in the repos and sample data only

![Live demo section](docs/screenshot-demo.png)

- My Salesforce projects, with filters, a short case study for each one and a link to its GitHub repo
- My 3 certifications and my skills, grouped by area
- A "Book a call" window to propose a day and a time
- A contact form that sends the message straight from the page, plus my email and LinkedIn
- A command menu (Ctrl + K) to jump to any section

The whole site works in English and French. I work in France, but I also wanted it readable for international teams, so there's an EN / FR switch in the menu.

![Projects section](docs/screenshot-projects.png)

## My Salesforce projects

These are the projects shown on the site. Each one has its own repo with the code, tests and a README explaining the business need.

| Project                                                                                 | Description                                                                                                                                                                                                                                                                                                                                                             |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [case-escalation-automation](https://github.com/ridanajjari/case-escalation-automation) | Hourly Batch Apex that raises the priority of open Cases breaching their SLA. Thresholds are in Custom Metadata and age is measured from the last escalation, so a Case is not escalated twice in a row. Chatter post and owner email only for updates that succeeded. 15/15 Apex tests passing (CaseEscalationBatch 88%, CaseEscalationScheduler 100%).                |
| [lead-auto-assignment](https://github.com/ridanajjari/lead-auto-assignment)             | Before-save Lead trigger that assigns owners from Custom Metadata rules (industry and country, most specific first) to a user or a Lead queue, resolved in bulk. Missing or inactive assignees are skipped instead of throwing. 15/15 Apex tests passing, including a 200-lead bulk test (LeadAssignmentHandler 93%, LeadAssignmentTrigger 100%).                       |
| [lwc-kpi-dashboard](https://github.com/ridanajjari/lwc-kpi-dashboard)                   | Lightning Web Component showing five sales and service KPIs, loaded with `@wire` and refreshed with `refreshApex`. Apex controller uses `WITH USER_MODE`. 7/7 Apex tests passing (KpiDashboardController 100%) and 5 Jest tests.                                                                                                                                        |
| [salesforce-api-integration](https://github.com/ridanajjari/salesforce-api-integration) | Apex callout to OpenWeatherMap through a Named Credential, with the API key in a protected custom setting entered in Setup (not stored in code or the repo), typed JSON parsing, and a Queueable plus a Flow-invocable action for bulk updates. 18/18 Apex tests passing with `HttpCalloutMock` (WeatherService 97%, WeatherSyncQueueable 96%, WeatherSyncAction 100%). |
| [admin-flow-toolkit](https://github.com/ridanajjari/admin-flow-toolkit)                 | Five Flows, shipped as Draft with fault paths: welcome email, 48h approval reminder, duplicate-email check, Case auto-close via a scheduled path, and Lead inactivity alerts. The committed XML was deployed to and retrieved from an org at API 68.0.                                                                                                                  |

Test results and coverage were measured in a Salesforce Developer Edition org at API 68.0 on 2026-11-12. Each repo's README has a Testing section with the details.

## How I built it

React 18 with Vite, Tailwind CSS for styling, Framer Motion for the animations, three.js for the 3D cloud and lucide-react for icons. There's no backend of my own: the contact form is handled by Netlify Forms, which emails me each message.

The content lives in plain data files: the texts in both languages in `src/i18n/`, and experience, projects, case studies and skills in `src/data/`. The sections themselves are in `src/components/`, so when something changes in my career I only edit the data files. The colours of both themes are defined once in `src/index.css`. `npm run lint` runs ESLint and `npm run format` runs Prettier. The CV you download from the site is `public/Rida_Najjari_CV.pdf`.

Animations are switched off for visitors whose device asks for reduced motion. I checked the layout on phone and desktop sizes. On mobile it looks like this:

<img src="docs/screenshot-mobile-fr.png" alt="Mobile version in French" width="280" />

## Running it locally

```bash
npm install
npm run dev
```

Then open http://localhost:5173. `npm run build` creates the production version in `dist/`. The contact form only sends messages on the deployed site, because Netlify does the sending.

I host the site on Netlify at [rida-najjari.netlify.app](https://rida-najjari.netlify.app/). The build settings are in `netlify.toml`, and every time I push to `main` the site updates on its own.

## Contact

If you're hiring for a Salesforce consultant, developer or admin role, I'd be happy to talk.

- Website: [rida-najjari.netlify.app](https://rida-najjari.netlify.app/)
- Email: najjaririda6@gmail.com
- LinkedIn: [linkedin.com/in/rida-najjari](https://www.linkedin.com/in/rida-najjari)
