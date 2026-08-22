# `>_ BATSY`

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&duration=2500&pause=800&color=00F7FF&center=true&vCenter=true&width=800&lines=Cloud+Computing+Engineer+%7C+Developer;Building+things+that+probably+shouldn't+work;AWS+%7C+Azure+%7C+GCP+%7C+DevOps;Java+%7C+Python+%7C+JavaScript;Always+experimenting.+Always+breaking.+Always+learning." alt="Typing SVG" />

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=soulvv&label=PROFILE+VIEWS&color=0e75b6&style=flat" />
  <img src="https://img.shields.io/github/followers/soulvv?label=Followers&style=flat" />
  <img src="https://img.shields.io/github/stars/soulvv?label=Stars&style=flat" />
</p>

---

## `whoami`

```bash
$ whoami

Batsy

$ cat /etc/profile

B.Tech Cloud Computing Student
Developer
Cloud & DevOps Enthusiast
Problem Solver
Professional Experimenter
```

I'm a **B.Tech Cloud Computing student at GLA University, Mathura**, interested in building systems that combine software engineering, cloud infrastructure and automation.

I like taking an idea, throwing technology at it, breaking it repeatedly, figuring out why it broke, and eventually making it work.

Currently exploring:

* ☁️ Cloud Architecture
* ⚙️ DevOps & Infrastructure as Code
* 🧩 Backend Engineering
* 🤖 Machine Learning
* 🔐 Cloud Security
* 🌐 Distributed & Multi-Cloud Systems
* 🎮 Experimental / Interactive Applications

---

## `tech_stack`

### Languages

<p>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
</p>

### Cloud

<p>
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>
<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white"/>
</p>

### DevOps & Infrastructure

<p>
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
</p>

### Development

<p>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/>
</p>

### AI / Computer Vision

<p>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-27338E?style=for-the-badge&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
</p>

---

# `projects/`

## ☁️ Multi-Cloud E-Commerce

A cloud-native e-commerce platform designed around multiple cloud providers.

**Architecture**

```text
                    ┌─────────────────┐
                    │    Frontend     │
                    │   HTML / JS     │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   API Gateway   │
                    └────────┬────────┘
                             │
             ┌───────────────┼───────────────┐
             ▼               ▼               ▼
          AWS S3          Azure           Cloud APIs
                         Functions
                             │
                        Cosmos DB
```

**Stack**

`AWS` `Azure` `Terraform` `S3` `Lambda` `API Gateway` `DynamoDB` `Cosmos DB` `JavaScript`

Features explored include:

* Cloud-hosted frontend
* Serverless APIs
* Product APIs
* Database migration across clouds
* Google authentication
* Shopping cart
* Orders
* Multi-cloud architecture

---

## 📝 AMADOP

A modular blogging platform built around independent backend services.

```text
                    AMADOP
                       │
        ┌──────────────┼──────────────┐
        │              │              │
      Auth           Posts         Comments
        │              │              │
        └──────────────┼──────────────┘
                       │
                 Notifications
                       │
                  PostgreSQL
```

**Stack**

`React` `Vite` `Tailwind CSS` `FastAPI` `Node.js` `PostgreSQL` `Docker Compose`

The project explores service separation, backend APIs, authentication and containerized development.

---

## ☁️ Multi-Cloud Federation

Exploring how applications can operate across:

```text
AWS  ──────────┐
               │
Azure ─────────┼──────> Multi-Cloud Architecture
               │
GCP  ──────────┘
```

Goals:

* Reduce vendor lock-in
* Improve resilience
* Understand cross-cloud architecture
* Compare cloud-native services
* Design portable infrastructure

---

## 🎮 Cloud Gaming Environment

A browser-oriented experimental cloud gaming concept where:

```text
Player
   │
   ▼
Browser
   │
   ▼
Streaming Layer
   │
   ▼
Host Machine
   │
   ▼
Game
```

The project explores remote execution, game streaming and browser-based interaction.

---

## 🤖 ML / Computer Vision Experiments

I've experimented with:

* OpenCV
* MediaPipe
* TensorFlow
* DeepFace
* NumPy
* Gesture recognition
* Face analysis
* Interactive computer-vision interfaces

One particularly fun direction:

```text
Camera
   ↓
Hand Detection
   ↓
Gesture Recognition
   ↓
JavaScript Event
   ↓
Interactive UI / Music / Game
```

---

# `cloud/`

Things I have worked with or studied:

```text
AWS
├── EC2
├── S3
├── Lambda
├── API Gateway
├── DynamoDB
├── RDS
├── EBS
├── EFS
├── IAM
└── KMS

Azure
├── Functions
└── Cosmos DB

Infrastructure
├── Terraform
├── Docker
├── Kubernetes
└── Jenkins
```

---

# `learning/`

Currently building deeper knowledge around:

* Cloud architecture
* Distributed systems
* DevOps
* Infrastructure as Code
* Cloud security
* Networking
* Backend engineering
* Machine learning
* Data structures & algorithms
* System design

---

# `leetcode/`

My preferred weapon for algorithmic combat:

```text
Java
```

I regularly work through problems involving:

* Arrays
* Strings
* Hashing
* Linked Lists
* Stacks & Queues
* Binary Search
* Trees
* Graphs
* Dynamic Programming
* Greedy algorithms

```java
while (!problemSolved) {
    understand();
    code();
    test();
    breakSomething();
    debug();
}
```

---

# `github_stats/`

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=soulvv&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=soulvv&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=soulvv&layout=compact&theme=tokyonight&hide_border=true" />
</p>

---

# `activity`

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=soulvv&theme=tokyonight&no-frame=true&no-bg=true&margin-w=5" />
</p>

---

# `outside_the_terminal`

When I'm not fighting compiler errors:

```text
🎮 Gaming
✏️ Sketching
🎬 Editing
🧪 Experimenting
💻 Building weird projects
☁️ Exploring cloud technologies
```

I especially enjoy projects where software stops being just CRUD and starts becoming something interactive.

---

# `current_status`

```text
╔══════════════════════════════════════════════╗
║                                              ║
║  B.Tech Cloud Computing                      ║
║  Building → Learning → Breaking → Rebuilding║
║                                              ║
║  ☁ Cloud                                     ║
║  ⚙ DevOps                                    ║
║  💻 Software                                 ║
║  🤖 AI / ML                                  ║
║  🎮 Experimental Projects                    ║
║                                              ║
╚══════════════════════════════════════════════╝
```

---

# `connect`

<p align="center">

<a href="https://github.com/soulvv">
<img src="https://img.shields.io/badge/GitHub-soulvv-181717?style=for-the-badge&logo=github"/>
</a>

</p>

---

<p align="center">

### `sudo apt install curiosity`

**Build something. Break something. Learn something.**

</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer"/>
</p>
