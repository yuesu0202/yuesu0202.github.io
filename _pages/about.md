---
layout: about
title: About
permalink: /
subtitle: Applied AI engineer building LLM agents, with ML research on making them more capable

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>yuesu4[at]gmail.com</p>

selected_papers: true
social: false

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
---

<style>
  /* Subtitle sits at the same size and weight as body text by default, so it
     does not read as a tier. Size differentiates it without adding bold. */
  .post-header .desc {
    font-size: 1.1rem;
    letter-spacing: -0.01em;
    margin-top: 0.2rem;
  }
  /* Prose and bullet links: 13 accent-coloured links in a few lines reads as
     speckle. Keep them in the text colour with a soft underline, and reserve
     the accent for hover. Scoped to direct children so the timeline, the
     social row and the publication buttons are untouched. */
  .post .clearfix > p a,
  .post .clearfix > ul li a {
    color: inherit;
    text-decoration: underline;
    text-decoration-thickness: 1px;
    text-underline-offset: 2px;
    text-decoration-color: color-mix(in srgb, currentColor 35%, transparent);
    transition:
      color 0.15s ease,
      text-decoration-color 0.15s ease;
  }
  .post .clearfix > p a:hover,
  .post .clearfix > ul li a:hover {
    color: var(--global-theme-color);
    text-decoration-color: var(--global-theme-color);
  }
  .post .clearfix > p a.hl,
  .post .clearfix > ul li a.hl {
    color: var(--global-theme-color);
    text-decoration-color: color-mix(in srgb, var(--global-theme-color) 45%, transparent);
  }
</style>

I build LLM agents and do ML research on improving agent capabilities. I hold an M.S. in Artificial Intelligence Engineering from **Carnegie Mellon University** and studied Mathematics and Statistics at **UIUC**.

Most recently I was an AI Engineer at [Epsilla (YC S23)](https://www.epsilla.com){:.hl}, where I shipped Gene Quest and contributed to open-source agent infrastructure, and an AI Specialist at Handshake AI, evaluating frontier coding agents. My research covers agent memory, agent workflow tracing, and few-shot transfer learning for protein mutation prediction, with a main-conference paper at **ICLR 2027**.

**I am looking for full-time applied AI, ML engineering, and agent engineering roles**, and I am open to relocating.

- **Tool-using agents over knowledge** - [Gene Quest](https://genequest.harnessrouter.ai/){:.hl}, a gene research agent used by Stanford researchers. It reaches a 3.3M+ article PubMed knowledge graph through MCP servers with 7 retrieval tools, and a review loop checks every citation against the graph before a researcher sees the answer. I met the researchers weekly and built features from their requests.
- **Routing across coding agents** - [HarnessRouter](https://www.harnessrouter.ai){:.hl}, an open-source router that puts 30 coding-agent harnesses behind one API. I moved the DeepSeek harness onto the shared relay that keeps provider keys out of the agent, and fixed self-hosted model failures.
- **Tracing multi-agent runs** - [ClawTrace](https://github.com/epsilla-cloud/clawtrace){:.hl}, an open-source platform that attributes cost and tokens to every LLM call, tool call, and sub-agent in a run, diagnoses expensive or failing runs, and distills traces into reusable agent skills.
- **Evaluating agent behavior** - long-horizon evaluations and red-teaming of frontier coding agents at Handshake AI, and [diagnosing retrieval vs. utilization bottlenecks](https://arxiv.org/abs/2603.02473){:.hl} in agent memory.
- **Testing when transfer learning works** - [few-shot transfer learning across mutation assays](https://arxiv.org/abs/2510.20943){:.hl} (ICLR 2027): with only 200 labels for a new protein, adding older data from other proteins did not beat training on the new labels alone, and the apparent gains came from mutants already present in the older data.

<div style="display:flex; flex-wrap:wrap; gap:0.6rem 1.4rem; margin-top:0.5rem; font-size:1rem;">
  <a href="mailto:yuesu4@gmail.com" style="display:flex; align-items:center; gap:0.4rem; text-decoration:none; opacity:0.8;" onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.8'"><i class="fa-solid fa-envelope"></i> Email</a>
  <a href="https://github.com/yuesu0202" target="_blank" style="display:flex; align-items:center; gap:0.4rem; text-decoration:none; opacity:0.8;" onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.8'"><i class="fa-brands fa-github"></i> GitHub</a>
  <a href="https://www.linkedin.com/in/yuesucmu/" target="_blank" style="display:flex; align-items:center; gap:0.4rem; text-decoration:none; opacity:0.8;" onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.8'"><i class="fa-brands fa-linkedin"></i> LinkedIn</a>
  <a href="https://scholar.google.com/citations?user=VUctrQwAAAAJ" target="_blank" style="display:flex; align-items:center; gap:0.4rem; text-decoration:none; opacity:0.8;" onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.8'"><i class="ai ai-google-scholar"></i> Google Scholar</a>
  <a href="/assets/pdf/YueSu_Resume.pdf" target="_blank" style="display:flex; align-items:center; gap:0.4rem; text-decoration:none; opacity:0.8;" onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.8'"><i class="fa-solid fa-file-pdf"></i> Resume</a>
</div>

<h2 style="margin-top: 2.5rem"><a href="{{ '/experience/' | relative_url }}" style="color: inherit">Recent Experience</a></h2>

{% include experience_timeline.liquid compact=true %}

<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Yue Su",
    "url": "https://yuesu0202.github.io",
    "email": "mailto:yuesu4@gmail.com",
    "jobTitle": "AI Engineer",
    "description": "Applied AI engineer building LLM agents, with ML research on agent memory, agent tracing, and few-shot transfer learning (ICLR 2027).",
    "knowsAbout": [
      "LLM agents",
      "Agentic AI",
      "Multi-agent systems",
      "Coding agents",
      "Agent infrastructure",
      "Knowledge graphs",
      "Retrieval-augmented generation",
      "Model Context Protocol (MCP)",
      "Agent tracing",
      "Agent evaluation",
      "Meta-learning",
      "Few-shot learning",
      "Model fine-tuning",
      "LoRA",
      "Reinforcement learning",
      "PyTorch",
      "Distributed systems",
      "Kubernetes",
      "AWS",
      "GCP"
    ],
    "alumniOf": [
      {
        "@type": "CollegeOrUniversity",
        "name": "Carnegie Mellon University",
        "url": "https://www.cmu.edu"
      },
      {
        "@type": "CollegeOrUniversity",
        "name": "University of Illinois Urbana-Champaign",
        "url": "https://illinois.edu"
      }
    ],
    "sameAs": [
      "https://github.com/yuesu0202",
      "https://www.linkedin.com/in/yuesucmu/",
      "https://scholar.google.com/citations?user=VUctrQwAAAAJ"
    ]
  }
</script>
