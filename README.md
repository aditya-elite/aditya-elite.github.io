# Aditya Annamalai — Portfolio

[![Live Site](https://img.shields.io/badge/Live%20Site-aditya--elite.github.io-ffb627?style=flat-square)](https://aditya-elite.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-aditya--elite-181717?style=flat-square&logo=github)](https://github.com/aditya-elite)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-aditya--annamalai-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/aditya-annamalai)

Personal portfolio website for **Aditya Annamalai** — Full Stack Developer and B.E. Computer Science & Engineering student at SSN College of Engineering, Chennai.

Built as a lightweight, zero-build static site hosted on GitHub Pages, showcasing projects, experience, skills, hackathon awards, and certificates.

---

## Live Preview

Visit **[aditya-elite.github.io](https://aditya-elite.github.io)**

## Highlights

- **Interactive 3D background** powered by Three.js (rotating wireframe blocks, torus knot, orbiting rings, and particle field reacting to scroll and cursor movement)
- **Responsive UI** with light/dark theme support (`prefers-color-scheme`), 3D card tilt interactions, and scroll-reveal animations
- **Accessibility-minded** with `prefers-reduced-motion` fallbacks and keyboard focus styles
- **Zero build step** — single-file HTML/CSS/JS deployment for fast GitHub Pages hosting

## Featured Projects

| Project | Stack | Description |
| --- | --- | --- |
| **Kaivannam** | Next.js 15, React 19, TypeScript, Prisma, SQLite, Tesseract.js | Anti-counterfeit handicraft provenance platform with SHA-256 hash-chain records, QR verification, multilingual UI (English, Hindi, Tamil), offline-tolerant registration, and on-device OCR. |
| **Shaak Finance** | React, TypeScript, Tailwind CSS | Interactive platform introducing stock markets and personal finance fundamentals to beginners. |
| **AI Career Mentor** | React, TypeScript, Tailwind CSS, Google Gemini API | Personalized career roadmaps, skill-gap analysis, and context-aware conversational mentoring. |
| **[AutoPilot Scheduler](https://github.com/aditya-elite/AutoPilot-Scheduler)** | Google OR-Tools CP-SAT, scikit-learn, Python | AI-driven production scheduling for discrete manufacturers with failure/duration prediction and dynamic re-optimization. |
| **[TraceVault](https://github.com/aditya-elite/TraceVault)** | Python, SQLite, Post-Quantum Cryptography | Offline encrypted PDF distribution (AES-256-GCM + ML-KEM-768) with leak tracing, ML-DSA-65 signed events, and a 4-node Byzantine-tolerant ledger (*Smart India Hackathon — SIH26237*). |
| **[RearGuard](https://github.com/aditya-elite/RearGuard)** | ONNX Runtime Web, WebAssembly, FastAPI, Chrome | On-device privacy guardian that detects and redacts faces and sensitive fields locally before cloud vision models see the page (*Smart India Hackathon — SIH26171*). |
| **[VibeCall AI](https://github.com/aditya-elite/VibeCall-AI)** | Android, RNNoise, Sensor Fusion | Android prototype fusing 16 kHz microphone audio with accelerometer data and RNNoise suppression (*iQOO Hackathon 2026 Chennai City Battle Finalist*). |
| **[Dynamic Traffic Simulation](https://github.com/aditya-elite/DYNAMIC-TRAFFIC-SIMULATION)** | C, Node.js, HTML | Adaptive, demand-driven urban intersection simulation powered by a native C engine and live web dashboard. |
| **BriefReady** | React, Vite, Tailwind CSS, Python, FastAPI | Team project that turns client messages into evidence-linked, editable briefs. |
| **KAAPAN** | React, TypeScript, Python, FastAPI, SQLite, Gemini API | Team project: a runtime security gateway that checks each AI agent action against user-confirmed permissions. |

## Awards & Certificates

- **Internship Certificate** — Full Stack Intern, ATRIBS Software Systems Pvt. Ltd. (June–August 2026) ([certificate](certificates/atribs-internship-2026.jpg))
- **2nd Prize** — Rush Hour 24-Hour Hackathon 2026, Sathyabama Institute of Science and Technology ([certificate](certificates/rush-hour-2026.jpg))
- **Special Mention** — ITERYX ’26 National Level 24-Hour Hackathon, St. Joseph’s College of Engineering ([certificate](certificates/iteryx-2026.jpg))
- **Finalist** — iQOO Hackathon, Chennai City Battle 2026
- **Participation** — Gemini for Bharat Challenge ([certificate](certificates/gemini-for-bharat.jpg))

## Repository Structure

```text
.
├── index.html          # Main portfolio page (HTML, CSS, Three.js scene, and interactions)
├── certificates/       # Internship, hackathon & challenge certificate images
│   ├── atribs-internship-2026.jpg
│   ├── rush-hour-2026.jpg
│   ├── iteryx-2026.jpg
│   └── gemini-for-bharat.jpg
└── README.md
```

## Run Locally

No build tools or dependencies required. Clone the repository and open `index.html` in a browser, or serve it locally:

```bash
git clone https://github.com/aditya-elite/aditya-elite.github.io.git
cd aditya-elite.github.io
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Connect

Open to collaborations, internships, and interesting engineering projects!

- **Portfolio:** [aditya-elite.github.io](https://aditya-elite.github.io)
- **GitHub:** [github.com/aditya-elite](https://github.com/aditya-elite)
- **LinkedIn:** [linkedin.com/in/aditya-annamalai](https://linkedin.com/in/aditya-annamalai)

---

<sub>&copy; 2026 Aditya Annamalai</sub>
