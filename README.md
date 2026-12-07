<div align="center">

<img src="./favicon.svg" width="72" height="72" alt="Pipeline logo"/>

# Pipeline Recruitment Manager

### A hiring board built on a linked list

**Stages · Candidates · Drag & Drop · Promotion · Scoring · Analysis**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-pipelinehire.vercel.app-2DD4BF?style=for-the-badge)](https://pipelinehire.vercel.app/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**[🚀 Open App](https://pipelinehire.vercel.app/)**

</div>

---

## ✨ About

**Pipeline** keeps track of job candidates as they move through hiring stages: Applied, Screening, Technical Interview, HR Interview and Selected.

It began as a C++ Data Structures assignment where the stages had to be a **singly linked list** with a custom dynamic array inside each stage. The whole logic was then translated into JavaScript, one function at a time, and wrapped in a board you can actually click and drag.

Everything runs in the browser. No framework, no build step, no account.

👉 **[Open Pipeline →](https://pipelinehire.vercel.app/)**

---

## 🛠️ Operations

| Operation | What it does |
|---|---|
| ➕ **Add candidate** | Adds to any stage. Duplicate and withdrawn IDs are rejected |
| 🔀 **Move candidate** | Drag and drop, or use the candidate popup |
| ⬆️ **Promote eligible** | Advances everyone who meets the next bar, one stage per run |
| 🏆 **Best candidate** | Weighted score with tie-breakers |
| 🎯 **Update scores** | Technical only in Technical Interview, interview only in HR Interview |
| 🚪 **Withdraw** | Removes the candidate and blocks the ID from reuse |
| 🧱 **Manage stages** | Add, insert after, remove (empty only), reverse |
| 🔎 **Skill search** | Lists matching candidates in stage order |
| 🛡️ **Integrity check** | Finds a candidate listed in two places |
| ♻️ **Cycle detection** | Floyd's algorithm over the stage list |
| 📊 **Statistics** | Per-stage averages of CGPA and scores |

---

## ⚡ Features

- 🧲 **Drag & drop** on desktop and touch screens
- 📱 **Responsive** layout with stage tabs on phones
- 🏅 **Spotlight** card showing the current top candidate
- 📜 **Activity log** of every operation
- 💾 **Auto-save** in the browser
- 🔒 **Fully client-side**, nothing is sent anywhere

---

## 🧠 How It Works

```
head -> [Applied] -> [Screening] -> [Technical Interview] -> [HR Interview] -> [Selected] -> null
            |             |                  |                     |               |
        candidates[]  candidates[]      candidates[]          candidates[]    candidates[]
```

**Promotion rules**

| Stage | Needed to move forward |
|---|---|
| Applied | CGPA >= 3.0 |
| Screening | CGPA >= 3.2 and 2+ skills |
| Technical Interview | Technical >= 70 |
| HR Interview | Technical >= 80 and Interview >= 75 |

**Final score**

```
0.40 x (CGPA x 25) + 0.35 x Technical + 0.25 x Interview
```

Ties go to higher technical score, then higher CGPA, then lower ID.

---

## 🧩 Data Structures Used

| Concept | Used for | Complexity |
|---|---|---|
| Singly linked list | The pipeline of stages | O(S) traversal |
| Dynamic array | Candidates in a stage | O(1) amortized push |
| Node insert and delete | Insert after, remove stage | O(S) |
| In-place reversal | Reverse pipeline | O(S), O(1) space |
| Floyd's cycle detection | Loop check on stages | O(S), O(1) space |
| Linear search | Stage, candidate, skill lookup | O(S) to O(C x K) |
| Brute-force comparison | Integrity check, no hash table | O(C²) |
| Single-pass maximum | Best candidate, busiest stage | O(S + C) |
| Count snapshot | One stage per promotion run | O(S) |

S = stages, C = candidates, K = skills per candidate.

---

## 📁 Project Structure

```
pipeline/
├── index.html
├── favicon.svg
├── css/
│   └── style.css
├── js/
│   ├── pipeline.js      # C++ logic translated to JS
│   ├── app.js           # rendering, events, touch drag
│   ├── utils.js
│   └── validation.js
└── screenshots/
```

---

<p align="center">
<a href="https://pipelinehire.vercel.app/">
<img src="https://img.shields.io/badge/🚀_VISIT_LIVE-pipelinehire.vercel.app-000000?style=for-the-badge" alt="Visit Live">
</a>
</p>

<div align="center">

### Built by [Syntrojex](https://github.com/Syntrojex) (Muhammad Mustafa Amir)

[LinkedIn](https://www.linkedin.com/in/mustafa-amir-syntrojex) &nbsp;·&nbsp; [WhatsApp](https://wa.me/923324097601)

</div>
