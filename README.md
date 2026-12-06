\<div align="center">

# 👋 Hey, I'm SHARANABASAPPA

### 💻 Software Developer | Python Developer | Web Developer

\<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&pause=1000&color=00D9FF&center=true&vCenter=true&width=650&lines=Building+Modern+Web+Applications;Python+%7C+Java+%7C+JavaScript;Turning+Ideas+Into+Reality;Always+Learning+%26+Building](https://readme-typing-svg.demolab.com?font=Fira+Code\&weight=600\&size=23\&pause=1000\&color=00D9FF\&center=true\&vCenter=true\&width=650\&lines=Building+Modern+Web+Applications;Python+%7C+Java+%7C+JavaScript;Turning+Ideas+Into+Reality;Always+Learning+%26+Building)" />

\<p>   \<img src="[https://komarev.com/ghpvc/?username=SharanuKB&label=Profile%20Views&color=00D9FF&style=for-the-badge](https://komarev.com/ghpvc/?username=SharanuKB\&label=Profile%20Views\&color=00D9FF\&style=for-the-badge)" /> \</p>

\</div>

---

## 🧑‍💻 About Me

```python
class Developer:

    def __init__(self):
        self.name = "SHARANABASAPPA"
        self.role = "Software Developer"
        self.education = "B.Tech Information Technology"
        self.languages = ["Python", "Java", "JavaScript"]
        self.frontend = ["HTML", "CSS", "JavaScript"]
        self.backend = ["Python", "Flask"]
        self.database = ["MySQL", "SQL"]
        self.tools = ["Git", "GitHub", "VS Code"]

    def current_focus(self):
        return [
            "Backend Development",
            "Full Stack Development",
            "Data Structures & Algorithms",
            "Building Real World Projects"
        ]

me = Developer()
```

- 🎓 B.Tech Information Technology Student.
- 🐍 Interested in Python and Backend Development.
- 🌐 Building modern and responsive web applications.
- 🚀 Learning new technologies and improving problem-solving skills.
- 🎯 Goal: Become a Professional Software Engineer.

---

## ⚡ Tech Stack & Tools

### 🌐 Frontend Development

\<p>
\<img src="[https://skillicons.dev/icons?i=html,css,js,react](https://skillicons.dev/icons?i=html,css,js,react)" />
\</p>

### ⚙️ Programming & Backend

\<p> \<img src="[https://skillicons.dev/icons?i=python,java,flask](https://skillicons.dev/icons?i=python,java,flask)" /> \</p>

### 🗄️ Database

\<p> \<img src="[https://skillicons.dev/icons?i=mysql](https://skillicons.dev/icons?i=mysql)" /> \</p>

### 🛠️ Development Tools

\<p> \<img src="[https://skillicons.dev/icons?i=git,github,vscode,linux](https://skillicons.dev/icons?i=git,github,vscode,linux)" /> \</p>

---

## 🚀 Featured Projects

### 🏋️ FitLife – Fitness Website

A modern and responsive fitness website.

**Tech Stack:** HTML | CSS | JavaScript

- Responsive user interface.
- Modern website design.
- Interactive navigation.
- Animated sections.

### 🎵 Instagram Audio Downloader

A Python Flask-based web application for downloading audio from supported Instagram content.

**Tech Stack:** Python | Flask | HTML | CSS | JavaScript

- Flask backend integration.
- User-friendly interface.
- Audio downloading functionality.

### 🎯 Guess The Number

An interactive number guessing game.

**Tech Stack:** HTML | CSS | JavaScript

- Random number generation.
- Interactive gameplay.
- Score and attempt tracking.

### 🧮 Modern Calculator

A modern calculator built with JavaScript.

**Tech Stack:** HTML | CSS | JavaScript

- Arithmetic operations.
- Responsive design.
- Interactive user interface.

---

## 📊 GitHub Analytics

\<div align="center">

\<img width="49%" src="[https://github-readme-stats.vercel.app/api?username=SharanuKB&show_icons=true&theme=tokyonight&hide_border=true&count_private=true](https://github-readme-stats.vercel.app/api?username=SharanuKB\&show_icons=true\&theme=tokyonight\&hide_border=true\&count_private=true)" />

\<img width="49%" src="[https://github-readme-streak-stats.herokuapp.com/?user=SharanuKB&theme=tokyonight&hide_border=true](https://github-readme-streak-stats.herokuapp.com/?user=SharanuKB\&theme=tokyonight\&hide_border=true)" />

\<br/>

\<img width="50%" src="[https://github-readme-stats.vercel.app/api/top-langs/?username=SharanuKB&layout=compact&theme=tokyonight&hide_border=true](https://github-readme-stats.vercel.app/api/top-langs/?username=SharanuKB\&layout=compact\&theme=tokyonight\&hide_border=true)" />

\</div>

---

## 🐍 Contribution Activity

\<div align="center">

\<img src="[https://github.com/SharanuKB/SharanuKB/blob/output/github-contribution-grid-snake.svg](https://github.com/SharanuKB/SharanuKB/blob/output/github-contribution-grid-snake.svg)" alt="Contribution Snake Animation" />

\</div>

---

## 🤝 Connect With Me

\<div align="center">

\<a href="[https://github.com/SharanuKB](https://github.com/SharanuKB)">
\<img src="[https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)" />
\</a>

\<a href="[https://linkedin.com/in/sharanabasappa-k](https://linkedin.com/in/sharanabasappa-k)">
\<img src="[https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)" />
\</a>

\</div>

---

\<div align="center">

### 💡 "Code. Learn. Build. Repeat."

⭐ Thanks for visiting my GitHub profile!

**Let's build something amazing together! 🚀**

\</div>
name: Generate Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: SharanuKB
          outputs: dist/github-contribution-grid-snake.svg

      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
