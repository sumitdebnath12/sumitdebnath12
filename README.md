from PIL import Image, ImageOps, ImageEnhance
from pathlib import Path

src = Path("/mnt/data/photo-.webp")
out = Path("/mnt/data/README.md")

# Create a compact, real ASCII rendering of the uploaded portrait.
im = Image.open(src).convert("L")
# Crop toward the face and preserve a portrait aspect ratio.
w, h = im.size
crop = im.crop((int(w*0.06), int(h*0.02), int(w*0.96), int(h*0.98)))
target_w = 64
target_h = 34
crop = ImageOps.fit(crop, (target_w, target_h), method=Image.Resampling.LANCZOS)
crop = ImageEnhance.Contrast(crop).enhance(1.35)
pixels = list(crop.getdata())
ramp = " .'`^\",:;Il!i~+_-?][}{1)(|\\/tfjrxnuvczXYUJCLQ0OZmwqpdbkhao*#MW&8%B@$"
lines = []
for y in range(target_h):
    row = ""
    for x in range(target_w):
        v = pixels[y*target_w+x]
        row += ramp[int(v/256 * (len(ramp)-1))]
    lines.append(row.rstrip())
ascii_art = "\n".join(lines)

readme = f"""<div align="center">

# `SUMIT DEBNATH`

### `DREAM · PLAN · BUILD · SERVE`

`B.Tech CSE Student` &nbsp;|&nbsp; `Aspiring Developer` &nbsp;|&nbsp; `Aspiring Officer`

</div>

---

## `01 / PROFILE`

```text
{ascii_art}
```

```text
> whoami
  Sumit Debnath

> mission
  Build useful technology. Keep learning. Serve with purpose.

> interests
  Software Development | Cybersecurity | Networking | Aviation | Defence
```

## `02 / ABOUT`

- Computer Science and Engineering undergraduate.
- Interested in building practical software and understanding how systems work.
- Currently strengthening programming, problem-solving, backend development, and networking fundamentals.
- Long-term goal: grow into a capable technology professional while pursuing a career of service.

## `03 / TECH STACK`

| Area | Tools and technologies |
|---|---|
| Languages | Python, Java, C, C++ |
| Database | MySQL, SQL |
| Backend | Django, Flask — learning |
| Tools | Git, GitHub, VS Code |
| Systems | Linux, Networking fundamentals |
| Focus areas | DSA, Backend Development, Cybersecurity |

## `04 / CURRENTLY LEARNING`

```text
[+] Data Structures & Algorithms
[+] Python programming and problem solving
[+] Backend development
[+] Computer networks and cybersecurity
[ ] Build and document more practical projects
```

## `05 / FEATURED PROJECT`

### Network Scanner — in development

A Python project focused on basic network discovery and port-scanning concepts, with report generation.

- **Language:** Python
- **Focus:** Networking fundamentals and scan results
- **Planned output:** Readable report / PDF

> More projects will be added as they are completed and documented.

## `06 / CODING PROFILES`

- [LeetCode](https://www.leetcode.com/sumitdebn)
- [Codeforces](https://codeforces.com/profile/sumit_debnath)
- [Kaggle](https://www.kaggle.com/) — profile link not added until the exact username is confirmed.

## `07 / CONNECT`

- **GitHub:** [@sumitdebnath12](https://github.com/sumitdebnath12)
- **LinkedIn:** [Sumit Debnath](https://www.linkedin.com/in/sumit-debnath-38928132b/)
- **Instagram:** [@sumitdebn](https://instagram.com/sumitdebn)
- **Email:** [skullcrusher7853@gmail.com](mailto:skullcrusher7853@gmail.com)

## `08 / PRINCIPLE`

```text
> stay curious
> build consistently
> improve every day
> keep going_
```

<div align="center">

`INDIA  •  DISCIPLINE  •  SERVICE`

</div>
"""
out.write_text(readme, encoding="utf-8")
print(f"Created: {out} ({out.stat().st_size} bytes)")
