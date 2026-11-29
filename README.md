<div align="center">
  <img src="assets/typing-header.svg" width="860" alt="Yassine Ben Kacem"/>
</div>

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-yacinbenkacem.me-050705?style=for-the-badge&logo=firefoxbrowser&logoColor=8FFF52&labelColor=11160F)](https://yacinbenkacem.me/)
[![GitHub](https://img.shields.io/badge/GitHub-YACINBK-050705?style=for-the-badge&logo=github&logoColor=FFFFFF&labelColor=11160F)](https://github.com/YACINBK)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yassine%20Ben%20Kacem-050705?style=for-the-badge&logo=linkedin&logoColor=0A66C2&labelColor=11160F)](https://www.linkedin.com/in/yassine-ben-kacem/)
[![Email](https://img.shields.io/badge/Email-PFE%20from%20Feb%202027-050705?style=for-the-badge&logo=gmail&logoColor=8FFF52&labelColor=11160F)](mailto:yacinbenkacem19@gmail.com)

</div>

<br/>

<div align="center">
  <img src="assets/hero-runtime-panel.svg" width="860" alt="AI engineer and final-year Software Engineering student at ENISO: secure, fast and proven AI systems"/>
</div>

<br/>

<div align="center">
  <img src="assets/expertise-panel.svg" width="860" alt="Agentic AI and RAG, AI security and evaluation, streaming and systems design, resilient automation"/>
</div>

<br/>

<div align="center">
  <img src="assets/results-panel.svg" width="860" alt="Measured results: 0 of 280 access violations, 46% less context, 110 API calls matched to the original, 268 MiB streamed in 9 MB"/>
</div>

<br/>

<div align="center">
  <img src="assets/projects-panel.svg" width="860" alt="Featured projects"/>
</div>

<!-- Each complete card is its own link; SVG-internal links do not work in README images. -->
<p align="center">
  <a href="https://github.com/YACINBK/Vertx_ECDTFWK"><img src="assets/project-tutor.svg" width="280" alt="AI Tutor Platform — View repository"/></a>
  <a href="https://github.com/YACINBK/Agentic_Rag_Assistant"><img src="assets/project-rag.svg" width="280" alt="Secure Role-Aware RAG Assistant — View repository"/></a>
  <a href="https://github.com/YACINBK/ux-insight-platform"><img src="assets/project-ux-insight.svg" width="280" alt="UX Insight Platform — View repository"/></a>
</p>

<details>
<summary><strong>Inside the projects — what I built and why it matters</strong></summary>

**[AI Tutor Platform: four-service re-architecture](https://github.com/YACINBK/Vertx_ECDTFWK) · 2026**

An AI tutoring app that streams step-by-step lessons live, rebuilt from the open-source LearnHarness tutor as four separately developed Java services: agent backend, public streaming layer, gateway, and learner-profile store. My part was the engineering around the seams: the public streaming layer, the web and desktop front-end connection, and the integration of all four services across four machines. The approach: design for failure first (backpressure, circuit breakers, graceful shutdown), prove behaviour against a reference instead of assuming it, secure the public edge, and enforce the architecture with tests. A **268 MiB stream is held in about 9 MB of memory** with 2.6 ms added per frame, and stalled streams never slow other users. Fidelity is proven, not assumed: **110 API calls compared against the original app**, 90 automated tests, and tests verified to fail when retry, circuit-breaker or shutdown logic is removed. A written review of my first version found and fixed **18 defects (4 critical)**, each pinned by a test.

**[Secure Role-Aware RAG Assistant](https://github.com/YACINBK/Agentic_Rag_Assistant) · White Cape Technologies, 2026**

An internal assistant for company knowledge and codebases. A nine-node LangGraph workflow retrieves, reranks, checks relevance, and streams cited answers. Keycloak permissions are enforced inside retrieval, and inference runs locally with Ollama. Evaluation showed **zero authorization violations across 280 audited retrievals** and **46% less context while preserving direct-evidence recall** on the evaluation set. Probing the faithfulness check also exposed a lexical-overlap blind spot, captured as a regression test.

**[UX Insight Platform](https://github.com/YACINBK/ux-insight-platform) · White Cape Technologies, 2025**

Turns screenshots and interaction data into evidence-backed UX reports. Combines UI detection, OCR, and ChromaDB retrieval with provider-agnostic inference. Angular, Spring Boot, and FastAPI handle the interface and services, with asynchronous jobs and Keycloak authentication.

**[Agentic Video Production Pipeline](https://github.com/YACINBK/content-automation) · 2026**

Runs video production end to end with Python, Playwright, FFmpeg, Whisper, and voice-cloning TTS. Inspects completed work before each step, reformulates rejected generations, and resumes after interruption. Selector fallbacks and retries make browser steps more resilient.

**Also built:** [QuickFlow](https://github.com/TaherBenAfia/quickflow) (Spring AI, Keycloak OIDC with Google/Microsoft federation and MFA), [AI image vectorization](https://github.com/YACINBK/image-vectorization). **Also building:** MCP tools and planner–generator–evaluator workflows for daily development.

</details>

<br/>

<div align="center">
  <img src="assets/philosophy-ticker.svg" width="860" alt="Philosophy"/>
</div>

<br/>

<div align="center">
  <img src="assets/tech-stack-banner.svg" width="860" alt="Tech Stack"/>
</div>

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,java,ts,js,c,cpp&theme=dark&perline=6" alt="Languages"/>
</div>

<div align="center">
  <img src="https://skillicons.dev/icons?i=fastapi,spring,angular,react,nextjs,electron,pytorch,tensorflow&theme=dark&perline=8" alt="Frameworks and AI"/>
</div>

<div align="center">
  <img src="https://skillicons.dev/icons?i=postgres,redis,docker,git,linux,github&theme=dark&perline=6" alt="Data and Infrastructure"/>
</div>

<br/>

<div align="center">
  <img src="assets/analytics-banner.svg" width="860" alt="GitHub Analytics"/>
</div>

<p align="center">
  <img src="https://img.shields.io/github/stars/YACINBK?style=for-the-badge&label=Stars&color=8FFF52&labelColor=050705" alt="GitHub Stars"/>
  <img src="https://img.shields.io/github/followers/YACINBK?style=for-the-badge&label=Followers&color=8FFF52&labelColor=050705" alt="GitHub Followers"/>
  <!-- Keep this counter remote: saving it in the scheduled SVGs would count workflow fetches instead of README image loads. -->
  <img src="https://komarev.com/ghpvc/?username=YACINBK&amp;label=Profile%20views&amp;color=8FFF52&amp;style=for-the-badge" alt="Profile views" title="Approximate counter of badge loads, not unique visitors; caching can affect counts"/>
</p>

<p align="center">
  <img src="assets/generated/github-metrics.svg" width="860" alt="Public GitHub repositories, stars, and followers; last successful refresh shown in the panel"/>
</p>

<p align="center">
  <a href="https://github.com/YACINBK#year-list-container"><img src="assets/generated/activity-graph.svg" width="860" alt="Weekly GitHub contributions over the past year"/></a>
</p>

<br/>

<div align="center">
  <a href="mailto:yacinbenkacem19@gmail.com"><img src="assets/closing-cta.svg" width="860" alt="Open to a 6-month final-year internship from February 2027 in AI engineering, secure backends and systems design"/></a>
</div>
