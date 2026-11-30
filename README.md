# Hi, I'm Sujosh Nag 👋

**Robot Learning · Imitation Learning · Dynamical Systems · Learning-Based Control**

I'm a Computer Science undergraduate at the **University of New Hampshire (UNH)** and an undergraduate researcher in the **Cognitive Assistive Robotics Lab**, advised by **Prof. Momotaz Begum**.

I study how robots can learn structured representations of dynamics and action from demonstrations, compose skills over longer tasks, and remain reliable when deployed on real hardware. My work spans **visuomotor policies, flow and diffusion models, Koopman operators, skill discovery, and policy interpretability**. I also build the software and experimental infrastructure needed to train, deploy, and evaluate these systems.

[![Website](https://img.shields.io/badge/Website-sujoshnag.com-222222?style=flat-square&logo=googlechrome&logoColor=white)](https://sujoshnag.com)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Publications-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=C-DVuIcAAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sujoshnag/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:nagsujosh2004@gmail.com)
[![CV](https://img.shields.io/badge/CV-View_PDF-555555?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://sujoshnag.com/cv)

**Education:** B.S. Computer Science, UNH (expected May 2027)  
**Research focus:** Robot learning, structured dynamics, compositional skills, and reliable autonomy  
**Robots:** Franka FR3 · Boston Dynamics Spot · Hello Robot Stretch 3/4 · ABB YuMi · Inspire Dexterous Hand

---

## 🔬 Research & Publications

My research centers on three questions: **How should robots represent dynamics? What makes a useful, composable skill? And how can we detect or prevent failures in learned policies?**

### Published / Accepted

- **[Trajectory-Consistent Flow Matching for Robust Visuomotor Policy Learning](https://arxiv.org/abs/2605.08511)**  
  *IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS 2026)*  
  Improving flow-based visuomotor policies by supervising integrated trajectories, regularizing temporal behavior, and using higher-order integration. I worked on training, real-robot experiments, and closed-loop evaluation.

- **[Where Should a Skill End? Discovering Skills from How the Robot's Action Moves Objects](https://openreview.net/pdf?id=cW6YVaGb73)**  
  *4th Workshop on Learning Effective Abstractions for Planning (LEAP), CoRL 2026 · First author · Non-archival workshop paper*  
  Studying skill boundaries through recurring effects on objects rather than visual changes or robot motion, using predictive models to decide when effects should be merged.

### Preprints / Under Review

- **MoK: A Mixture of Koopman Operators for Learning Visuomotor Policies** · *First author, under review*  
  Learning a bank of Koopman operators and composing them with a sparse gate, with contractive dynamics by construction and no skill-segmentation labels.

- **[Detecting and Explaining Robot Policy Failures from Sparse Internal Features](https://arxiv.org/abs/2611.10400)** · *Under review*  
  Using sparse autoencoders to identify interpretable features inside vision-language-action policies, monitor execution failures, and validate feature influence through closed-loop interventions.

- **Hand2Robot: An End-user Friendly Demonstration Collection Framework to Facilitate Home Deployment of Imitation Learning** · *Under review*  
  Turning egocentric human RGB-D demonstrations into robot policy data, including grasp-aware contact frames, manipulation phases, Gaussian-splat scene replay, and sEMG-based grip-force supervision.

More details: **[Research & Publications](https://sujoshnag.com/#publications)** · **[Google Scholar](https://scholar.google.com/citations?user=C-DVuIcAAAAJ)**

---

## 🤖 Research Projects

- **Structured Belief-Guided Diffusion Policy**  
  Conditioned a diffusion policy on an estimated belief over manipulation phases and progress. Tested on Meta-World and Franka tasks, including temporal perturbations that exposed limitations in recovery.

- **[Belief-PDDL: Neuro-Symbolic Planning Under Partial Observability](https://github.com/nagsujosh/Belief-PDDL)**  
  Bayesian predicate beliefs, CP-SAT consistency projection, Top-K feasible-world planning, and active sensing for noisy symbolic observations.

- **[Semantic Observation Repair for Decentralized Multi-Agent Path Finding](https://github.com/nagsujosh/Observation-Repair-MAPF)**  
  Inference-time semantic repair for a frozen PPO policy under observation corruption and adversarial attacks. In course experiments, mean success increased from **68.8% to 88.2%** without retraining.

- **[AAPR: Adversary-Adaptive Privacy-Preserving Representations](https://github.com/nagsujosh/APPR-PHOTOS)**  
  Explored privacy-utility tradeoffs using a variational information bottleneck and adversarial representation learning; suppressed some sensitive attributes while finding limitations in identity removal.

### Real-Robot Research Infrastructure

At CARL, I work on the full experimentation loop: **demonstration collection → training → rollout → evaluation → failure analysis**.

- Train and evaluate **ACT, Diffusion Policy, DP3, flow matching, π0/π0.5, OpenVLA, and NVIDIA Isaac GR00T**.
- Maintain a **Franka + Deoxys** teleoperation and policy-evaluation stack with SpaceMouse, Meta Quest hand tracking, multi-camera RGB-D capture, and Inspire dexterous-hand control.
- Run manipulation experiments across fixed-base, mobile-manipulation, and bimanual platforms.
- Contributed to an **NIH R01-funded assistive-robotics deployment** in a participant's home.

---

## 💻 Software & Open-Source Projects

| Project | What it does | Stack |
| --- | --- | --- |
| **[Semantic Codebase Graph Engine](https://github.com/nagsujosh/code-smell)** | Builds structural and semantic code representations using tree-sitter ASTs and CodeBERT to identify duplication across 11+ languages. | Python, tree-sitter, CodeBERT |
| **[GitHub Readme Stats](https://github.com/nagsujosh/github-readme-stats)** | Generates embeddable SVG GitHub-stat cards with caching and an engineering-maturity model. [Live demo](https://github-stats.sujoshnag.com/) | TypeScript, Next.js, SVG |
| **[Contexto Solver Agent](https://github.com/nagsujosh/contexto-solver-agent)** | Solves semantic word-guessing tasks using GloVe embeddings, rank-weighted centroid estimation, adaptive MMR, and learned corrections. | Python, GloVe, Bandit Methods |
| **[Your Daily Podcaster](https://github.com/nagsujosh/your-daily-podcaster)** | Automates news collection, LLM summarization, text-to-speech, and scheduled podcast generation. | Python, LLMs, TTS, GitHub Actions |
| **[Photo Manager](https://github.com/nagsujosh/photo-manager)** | Provides local photo indexing, image labeling, and natural-language retrieval. | Python, Moondream2, PostgreSQL |
| **[CatTracker](https://github.com/nagsujosh/cattracker)** | Campus lost-and-found platform with ticket workflows, semantic search, file storage, and chat. | Flask, Azure, Docker, Socket.IO |

---

## 🧑‍💻 Experience

| Role | Organization | Period |
| --- | --- | --- |
| **Undergraduate Researcher** | Cognitive Assistive Robotics Lab, UNH | Aug 2025 - Present |
| **Teaching Assistant, Mobile Robotics (CS 733/833)** | University of New Hampshire | Fall 2026 |
| **Software Engineer Intern** | Sustainability Roundtable Inc. | Jun - Aug 2025 |
| **Teaching Assistant, Intro to Software Engineering (CS 518)** | University of New Hampshire | Spring 2025 |
| **Senior Developer** | UNH InterOperability Laboratory | Oct 2023 - Mar 2025 |
| **Chief Technology Officer** | Dorm Drop | Nov 2023 - Jul 2024 |

A few highlights beyond research:

- At **UNH IOL**, contributed **70+ NVMe/PCIe conformance tests**, resolved **120+ issues**, and led tooling that made regression-test comparison roughly **4× faster**.
- At **Sustainability Roundtable**, built React/TypeScript product features and automation that reduced a manual workflow by approximately **75%**.
- At **Dorm Drop**, led engineering for a campus delivery startup and shipped its beta app and website.
- As a **Mobile Robotics TA**, teach ROS 2, navigation, localization, mapping, and AprilTag perception using the Hello Robot Stretch.

---

## 🛠️ Tools & Technologies

| Area | Tools |
| --- | --- |
| **Languages** | Python, C++, C, Java, SQL, JavaScript, TypeScript, Swift, Bash, MATLAB |
| **Robot Learning** | PyTorch, Diffusion Policy, DP3, Flow Matching, ACT, π0/π0.5, OpenVLA, GR00T, Koopman Models, Sparse Autoencoders |
| **Perception & Data** | OpenCV, PointNet, R3M, DINO, SAM, CoTracker, RealSense RGB-D, Point Clouds, AprilTags, HDF5, Zarr |
| **Robotics & Simulation** | ROS 2, Deoxys, MuJoCo, Isaac Sim, Isaac Lab, robosuite, robomimic, Meta-World, SpaceMouse, Meta Quest |
| **Software & Systems** | React, React Native, Angular, Node.js, Flask, Docker, Linux, Git, Azure, PostgreSQL, MySQL, MongoDB |

---

## 🌱 Leadership & Recognition

- **Founder & Chair, Desi Student Association (UNH):** Organize South Asian cultural events and build community on campus.
- **Founder, UNH Squash Club:** Organize court time and coaching for students and community members.
- **Treasurer, Bangladeshi Student Association (UNH)** and former **Finance Manager, McLaughlin Hall Council**.
- **Dean's Scholar (2023-2026)** and **International Engagement & Service Scholar**.
- **Shaw Innovation Scholar (2024-2025)** and **Summer Seed Grant recipient (2024)**.
- **Paul J. Holloway Prize Competition semifinalist (2025)** with Dorm Drop.

Outside research, you'll usually find me playing **squash**, cooking, playing **chess**, or practicing **percussion**.

---

## 📊 GitHub

![GitHub Stats](https://github-stats.sujoshnag.com/stats/classic/nagsujosh?accent=f43f5e)

---

I'm happy to connect about **robot learning, imitation learning, dynamics, safe autonomy, or research collaboration**.

**[Portfolio](https://sujoshnag.com) · [Research](https://sujoshnag.com/#research) · [Google Scholar](https://scholar.google.com/citations?user=C-DVuIcAAAAJ) · [LinkedIn](https://www.linkedin.com/in/sujoshnag/) · [Email](mailto:nagsujosh2004@gmail.com)**
