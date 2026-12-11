from pathlib import Path

readme = r'''<div align="center">

# Sumit Debnath

**Computer Science & Engineering Student · Aspiring Software Developer**

I enjoy understanding how software works, solving problems, and turning what I learn into practical projects.

<p>
  <a href="https://github.com/sumitdebnath12">
    <img src="https://img.shields.io/badge/GitHub-sumitdebnath12-181717?style=flat&logo=github" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/sumit-debnath-38928132b/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:skullcrusher7853@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-6D4AFF?style=flat&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

<img src="https://komarev.com/ghpvc/?username=sumitdebnath12&label=Profile%20views&color=64748b&style=flat" alt="Profile views"/>

</div>

---

## About

I'm a B.Tech student in Computer Science and Engineering, focused on developing strong programming fundamentals and practical engineering skills.

- Currently improving my **Python** and **Java** programming skills.
- Practising **Data Structures & Algorithms** and problem-solving.
- Exploring **backend development**, databases, networking, and cybersecurity.
- Interested in building useful software and learning through hands-on projects.

## Technical Skills

| Area | Technologies |
|---|---|
| Languages | Python · Java · C · C++ |
| Databases | MySQL · SQL |
| Backend (learning) | Django · Flask |
| Tools | Git · GitHub · VS Code · Linux |

## Current Focus

- Writing clean, readable, and maintainable Python code.
- Strengthening DSA concepts and coding problem-solving.
- Learning backend development and database integration.
- Understanding computer networks and practical cybersecurity fundamentals.

## Selected Project

### Network Scanner
A Python project focused on exploring network scanning and generating a readable PDF report from scan results.

- **Focus:** Python · Networking · Report generation
- **Status:** In development
- **Repository:** Add the project link when it is public.

> I’ll add further projects here as they are completed and documented.

## Coding Profiles

- [LeetCode](https://leetcode.com/u/sumitdebn/)
- [Codeforces](https://codeforces.com/profile/sumit_debnath)
- [Kaggle](https://www.kaggle.com/) — profile link to be added

## GitHub Overview

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=sumitdebnath12&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" alt="GitHub statistics for Sumit"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sumitdebnath12&layout=compact&hide_border=true&theme=transparent" alt="Most used programming languages"/>

<img src="https://streak-stats.demolab.com?user=sumitdebnath12&hide_border=true&theme=transparent" alt="GitHub contribution streak"/>

</div>

## Connect

- **Email:** [skullcrusher7853@gmail.com](mailto:skullcrusher7853@gmail.com)
- **LinkedIn:** [Sumit Debnath](https://www.linkedin.com/in/sumit-debnath-38928132b/)
- **Instagram:** [@sumitdebn](https://www.instagram.com/sumitdebn/)

---

<div align="center">

*Learn continuously. Build with purpose. Improve through practice.*

</div>
'''

path = Path("/mnt/data/README.md")
path.write_text(readme, encoding="utf-8")
print(f"Created {path} ({path.stat().st_size} bytes)")
