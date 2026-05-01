# 📊 Student Grade Calculator

A real-time GPA and grade calculator for university students. Enter your module names, marks, and credit values to instantly get your weighted GPA, classification, and a visual breakdown of your performance.

## Features

- Weighted GPA calculation based on credit hours
- Supports both 4.0 and 4.3 GPA scales
- Degree classification (First Class, Upper Second, Second, Pass, Fail)
- Visual progress bars for each module
- Full A+ to F grade scale reference
- Pre-loaded with sample modules — just enter your marks
- No login, no server — works entirely in the browser

## How GPA is Calculated

**Weighted GPA formula:**

```
GPA = Σ(Grade Points × Credits) / Σ(Credits)
```

| Grade | Mark Range | GPA Points |
|-------|-----------|------------|
| A+    | 97–100%   | 4.0        |
| A     | 93–96%    | 4.0        |
| A−    | 90–92%    | 3.7        |
| B+    | 87–89%    | 3.3        |
| B     | 83–86%    | 3.0        |
| B−    | 80–82%    | 2.7        |
| C+    | 77–79%    | 2.3        |
| C     | 73–76%    | 2.0        |
| C−    | 70–72%    | 1.7        |
| D     | 60–69%    | 1.0        |
| F     | 0–59%     | 0.0        |

## Degree Classification

| GPA Range | Classification         |
|-----------|------------------------|
| 3.7–4.0   | First Class            |
| 3.3–3.69  | Upper Second Class     |
| 3.0–3.29  | Second Class           |
| 2.0–2.99  | Pass                   |
| Below 2.0 | Fail                   |

## Tech Stack

- HTML5
- CSS3 (CSS Grid, CSS Variables, animations)
- Vanilla JavaScript (no frameworks or libraries)

## Getting Started

```bash
git clone https://github.com/vithushickka/student-grade-calculator.git
cd student-grade-calculator
open index.html
```

Or simply open `index.html` in any browser — no installation needed.

## What I Learned

- Dynamic DOM manipulation with JavaScript
- Weighted average calculations
- Real-time UI updates with input events
- CSS Grid for responsive layouts
- Data-driven UI rendering

## Author

**Vithushickka Ramar**  
BSc (Hons) Computer Science — SLIIT City University  
[vithushickka@gmail.com](mailto:vithushickka@gmail.com)

## License

MIT License — free to use and modify.
