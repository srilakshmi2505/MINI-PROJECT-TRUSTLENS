# MINI-PROJECT-TRUSTLENS
AI-Based Cross-Platform Product Authenticity Verification and Trust Analysis System for E-Commerce
# 🛡️ TrustLens AI — Cross-Platform Product Authenticity & Trust Analysis System

**TrustLens AI** is a full-stack, explainable AI web application designed to help online shoppers evaluate the authenticity and reliability of e-commerce product listings before purchasing. Unlike traditional price-comparison tools that only find the cheapest listing, TrustLens AI cross-checks product metadata, pricing anomalies, packaging images, OCR label text, and barcodes against official brand reference data to produce an **explainable trust score**.

---

## ✨ Key Features

* **Multi-Modal Product Search:** Search and verify products using a **product name/brand**, a **product URL**, or an **uploaded packaging image**.
* **Cross-Platform Product Comparison:** Compares product names, prices, sizes/variants, descriptions, and ingredients side by side across supported e-commerce platforms and official reference records.
* **Computer Vision & Label Verification:**
  * **Image Similarity:** Pre-processes and compares uploaded product images against official reference images using **OpenCV** (SIFT/ORB feature matching).
  * **OCR Label Extraction:** Reads printed packaging text and ingredient lists using **EasyOCR** to flag missing or altered text.
  * **Barcode / GTIN Decoding:** Decodes GS1 barcodes from images to retrieve and cross-verify official product records.
* **Explainable Trust Scoring (XAI):** Generates a weighted trust score (`Higher`, `Moderate`, or `Lower` trust) accompanied by transparent factor logs, reasons for point deductions, and evidence sources.
* **Honest Missing-Data Handling:** Explicitly marks unreachable platform details as `"Unavailable"` and excludes them from scoring rather than guessing.

---

## 🏗️ System Architecture & Tech Stack

| Layer / Component | Technologies | Purpose |
| :--- | :--- | :--- |
| **Front End** | React.js, Vite | Search interface, URL analyzer, image upload, and trust report dashboard |
| **Back End** | Node.js, Express.js | REST API endpoints, request routing, and module coordination |
| **CV & OCR Services** | Python, OpenCV, EasyOCR | Image pre-processing, feature matching, OCR text extraction, and barcode decoding |
| **Database** | SQLite | Relational storage for products, official references, platform listings, and sellers |

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com
cd trustlens-ai
```

### 2. Setup Python CV/OCR Service
```bash
cd python-service   # Update folder name to match your directory
pip install -r requirements.txt
```

### 3. Setup Backend (Node.js & Express)
```bash
cd backend          # Update folder name to match your directory
npm install
npm start
```

### 4. Setup Frontend (React + Vite)
```bash
cd frontend         # Update folder name to match your directory
npm install
npm run dev
```

---

## 📄 Project Documentation

* Full Mini Project Report: [`docs/TrustLens_AI_Project_Report.pdf`](docs/TrustLens_AI_Project_Report.pdf)
* Submitted in partial fulfillment for the degree of **B.Tech CSE-AIML**, School of Technology, **The Apollo University**.

---

## ⚠️ Disclaimer

TrustLens AI is a decision-support tool that highlights suspicious inconsistencies and evidence-based risk indicators. It does not serve as a definitive legal claim of whether an item is counterfeit or genuine.
