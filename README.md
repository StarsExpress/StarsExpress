# 💡 Hi Everyone~I am Yuan Jack Yao
#### You can call me Yuan, Jack, or any of these 7 __nonempty__ "subsequences" 😄

[![Portfolio](https://img.shields.io/badge/🏔️Faraway's_Way-Portfolio-red?style=for-the-badge&logo=github-pages&logoColor=white)](https://starsexpress.github.io/Faraway-s-Way/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/Yuan-Jack-Yao)
[![Email](https://img.shields.io/badge/Email-yyao411@gatech.edu-7C3AED?style=flat&logo=gmail&logoColor=white)](mailto:yyao411@gatech.edu)

---

## 🔌 Plugins: The Makeup Kit 💄

Four agent plugins, each a layer that goes on before a repo meets the outside world.

<table>
<tr>
<td width="50%" valign="top">
<p align="center"><a href="https://github.com/StarsExpress/Contour"><img src="https://raw.githubusercontent.com/StarsExpress/Contour/main/assets/logo.png" width="120" alt="Contour logo"></a></p>
<h3 align="center"><a href="https://github.com/StarsExpress/Contour">🎛️ Contour</a></h3>
<p align="center"><b>Version control policy &amp; checker: decide the commit, branch, PR and merge style once.</b></p>
<ul>
<li>One TOML policy, read by humans, by <code>contour check</code> in CI and by the skill before an agent's first commit.</li>
<li>Reports every departure from the policy, and never blocks an agent.</li>
<li><code>contour init</code> writes the policy, skill copies and PR template in one step.</li>
</ul>
<p><b>Platforms:</b> DeepSeek Harness • Claude Code • Python Package • <a href="https://github.com/StarsExpress/Contour/releases/tag/v1.1.0">v1.1.0</a></p>
</td>
<td width="50%" valign="top">
<p align="center"><a href="https://github.com/StarsExpress/Primer"><img src="https://raw.githubusercontent.com/StarsExpress/Primer/main/assets/logo.png" width="120" alt="Primer logo"></a></p>
<h3 align="center"><a href="https://github.com/StarsExpress/Primer">🧴 Primer</a></h3>
<p align="center"><b>Files leak guard: ship only the subdirectories you meant to, from a private repo.</b></p>
<ul>
<li>Fails closed: no policy, unknown key or missing target is an error, never a pass.</li>
<li>Catches byte-identical copies of private files and planted canary tokens in the artifact.</li>
<li>Stop gate blocks once per change when a check fails.</li>
</ul>
<p><b>Platforms:</b> Claude Code • Python Package</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<p align="center"><a href="https://github.com/StarsExpress/Blusher"><img src="https://raw.githubusercontent.com/StarsExpress/Blusher/main/assets/logo.png" width="120" alt="Blusher logo"></a></p>
<h3 align="center"><a href="https://github.com/StarsExpress/Blusher">🖌️ Blusher</a></h3>
<p align="center"><b>Python code style, format and names regulator.</b></p>
<ul>
<li>Six rules that neither Ruff nor Black can express, such as <code>statement-wall</code> and <code>abbreviation</code>.</li>
<li>Complements Ruff: Ruff keeps formatting, Blusher checks whether code reads the way it should.</li>
<li>Stop hook checks the files the session wrote.</li>
</ul>
<p><b>Platforms:</b> DeepSeek Harness • Claude Code • Python Package • <a href="https://github.com/StarsExpress/Blusher/releases/tag/v1.0.0">v1.0.0</a></p>
</td>
<td width="50%" valign="top">
<p align="center"><a href="https://github.com/StarsExpress/Eyeliner"><img src="https://raw.githubusercontent.com/StarsExpress/Eyeliner/main/assets/logo.png" width="120" alt="Eyeliner logo"></a></p>
<h3 align="center"><a href="https://github.com/StarsExpress/Eyeliner">💡 Eyeliner</a></h3>
<p align="center"><b>PDF autograder: the rubric is the line, every score carries its evidence.</b></p>
<ul>
<li>Refuses a score the rubric cannot express, and a score without evidence.</li>
<li>A group report is graded once, keyed by the hand-in, so members never disagree.</li>
<li>Reads and fills the Canvas gradebook CSV, and writes per-student reports.</li>
</ul>
<p><b>Platforms:</b> DeepSeek Harness • Claude Code • Python Package</p>
</td>
</tr>
</table>

---

## 📚 Hobbies ➡️ Products 🏹

| Logo | Product | Highlights | Built With |
|:----:|---------|------------|------------|
| <a href="https://www.lines-shines.com"><img src="https://raw.githubusercontent.com/StarsExpress/LinesShines/main/frontend/images/lines_shines_logo.png" width="96" alt="LinesShines logo"></a> | [🏈LinesShines • 鋒光](https://www.lines-shines.com)<ul><li>NFL & NCAAF metrics app</li><li><a href="https://github.com/StarsExpress/LinesShines/blob/main/PWA.md">iOS • Android • macOS • Windows</a></li><li><a href="https://github.com/StarsExpress/LinesShines">Repo</a></li></ul> | <ul><li>Every percentile funnels through one competition-ranking function, computed only within the same season, threshold and exact position.</li><li>Network-first service worker with a 3 s timeout fallback that never caches `/api/` routes.</li><li>CI gate runs browser tests in parallel cloud sandboxes, on top of pytest and JS tests.</li></ul> | Python • FastAPI • SQLAlchemy • PostgreSQL • JavaScript • Plotly • html2canvas • Pytest • Playwright • Railway |
| <a href="https://www.jack-s-onlineblackjack.com"><img src="assets/monkeyjob-logo.png" width="96" alt="MonkeyJOB logo"></a> | [🎰MonkeyJOB: Jack's Online Blackjack](https://www.jack-s-onlineblackjack.com)<ul><li>Casino-style Blackjack</li><li><a href="https://github.com/StarsExpress/MonkeyJOB/blob/main/PWA.md">iOS • Android • macOS • Windows</a></li><li><a href="https://github.com/StarsExpress/MonkeyJOB">Repo</a></li></ul> | <ul><li>Split rules cap at 3 splits (4 hands), with hand processing, judging and tracking in separate modules.</li><li>Per-player server sessions; a background loop evicts sessions idle for 30 minutes.</li><li>Unit, component and integration tests, each with its own CI workflow.</li></ul> | Python • FastAPI • JavaScript • CSS • HTML • Pytest • GitHub Actions • Railway |
| <a href="https://starsexpress.github.io/SkyHorse/"><img src="assets/skyhorse-logo.png" width="96" alt="SkyHorse logo"></a> | [🏇天码行空 • SkyHorse](https://starsexpress.github.io/SkyHorse/)<ul><li>Chinese-English bilingual DSA tech blog: 27 LeetCode Hard tutorials</li><li><a href="https://github.com/StarsExpress/SkyHorse">Repo</a></li></ul> | <ul><li>Python generators build the problem index and sidebar from the docs tree.</li><li>English and Simplified Chinese locales, with LaTeX rendered through KaTeX.</li><li>Each tutorial ships Python and C++ solutions plus an efficiency chart.</li></ul> | Docusaurus • React • TypeScript • KaTeX • Python • C++ • GitHub Actions |

---

## 🧸 Experiences So Far 🛤️

#### 🖥️ At Companies

* Prev. Summer DS III Intern @ Walmart
  - Sam's Club AI Acceleration Team
  - Agentic AI Infra & Platform
  - Vision Intelligence: E2E System, RAG

* Former Full-time Junior DS @ SUEZ
  - Smart & Environmental Solutions (SES) China
  - Client-facing product delivery
  - NLP | Time Series | DBSCAN | Linux

#### 🏫 At Georgia Tech

* Graduate TA — CS 6604 Conversational AI
  - Voice Agent: EOS → ASR → LLM → TTS of 4% ASR word error rate
  - TTFA: p50 ≤ 275 ms & p95 ≤ 417 ms vs. 800 ms benchmark
  - Plugins: files leak guard | loops stop-hook gate | sandbox test
  - AI Harness: designed auto evals to separate submissions quality
  - RAG with cross-session memory | LoRA SFT | DPO

* School of Computational Science & Engineering

---

## 🍎 Open Source Contributions 🍇

| Product | Role | Repo | Contributions |
|--------|-------------|----------|----------|
| [Code Puppy](https://code-puppy.dev) | Coding Agents | [880⭐, 297🍴](https://github.com/mpfaffenberger/code_puppy) | [Merged PRs](https://github.com/mpfaffenberger/code_puppy/pulls?q=is:pr+author:StarsExpress+is:merged):<ul><li>Cut down idle CPU wake-ups by 88.5% for Agent-UI communications.</li><li>Discovered and added missing thread lock for user responses.</li><li>Restored silently-dropped Gemini config.</li><li>Unified tools' drifted file-read process.</li><li>Aligned 20+ inconsistent config parser calls.</li></ul>
| [Pydantic AI](https://pydantic.dev/pydantic-ai) | Agentic AI Framework | [21.1K⭐, 3.1K🍴](https://github.com/pydantic/pydantic-ai) | [Merged PRs](https://github.com/pydantic/pydantic-ai/pulls?q=is%3Apr+state%3Amerged+author%3AStarsExpress): unified API errors handling pattern across Google & Cohere embedding models by extracting shared context managers.
| [LeetCode Wiki](https://leetcode.doocs.org/en/) | DSA Library | [36.8k⭐, 9.5k🍴](https://github.com/doocs/leetcode) | [Added 8 optimal solutions and tutorials](https://github.com/doocs/leetcode/pulls?q=is:pr+author:StarsExpress+is:merged) for hard problems.
| [The Algorithms](https://the-algorithms.com) | Algorithms Tutorials | [226k⭐, 51.3k🍴](https://github.com/TheAlgorithms/Python) | [Generalized optimal Kth next greater element method](https://thealgorithms.github.io/Python/autoapi/data_structures/stacks/kth_next_greater_element/index.html) at $O(k \times n)$ time complexity.

---

## 🧑🏻‍💻 Tech Bag 🛠

#### 🪄 Agents & LLMs

[![🪄 Gen AI & ML](https://skillicons.dev/icons?i=pytorch,python,tensorflow)](https://skillicons.dev)

Also: Harness • Loops • Plugins • RAG • SFT • DPO • Hugging Face • Keras

#### 🏎️ Automation & CI/CD

[![🏎️ Automation & CI/CD](https://skillicons.dev/icons?i=github,bitbucket,linux,docker,kubernetes)](https://skillicons.dev)

#### ☁️ Cloud & Data Platforms

[![☁️ Cloud & Data Platforms](https://skillicons.dev/icons?i=azure,aws,gcp)](https://skillicons.dev)

#### 🛢️ Databases & C++

[![🛢️ Databases & C++](https://skillicons.dev/icons?i=cassandra,mysql,postgres,cpp)](https://skillicons.dev)

Also: Milvus

#### 👀 Web & Visualization

[![👀 Web & Visualization](https://skillicons.dev/icons?i=fastapi,javascript,css,html,flask)](https://skillicons.dev)
