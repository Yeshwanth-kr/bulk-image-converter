# ⚡ BulkImageConvert

**100% Client-Side Batch Image Converter & Responsive Breakpoint Generator**

[![Live Demo](https://img.shields.io/badge/Live_Demo-convert.yeshwanth.net-4f46e5?style=flat-square)](https://convert.yeshwanth.net)
[![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38bdf8?style=flat-square&logo=tailwindcss&logoColor=black)](https://tailwindcss.com/)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-4x100-10b981?style=flat-square&logo=lighthouse&logoColor=white)](https://pagespeed.web.dev/)

BulkImageConvert is a zero-backend browser utility built to convert, compress, and package batches of images (up to 50 files at once) directly in local browser memory. Every pixel is processed client-side using the HTML5 Canvas API and bundled via JSZip—meaning zero server uploads, instant execution, and complete file privacy.

---

## ✨ Key Features

- **100% Private & Serverless:** Images are decoded and encoded strictly in local browser RAM. Nothing is ever transmitted to an external server or API.
- **Dual-Mode Workspace:**
  - **Standard Mode:** Streamlined light interface with one-click presets (`JPG` for portal/form uploads and `PNG` for lossless transparency).
  - **Developer Mode:** Full-screen adaptive dark theme with granular controls for WebP/JPEG/PNG output, compression quality sliders (`10%–100%`), and responsive asset generation.
- **Automated Responsive Breakpoint Folders:** When outputting WebP in Developer Mode, each image can be automatically resized into `444px`, `553px`, and `1100px` variants—preventing upscaling blur on smaller assets and organizing outputs into clean sub-directories inside the downloaded `.zip` archive.
- **Smart Alpha-Channel Compositing:** Automatically layers a solid white background beneath transparent PNGs when converting to JPEG so transparent regions never render as corrupted black blocks.
- **4x100 Lighthouse Score:** Engineered with WCAG AA contrast compliance across both light and dark themes, semantic HTML, and embedded `FAQPage` JSON-LD structured data.

---

## 🛠️ Tech Stack

- **Frontend:** React, Tailwind CSS
- **Build Tool:** Vite
- **Image & Archive Engine:** Native HTML5 Canvas API, JSZip
- **Hosting & CI/CD:** Vercel via GitHub Actions

---

## 📂 Project Structure

```text
bulk-image-converter/
├── index.html              # SEO metadata & JSON-LD FAQPage schema
├── src/
│   ├── App.jsx             # Dual-mode UI, batch queue, & theme state
│   ├── utils/
│   │   └── converter.js    # HTML5 Canvas resizing & JSZip bundling logic
│   ├── index.css           # Tailwind CSS entry point
│   └── main.jsx            # React DOM root
└── package.json
```

---

## 🚀 Local Development

### 1. Clone the repository
```bash
git clone [https://github.com/Yeshwanth-kr/bulk-image-converter.git](https://github.com/Yeshwanth-kr/bulk-image-converter.git)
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

## 👤 Author

**V Yeshwanth Krishna**  
- Portfolio: [yeshwanth.net](https://yeshwanth.net)  
- GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)  
- LinkedIn: [linkedin.com/in/yeshwanth-kr](https://linkedin.com/in/yeshwanth-kr)
