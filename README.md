<div align="center">

<img src="assets/banner.svg" alt="Amir Inbar · Backend Engineer · Distributed Systems & AI" width="100%">

<a href="https://github.com/Amir-Inbar"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=22D3EE&center=true&vCenter=true&width=620&lines=Backend+engineer+%40+Proofpoint;Java+%2F+Spring+%C2%B7+Redis+%C2%B7+AWS;Building+infrastructure+for+LLM+systems;Python+on+the+side%2C+shipped+end+to+end" alt="Typing animation: Backend engineer at Proofpoint; Java / Spring, Redis, AWS; Building infrastructure for LLM systems; Python on the side, shipped end to end"></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amirinbar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amirinbar/)
![Tel Aviv](https://img.shields.io/badge/based_in-Tel_Aviv-7c5cff)

</div>

## Hey, I'm Amir 👋

I'm a backend engineer in Tel Aviv. At **Proofpoint** I build Java/Spring
services with Redis and AWS, and work on systems that put LLMs into production.

Outside work I like owning a problem end to end: the API, the data layer, the
tests, the container and the deploy pipeline. Lately that means LLM
infrastructure, the unglamorous parts that make AI features reliable and
affordable, plus small tools that remove friction from my own day.

## What I'm into

- **LLM systems in production:** rate limiting, caching, fallback between providers, usage and cost visibility
- **Distributed systems:** staying correct under concurrency and partial failure
- **AI agents and automation:** MCP servers, workflow automation, letting models call real tools safely
- **Developer experience:** small, sharp tools; clear docs; CI that proves things work

## Things I've built

<img src="assets/llm-gateway-flow.svg" alt="Animated diagram: a request flows from the client through llm-gateway's rate limiter, cache and router to a primary LLM, falling back to a secondary one" width="100%">

**[llm-gateway](https://github.com/Amir-Inbar/llm-gateway)** · Python · FastAPI · Redis · Postgres · Helm<br>
An OpenAI-compatible gateway in front of LLM providers. It does per-key token-bucket rate limiting (an atomic Redis Lua script), caching for deterministic requests, and fallback with circuit breakers, plus usage accounting and Prometheus metrics. It's deployed to Kubernetes in CI on every PR, and the design trade-offs are written up as ADRs.

**[screenhop](https://github.com/Amir-Inbar/screenhop)** · Swift · macOS<br>
One shortcut moves the focused window, even a native Full Screen one, to another monitor. It has a pure, unit-tested core behind protocols and verifies every Full Screen step instead of sleeping and hoping.

**[feedly](https://github.com/Amir-Inbar/feedly)** · React · TypeScript<br>
A social feed with debounced infinite scroll, instant client-side likes, and impression tracking via IntersectionObserver.

**[leetcode-solutions-hub](https://github.com/Amir-Inbar/leetcode-solutions-hub)** · JavaScript<br>
Interview problems I've worked through, from binary search to implementing Promise.

## Tech I work with

| | |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=java,python,ts,js,swift" height="36" alt="Java, Python, TypeScript, JavaScript, Swift"> |
| **Backend** | <img src="https://skillicons.dev/icons?i=spring,fastapi,nodejs" height="36" alt="Spring, FastAPI, Node.js"> |
| **Data** | <img src="https://skillicons.dev/icons?i=redis,postgres,mongodb" height="36" alt="Redis, PostgreSQL, MongoDB"> |
| **Cloud / DevOps** | <img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,githubactions" height="36" alt="AWS, Docker, Kubernetes, GitHub Actions"> |
| **AI** | LLM-based services · OpenAI-compatible APIs · MCP · workflow automation |

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Amir-Inbar/Amir-Inbar/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Amir-Inbar/Amir-Inbar/output/github-snake.svg">
  <img alt="Contribution graph snake animation" src="https://raw.githubusercontent.com/Amir-Inbar/Amir-Inbar/output/github-snake.svg">
</picture>

<div align="center">
<sub>Always happy to talk about LLM infrastructure, distributed systems, or a tool that should exist. Find me on <a href="https://www.linkedin.com/in/amirinbar/">LinkedIn</a>.</sub>
</div>
