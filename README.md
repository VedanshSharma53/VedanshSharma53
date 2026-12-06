# Vedansh Sharma

<img align="right" width="320" src="./20260529_102453.jpg" alt="Vedansh Sharma on a hilltop" />

FDSE intern at the **Hyderabad Metropolitan Water Supply & Sewerage Board (HMWSSB)**, where I lead a team of interns building two systems used by the board's officials. Computer Science student at MLR Institute of Technology, Hyderabad, graduating in 2027.

I mostly work with **React, TypeScript, FastAPI and PostgreSQL**, and I like the parts of a project that come after the demo: access control, audit trails, deployment and the bug that only shows up in production.

[Portfolio](https://vedanshsharma.me) · [Résumé](https://vedanshsharma.me/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/vedansh-sharmaa/) · [svedansh0302@gmail.com](mailto:svedansh0302@gmail.com)

<br clear="right" />

## Now: HMWSSB (Jan 2026 – present)

Both systems run on government servers: on-premise GPU machines with DNS through the State Data Center, audited (VAPT). The code is private, so here is what they do.

**GDWSS operations portal** · React, TypeScript, FastAPI, PostgreSQL
- Planned the architecture for the Godavari Drinking Water Supply Scheme portal and wrote about half of its 471 commits.
- Command centre for senior officials: water supplied (MGD), energy per MGD and open critical faults, from hourly readings logged by shift staff.
- Daily water ledger: 8 forms for reservoir levels, inflows and drawls, with a draft → submitted → verified workflow and an audit trail.
- Access control for 200 users: 7 roles scoped by phase, unit and subunit, plus TOTP two-factor login.
- Deploys itself: a scheduled task pulls the `prod` branch every 3 minutes, rebuilds the frontend into IIS, restarts the FastAPI service and checks its health.

**Revenue dashboard** · FastAPI, PostgreSQL, Chart.js
- Bills and payments sync nightly; officers drill down from municipal corporation to zone, division, circle and ward.
- Fixed a production stall where an idle database session held a lock on the reporting view for 25 hours.

## Before: WealthEra FinTech (Apr – Sep 2025)

- OCR pipeline for 100+ portfolio documents a day, cutting manual data entry by about 80%.
- Semantic search over financial documents: lookup time went from 115 s to 30 s.

## Projects

| Project | What it does | Built with |
| --- | --- | --- |
| [KisaanSeva](https://github.com/VedanshSharma53/Kisaan-Setu-Fair-Trade-Fresh-Produce) · [live](https://kisaansevaprod.vercel.app/) | Farmers list crops on a map; buyers pay through Razorpay | Node.js, Express, MongoDB, Mapbox |
| [Document RAG chatbot](https://github.com/VedanshSharma53/KD-83) | Answers questions from uploaded PDFs and DOCX files | FastAPI, Milvus, AWS, Docker, GitHub Actions |
| [Vehicle damage detection](https://github.com/VedanshSharma53/DMG-DTN) | Finds new dents and scratches by comparing before and after videos | YOLO, OpenCV |
| [DecisionFlow](https://github.com/VedanshSharma53/decisionflow) | Tracks the decisions made in meetings | React, Socket.IO, Claude API |
| [RFPilot](https://github.com/VedanshSharma53/RFPClient) | Drafts RFP sections from SharePoint files | FastAPI, Milvus, OpenAI |
| [WebGen](https://github.com/VedanshSharma53/webgen) | Generates websites from a prompt | FastAPI, Next.js |

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,js,react,nextjs,tailwind,fastapi,nodejs,express,postgres,mongodb,prisma,docker,githubactions,aws,linux,git,tensorflow,opencv&perline=10" alt="Python, TypeScript, JavaScript, React, Next.js, Tailwind, FastAPI, Node.js, Express, PostgreSQL, MongoDB, Prisma, Docker, GitHub Actions, AWS, Linux, Git, TensorFlow, OpenCV" />
</p>

Also: SQL, Java, C++, Socket.IO, Milvus, Sentence Transformers, YOLO, Google Vision OCR, IIS, NSSM.

## Wins

- **1st, Web Mania 2.0** (40+ teams, 48 hours). Built a [placement portal](https://github.com/VedanshSharma53/Placements-Platform) for the college; won a cash prize and an internship offer.
- **1st, Innovation Challenge** (160+ participants). Built a [project](https://github.com/VedanshSharma53/Micro-Projects) the college administration adopted, used by 600+ students.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=VedanshSharma53&theme=dark&hide_border=true&background=0D1117" />
    <img src="https://streak-stats.demolab.com?user=VedanshSharma53&hide_border=true" alt="GitHub contribution streak" />
  </picture>
</p>
