# Jonah Cha

I build machine learning systems and test whether they really work. I study EECS at UC Berkeley (4.0 GPA, graduating May 2028), and I do research on brain decoding at UCSF and RNA foundation models at Berkeley.

**Looking for Summer 2027 internships in ML, AI and software engineering.**

[Website](https://merc13.github.io/personal-website/) · [Résumé](https://merc13.github.io/personal-website/assets/jonah-cha-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/jonah-cha-7610a12b8/) · [jonah_cha@berkeley.edu](mailto:jonah_cha@berkeley.edu)

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://conjecture-check.vercel.app"><img src="assets/conjecture-check.jpg" alt="Conjecture Check asks whether a claim was published or had a detail changed"></a>
<h3><a href="https://conjecture-check.vercel.app">Conjecture Check</a></h3>
<p>When an AI agent says nobody has published an idea, can you believe it? In a blinded test, Claude agents found the right paper for <b>14 of 15</b> published claims and wrongly matched <b>0 of 10</b> altered ones.</p>
<p><a href="https://conjecture-check.vercel.app"><b>Play it live</b></a> · <a href="https://github.com/MERC13/conjecture-check-public">Code</a><br><sub>Python, Claude agents, Next.js</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cs-180-worlds.vercel.app"><img src="assets/worlds.jpg" alt="The Worlds video editor, with a restyled street scene and a timeline"></a>
<h3><a href="https://github.com/garysun1/CS-180-Final-Project">Worlds</a></h3>
<p>A video editor in the browser that restyles any part of a scene and leaves the people in it as filmed. Team of four; I built the first interface and worked on every part after that.</p>
<p><a href="https://cs-180-worlds.vercel.app"><b>Open the editor</b></a> · <a href="https://github.com/garysun1/CS-180-Final-Project">Code</a><br><sub>JavaScript, Stable Diffusion, ControlNet, SAM 2</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MERC13/cs182finalproject"><img src="assets/muon-vs-adamw.png" alt="Muon reaches error 0.04 in 610 steps, AdamW in 2,030"></a>
<h3><a href="https://github.com/MERC13/cs182finalproject">Muon vs AdamW</a></h3>
<p>Does the optimizer change what a transformer learns, or only how fast? Muon reached the same error in <b>3.3× fewer steps</b> than AdamW and learned different input directions on the way. Team of four; I ran the experiments and led the writing.</p>
<p><a href="https://github.com/MERC13/cs182finalproject"><b>Code and results</b></a><br><sub>PyTorch, GPT-2, in-context learning</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/MERC13/failure-detection-WM"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/repair-vs-random-dark.svg"><img src="assets/repair-vs-random-light.svg" alt="Eight deployable repair setups, none better than a random edit"></picture></a>
<h3><a href="https://github.com/MERC13/failure-detection-WM">Finding a robot's mistake isn't fixing it</a></h3>
<p>A probe can tell when a robot policy is going wrong (AUROC <b>0.88–0.92</b>). But none of the eight repair methods a real robot could run beat a random edit of the same size.</p>
<p><a href="https://github.com/MERC13/failure-detection-WM"><b>Code and full log</b></a><br><sub>PyTorch, DINOv2, world models, MuJoCo</sub></p>
</td>
</tr>
</table>

**Also**

- **[CyberGym-E2E](https://arxiv.org/abs/2606.04460)** (ICML 2026, co-author): a benchmark of 920 real vulnerabilities that tests whether AI agents can find, prove and patch them.
- **[AttentionRetention](https://github.com/20ben/attentionretention)**: listens to a live lecture and quizzes you when a topic ends. I built the backend: FastAPI, Redis, Deepgram and three Claude agents.
- **[job-ledger](https://github.com/MERC13/job-ledger)** ([live site](https://job-ledger-dashboard.vercel.app)): a job-search agent that checks about 480 job boards every day, decides which postings fit, and estimates how many it never saw. Python, PostgreSQL, GitHub Actions, Next.js and the Claude API.
- **[Steering a robot with words](https://github.com/MERC13/openpi/tree/steering-rl/steering_rl)**: 644 simulated episodes testing whether rewording an instruction helps a robot policy. It rarely does.
- **[Deep-learning](https://github.com/MERC13/Deep-learning)**: GPT-2, Atari DQN, LoRA, GANs, agents and more.

## Experience

| Where | Role | What I worked on |
|---|---|---|
| **UC Berkeley** | Researcher | RNA foundation models, trained on AWS Trainium |
| **UCSF** | Researcher | Rebuilding what people saw from fMRI, with accuracy above the state of the art; knowledge graphs over health records to help radiologists |
| **Mercor** | Machine Learning Engineer | Training data and evaluations for reinforcement learning and post-training of AI agents |
| **Berkeley AI Research** | Researcher | CyberGym-E2E, with Dawn Song's group |
| **Stoa USA** | Software Engineering Intern | Full-stack features for [StoaHub](https://stoahub.org), a national web platform with 100,000+ user entries |
| **Uplevel Ops** | AI Consultant | Cloud AI agents for legal teams, valued by clients at more than $2 million |
