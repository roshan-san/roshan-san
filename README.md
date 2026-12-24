### Roshan Jeyaruban R

Full-stack engineer (TypeScript, React, Convex), moving into LLM and RL engineering (Python, PyTorch). Chennai.<br>
I like building and shipping things in small, high-velocity teams.

**Products**

**[Engin](https://engin.in)**: the fast lane for founders: weekly plan-ship-close cycles, a public Momentum score, and hiring by watching people build. Code private.
- I built it alone: 40k lines of TypeScript, 585 commits, 95 test files.
- Weekly cycle with a board that locks between meetings and Google Calendar invites, a Momentum score from a scheduled job, hackathon hiring with 48-hour confirmations, plan billing, batched email and web push. React 19, TanStack, Convex.

**[Ekospex](https://github.com/roshan-san/ekospex)**: voice AI glasses for blind users, on a Raspberry Pi and the Gemini Live API. [Demo video](https://drive.google.com/file/d/1hjyLmLQ7yWKSJCTje1vCIpeBn7QkAOvE/view)
- A Raspberry Pi Zero 2W streams camera frames and microphone audio over WebSockets to the Gemini Live API and speaks the answer back in real time.
- Async Python (asyncio, OpenCV, PyAudio) under systemd: starts on boot, restarts after crashes. 3D-printed frame, 18650 battery.

**ML & RL research**

**[residual-rnn-biogas](https://github.com/roshan-san/residual-rnn-biogas)**: a residual LSTM that forecasts biogas output 24 hours ahead, from 11 months of minute-level plant data.
- Res-LSTM beats persistence by 21% and a plain LSTM by 9% (test RMSE). Paper under review at GCDI 2027.
- 9 models compared under one leakage-free protocol: 5 seeds, tuning on validation data only, Diebold–Mariano tests.
- PyTorch, Optuna, MLflow, on AWS EC2 set up with Terraform.

**[rl-polymer-reactor-control](https://github.com/roshan-san/rl-polymer-reactor-control)**: research intern at the University of Nottingham Malaysia (Jul–Dec 2026).
- A TD3 controller to hold a polymer's molecular weight at a setpoint, where the lab's linear MPC misses by 10–13%. Literature study and environment design done; code next.

**[rl-td3-from-scratch](https://github.com/roshan-san/rl-td3-from-scratch)**: TD3 and hindsight experience replay written in PyTorch without RL libraries, on highway-env parking and highway driving. In progress.

**Also**: ML intern at Plugzmart, an IIT Madras-incubated, seed-funded EV charging startup: IoT energy forecasting with Flink and Spark on AWS. Technical Lead of the AWS Cloud Club at Sathyabama.

**Stack**: TypeScript, Python, SQL · React, Next.js, TanStack, Tailwind CSS, shadcn/ui, Vitest · Convex, Node, PostgreSQL, FastAPI · PyTorch, OpenAI SDK, Gymnasium, Stable-Baselines3, CleanRL, Optuna, MLflow, Databricks · AWS (EC2), Terraform, Docker, Linux (systemd), GitHub Actions, Vercel, Cloudflare

**Education**: B.E. Computer Science (AI), Sathyabama University, Chennai. Graduating 2027.

Open to full-time roles at early-stage startups, remote or relocating. Available now.<br>
roshan.tsx@gmail.com · [LinkedIn](https://www.linkedin.com/in/roshan-s1k) · [Resume (PDF)](https://github.com/roshan-san/roshan-san/blob/main/Roshan-Jeyaruban-R-resume.pdf)
