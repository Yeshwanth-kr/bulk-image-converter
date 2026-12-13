# ⚡ BulkImageConvert

**100% Client-Side Batch Image Converter & Responsive Breakpoint Generator**

[![Live Demo](https://img.shields.io/badge/Live-convert.yeshwanth.net-4f46e5?style=flat-square&logo=vercel&logoColor=white)](https://convert.yeshwanth.net/)
[![React](https://img.shields.io/badge/React_19-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite_8-646cff?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-38bdf8?style=flat-square&logo=tailwindcss&logoColor=black)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/Yeshwanth-kr/bulk-image-converter/actions)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-4x100-10b981?style=flat-square&logo=lighthouse&logoColor=white)](https://pagespeed.web.dev/)

BulkImageConvert is a zero-backend browser utility built to convert, compress, and package batches of images (up to 50 files at once) directly in local browser memory. Every pixel is processed client-side using the HTML5 Canvas API and bundled via JSZip—meaning zero server uploads, instant execution, and complete file privacy.

🔗 **Live Application:** [convert.yeshwanth.net](https://convert.yeshwanth.net/)

---

## ✨ Key Features

- **100% Private & Serverless:** Images are decoded and encoded strictly in local browser RAM. Nothing is ever transmitted to an external server or API.
- **Dual-Mode Workspace:**
  - **Standard Mode:** Streamlined light interface with one-click presets (`JPG` for portal/form uploads and `PNG` for lossless transparency).
  - **Developer Mode:** Full-screen adaptive dark theme with granular controls for WebP/JPEG/PNG output, compression quality sliders (`10%–100%`), and responsive asset generation.
- **Automated Responsive Breakpoint Folders:** When outputting WebP in Developer Mode, each image can be automatically resized into `444px`, `553px`, and `1100px` variants—preventing upscaling blur on smaller assets and organizing outputs into clean sub-directories inside the downloaded `.zip` archive.
- **Smart Alpha-Channel Compositing:** Automatically layers a solid white background beneath transparent PNGs when converting to JPEG so transparent regions never render as corrupted black blocks.
- **SEO & Agentic Discovery Ready:** Engineered with WCAG AA contrast compliance, structured JSON-LD (`WebApplication` and `FAQPage`), `sitemap.xml`, `robots.txt`, `llms.txt`, and an ARD v0.91 compliant `.well-known/ard.json` manifest.

---

## 🛠️ Tech Stack & DevOps

- **Frontend:** React 19, Tailwind CSS 4 (`@tailwindcss/vite`)
- **Build & Tooling:** Vite 8 (Rolldown), ESLint 10 (Flat Config)
- **Image & Archive Engine:** Native HTML5 Canvas API, JSZip
- **Containerization:** Multi-stage Docker build (`node:22-alpine` -> hardened `nginx:stable-alpine`) & Docker Compose
- **CI/CD & Quality Gates:** GitHub Actions (ESLint `--max-warnings 0`, Vite production build, Trivy security scanning, Vercel CLI deployment, and Lighthouse CI audits)
- **Dependency Automation:** Dependabot weekly updates (`npm`, `github-actions`, `docker`) with automated PR squash-merging

---

## 📂 Project Structure

```text
bulk-image-converter/
├── .github/
│   ├── workflows/                      # CI/CD, security checks, Vercel deploy & Lighthouse CI
│   └── dependabot.yml                  # Automated weekly dependency & Docker image updates
├── public/
│   ├── .well-known/
│   │   └── ard.json                    # Agentic Resource Discovery (ARD v0.91) manifest
│   ├── apple-touch-icon.png            # iOS home screen icon (180x180)
│   ├── favicon-96x96.png               # High-DPI PNG favicon
│   ├── favicon.ico                     # Multi-size legacy ICO favicon
│   ├── llms.txt                        # LLM & AI agent documentation
│   ├── robots.txt                      # Crawler directives
│   ├── site.webmanifest                # Web App Manifest
│   ├── sitemap.xml                     # XML sitemap
│   ├── web-app-manifest-192x192.png    # PWA maskable icon (192x192)
│   └── web-app-manifest-512x512.png    # PWA maskable icon (512x512)
├── src/
│   ├── utils/
│   │   └── converter.js                # HTML5 Canvas resizing & JSZip bundling logic
│   ├── App.css                         # Custom component styles
│   ├── App.jsx                         # Dual-mode UI, batch queue, & theme state
│   ├── index.css                       # Tailwind CSS entry point
│   └── main.jsx                        # React 19 DOM entry point
├── docker-compose.yml                  # Local container orchestration with healthcheck
├── Dockerfile                          # Multi-stage Node + Nginx production container build
├── eslint.config.js                    # ESLint 10 flat configuration
├── index.html                          # SEO metadata, PWA links & JSON-LD schemas
├── package.json
├── vercel.json                         # SPA routing rewrites & security/cache headers
└── vite.config.js                      # Vite & Tailwind CSS plugin configuration
```

---

## 🚀 Local Development

### 1. Clone the repository
```bash
git clone https://github.com/Yeshwanth-kr/bulk-image-converter.git
cd bulk-image-converter
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables (Optional)
Create a `.env` file in the project root if you want to enable the optional UPI support link:
```env
VITE_UPI_ID=your-upi-id@bank
VITE_PAYEE_NAME=Your Name
```

### 4. Start the development server
```bash
npm run dev
```

### 5. Lint and build for production
```bash
npm run lint
npm run build
```

---

## 🐳 Docker Deployment

Build and run the production Nginx container locally via Docker or Docker Compose:

```bash
# Using Docker Compose
docker compose up -d --build

# Or using Docker CLI directly
docker build -t bulk-image-converter:latest .
docker run -d -p 8080:80 --name bulk-image-converter bulk-image-converter:latest
```

The application will be available at `http://localhost:8080`.

---

## ⚙️ CI/CD & Quality Automation

- **Pull Request & Push Checks:** Every commit runs `npm ci`, ESLint (`--max-warnings 0`), a Vite production build, and a Trivy vulnerability scan.
- **Production Pipeline:** Merges to `main` deploy to Vercel via CLI and run automated **Lighthouse CI** audits against `https://convert.yeshwanth.net`.
- **Branch Protection:** `main` is protected by a strict ruleset requiring up-to-date branches and passing status checks before merging.

---

## 👤 Author

**V Yeshwanth Krishna**  
- Portfolio: [yeshwanth.net](https://yeshwanth.net)  
- GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)  
- LinkedIn: [linkedin.com/in/yeshwanth-kr](https://linkedin.com/in/yeshwanth-kr)