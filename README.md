# Cyber Threat Landscape Brief

**Understanding Cyber Threats and Staying Protected in the Digital World.**

A complete, beginner-friendly cybersecurity research and awareness web application built with React, Vite, Tailwind CSS, Lucide Icons, Chart.js, and jsPDF. It explains the five most common cyber threats affecting college students and small businesses, backed by verified statistics and advisories from **CERT-In**, **CISA**, **Verizon DBIR (2024 & 2025)**, **FBI IC3 (2023 & 2024)**, and **ENISA**.

## Features

- **Home Dashboard**: Project overview, custom cybersecurity SVG illustration, 5 interactive threat cards, verified threat statistics with a Chart.js horizontal bar chart, why cybersecurity awareness matters, an interactive 5-habit safety checklist, and a 5-question awareness quiz with score calculation and explanations.
- **5 Common Cyber Threats Explorer**: Detailed expandable sections (`A. What is it?`, `B. How does it work?`, `C. Warning signs`, `D. Real-world example`, `E. Impact`, `F. Prevention methods`, `G. Trusted sources`) covering:
  1. Phishing Attacks
  2. Weak Passwords
  3. Ransomware Attacks
  4. Public Wi-Fi Attacks
  5. Fake and Malicious Mobile Applications
- **Two-Page Academic PDF Report**: Strictly 2-page A4 report generated via `jsPDF` (`Cyber-Threat-Landscape-Brief-Report.pdf`), also pre-generated at `public/downloads/Cyber-Threat-Landscape-Brief-Report.pdf`.
- **One-Page Awareness Poster**: `"STAY SAFE ONLINE!"` dark-navy cybersecurity poster downloadable in both high-resolution PNG (`1600×2260`) and one-page A4 PDF (`public/downloads/Stay-Safe-Online-Poster.pdf`).
- **Trusted References**: Dedicated references section with clickable links to CERT-In, CISA, Verizon DBIR, FBI/IC3, and ENISA.

## Run Locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173/`).

## Build for Production

```bash
npm run build
npm run preview
```
