<div align="center">

# Erin Oh

**AI engineer who ships — deployed products, not prototypes.**

Computer vision · NLP · Multimodal · LLM agents · On-device AI<br/>
AI Engineer @ GE Appliances / Haier Korea R&D · Pangyo, Korea

</div>

---

## How I work

I'm an AI engineer at **GE Appliances / Haier Korea R&D**, working on computer vision, NLP and multimodal models for home appliances, and on LLM agents that have to keep behaving when a real person is standing in front of the machine.

Three things show up in everything I build.

**Speed is a design constraint.** [BuildMatch](https://buildmatch0.vercel.app) went from an empty repository to a deployed product in one sitting; [LoveAttach](https://loveattach.vercel.app) took fifteen hours from first commit to live. Small scope, sharp story, ship it — then iterate on what people actually touch.

**An LLM is one component, not the architecture.** In [Blindspot](https://blindspot-d4oq.onrender.com) the AST decides which lines are a risky fork in the road, and the model is only allowed to phrase the question. Ask a model to "find the important code" and you get a comprehension quiz that nobody finishes — so I don't ask it that.

**Build for specific people, not for a demo.** A reading club's book orders, dues and attendance; a barrier-free tourism chatbot for a four-person hackathon team; a relationship-counseling app. Real users with real complaints are the fastest feedback loop there is.

## Selected projects

| Project | What it does | Built with |
| --- | --- | --- |
| **[Blindspot](https://blindspot-d4oq.onrender.com)** <br/>_Wanted AI Championship 2026_ | Maps the parts of the code I merged that I can't explain, ranks the three that matter right now, and asks the question I'd be asked in review. Deterministic AST candidates, LLM-written questions, rubric-checked answers. Also runs as a GitHub Action PR gate. | Python · FastAPI · Docker · GitHub Actions |
| **Inmoonsa** · [live](https://inmoonsa.vercel.app) | Platform for a reading club: monthly book requests, a treasurer dashboard with Excel export for the bookstore order, reviews, meeting RSVPs, reading streaks. | Next.js 14 · TypeScript · Supabase |
| **BuildMatch** · [live](https://buildmatch0.vercel.app) | Marketplace matching construction crews with verified freelance specialists, with Gemini-assisted matching. Empty repo to deployed in one session. | React 19 · TypeScript · Supabase · Gemini |
| **LoveAttach** · [live](https://loveattach.vercel.app) | Relationship-counseling app, laid out for one-handed iPhone use from the first commit. | React · Vite · Gemini |
| **[PR-review workflow](https://github.com/eoh9/AI.Pr-review-reusable-workflows)** | A ~950-line reusable GitHub Actions workflow that reviews pull requests with GPT-4.1 and posts inline comments — dropped into any repo as-is. | GitHub Actions · OpenAI |
| **[Atti · 아띠](https://github.com/eoh9/k_html-Hackthon)** · [live](https://club-project-one.vercel.app) | Barrier-free tourism chatbot recommending accessible spots in Yongin. **Excellence Award, 2024 K-HTML Hackathon** — I owned the AI model training and data pipeline in a team of four. | Flutter · Dart · Python |
| **[mobileSAM on Android](https://github.com/eoh9/SAM_android_NCNN)** | Sample project running MobileSAM segmentation fully on-device on an Android phone. | C++ · MNN · OpenCV |

<sub>The repositories behind the client-facing builds above are private; the live links are open. Happy to walk through any of them.</sub>

## Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Models & on-device:** BERT-based NLP, image classification and segmentation, MobileSAM, TFLite / NCNN / MNN, OpenAI GPT, Google Gemini<br/>
**Also comfortable with:** FastAPI · Next.js · React · Flutter · Supabase · Vercel · Render · GitHub Actions

## Currently

- Making multimodal and on-device models smaller and more useful in appliances.
- Working out how to evaluate an LLM agent when the output is a sentence a person will read, not a number.

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/eoh9/eoh9/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/eoh9/eoh9/output/github-snake.svg" />
  <img alt="Contribution graph" src="https://raw.githubusercontent.com/eoh9/eoh9/output/github-snake.svg" />
</picture>

</div>
