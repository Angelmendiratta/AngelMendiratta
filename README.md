<!-- Animated Header Banner -->
<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e293b,100:0ea5e9&height=200&section=header&text=Angel%20Mendiratta&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=CS%20Undergrad%20%E2%80%A2%20GPU%20Kernels%20(Triton)%20%E2%80%A2%20Cloud-Native%20AI&descAlignY=60&descSize=16" alt="Angel Mendiratta Banner" />
</div>

<!-- Typing Subtitle -->
<div align="center">
  <a href="https://github.com/Angelmendiratta">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=680&lines=Writing+Fused+GPU+Kernels+in+Triton+%26+PyTorch;Building+Cloud-Native+AI+Systems+on+AWS;Contributing+to+Open+Source+(OWASP);Exploring+ML+Systems+%26+Responsible+AI" alt="Typing SVG" />
  </a>
</div>

<!-- Quick Connect Badges -->
<p align="center">
  <a href="https://angelmendiratta.github.io/portfolio/">
    <img src="https://img.shields.io/badge/Portfolio-0ea5e9?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/m-angel">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:angelmendiratta6@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/Angelmendiratta?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Angelmendiratta&style=for-the-badge&color=0ea5e9&label=PROFILE+VIEWS" alt="Profile Views" />
</p>

---

### `$ whoami`

```python
angel = {
    "role": "AI Software Developer Intern @ Cloud Ladder Consulting",
    "education": "B.Tech Computer Science (2025–2029) @ IPS Academy",
    "currently_building": [
        "Fused GPU kernels in Triton & PyTorch (MatMul, LayerNorm, RMSNorm, Fused Cross-Entropy)",
        "Serverless conversational AI systems on AWS (Lex V2, Lambda, API Gateway, Bedrock)",
    ],
    "interests": ["ML Systems & GPU Performance", "Generative AI", "Open Source", "Civic Tech"],
    "open_to": "Collaborations on ML systems, GPU kernels, and open-source AI tooling",
}
```

---

### Featured Projects

| Project | What It Does | Stack |
| :--- | :--- | :--- |
| **[`triton-gpu-programming-`](https://github.com/Angelmendiratta/triton-gpu-programming-)** | 7 custom GPU kernels built from scratch in Triton with PyTorch autograd integration, T4 PTX analysis, VRAM profiling, and GB/s benchmarks | `Triton` `PyTorch` `CUDA` `Python` |
| **[`aws-dynamic-chatbot`](https://github.com/Angelmendiratta/aws-dynamic-chatbot)** | Cloud-native consultation chatbot supporting dynamic form generation, appointment booking, dual assistants, and session state | `AWS Lambda` `Amazon Lex` `API Gateway` `Python` |
| **[`nyayai`](https://github.com/Angelmendiratta/nyayai)** | AI-powered bias auditor for Indian government schemes — detects caste, gender, and regional bias in CSV datasets | `Gemini AI` `JavaScript` `Responsible AI` |
| **Open Source (OWASP)** | Contributions and issue triage across `OWASP/CheatSheetSeries` (AWS serverless secrets in Python) and `OWASP/Nettacker` | `Python` `Security` `AWS` `Open Source` |

---

### Interactive Deep Dives (Click to Expand)

<details>
  <summary><b>⚡ Triton GPU Kernel Suite Progress (Click to inspect kernels)</b></summary>
  <br />

  | Kernel | Key Concepts & Tesla T4 (`sm_75`) Highlights | Status |
  | :--- | :--- | :--- |
  | **01. Vector Addition** | 1D grid launches, pointer arithmetic, boundary masking | Done |
  | **02. Fused Softmax** | Row-wise SRAM fusion, numerical stability, GB/s memory bandwidth | Done |
  | **03. Tiled FP16 MatMul** | 2D tiling, `@triton.autotune`, Tesla T4 (`sm_75`) PTX inspection (`fma.rn.f32` fallback) | Done |
  | **04. Seeded Dropout** | Low-memory stateless Philox RNG without storing boolean masks | Done |
  | **05. Fused LayerNorm (Fwd + Bwd)** | `fp32` internal accumulation, spin-locked partial `dw`/`db` reductions, `torch.autograd.Function` | Done |
  | **06. Fused RMSNorm (Fwd + Bwd)** | Single-reduction LLM norm (no mean/bias); cut `fp32` register pressure to hit **242.1 GB/s (2.39×)** peak bwd & **158.3 GB/s (1.56×)** at `N=8192` | Done |
  | **07. Fused Cross-Entropy (Fwd + Bwd)** | Chunked online Log-Sum-Exp, in-place `p - y` gradients, `ignore_index=-100`; **50% lower peak VRAM** (`2,008 → 1,004 MB` at `V=128k`) & **1.08× faster** at `V=131k` | Done |

</details>

<details>
  <summary><b>🛠️ Tech Stack & Tools (Click to view full breakdown)</b></summary>
  <br />

  <p align="center">
    <img src="https://skillicons.dev/icons?i=py,pytorch,aws,react,js,nodejs,express,git,github,vscode,linux,postgres" alt="Core Tech Stack" />
  </p>

  - **GPU & ML Systems:** OpenAI Triton, PyTorch (`autograd`), CUDA fundamentals, PTX inspection, FP16/FP32 mixed precision, VRAM & GB/s profiling
  - **AI & Cloud (AWS):** Amazon Lex V2, AWS Lambda, API Gateway, DynamoDB, AWS Bedrock, CloudWatch, IAM, Gemini API
  - **Web & Backend:** Python, JavaScript, React, Node.js, Express.js, REST APIs, SQL
  - **Data & Tooling:** Git, GitHub, Postman, Power BI, Tableau, BeautifulSoup

</details>

<details>
  <summary><b>🌍 Open Source & Community Highlights</b></summary>
  <br />

  - Modernized Python serverless secrets management documentation using AWS best practices in **OWASP CheatSheetSeries**.
  - Investigated cross-platform Windows compatibility (`uvloop`, `os.geteuid`) and proposed fixes in **OWASP Nettacker**.
  - Active contributor to **OWASP Nest** and civic-tech AI tooling.

</details>

---

### GitHub Analytics

<div align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=Angelmendiratta&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub Stats" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Angelmendiratta&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Angelmendiratta&theme=tokyonight&hide_border=true&background=0d1117" alt="GitHub Streak" />
</div>

<br />

<!-- Animated Contribution Snake (auto-updated daily via .github/workflows/snake.yml) -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Angelmendiratta/Angelmendiratta/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Angelmendiratta/Angelmendiratta/output/github-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/Angelmendiratta/Angelmendiratta/output/github-snake-dark.svg" />
  </picture>
</div>

<!-- Footer Banner -->
<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e293b,100:0f172a&height=110&section=footer" alt="Footer Banner" />
</div>
