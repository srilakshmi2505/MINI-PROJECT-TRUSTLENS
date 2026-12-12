# 🛡️ TrustLens AI — Cross-Platform Product Authenticity & Trust Analysis System

## 📌 1. Project Overview & Problem Statement
Online shopping exposes buyers to counterfeit products, misleading descriptions, mismatched packaging images, price anomalies, and unreliable sellers. Traditional price-comparison tools only answer *"Where is it cheapest?"* rather than *"Is this listing trustworthy?"*

**TrustLens AI** is an explainable, web-based decision-support system that verifies product authenticity and listing reliability before purchase. Users can inspect a product using:
* 🔍 **Product Name or Brand**
* 🔗 **Product Listing URL**
* 📸 **Uploaded Packaging Image**
## project origin  

<img width="614" height="433" alt="image" src="https://github.com/user-attachments/assets/0b006654-0257-46e7-a0e2-811d39732b0b" />

Instead of making absolute claims (*"Fake"* vs. *"Genuine"*), TrustLens AI generates an **explainable trust score** backed by transparent evidence logs, detected inconsistencies, and verifiable sources. Any unreachable platform data is explicitly labeled as **`Unavailable`** and excluded from scoring rather than guessed.

---

## 🖼️ 2. System Interface & Screenshots

### 🏠 Home Page (Multi-Modal Verification)

<img width="534" height="372" alt="image" src="https://github.com/user-attachments/assets/ae98fb8a-e811-404f-b880-ad84007e50ca" />


### ⚖️ Cross-Platform Authenticity & Price Comparison

<img width="516" height="365" alt="image" src="https://github.com/user-attachments/assets/ba94a996-f660-4d1a-9841-643a5b947ae2" />


### 📷 Computer Vision & OCR Image Scan

<img width="492" height="327" alt="image" src="https://github.com/user-attachments/assets/85f1d0e8-5172-4077-9f25-42b598a75566" />


### 📊 Explainable Trust Score & Evidence Logs

<img width="552" height="422" alt="image" src="https://github.com/user-attachments/assets/f3f2b3bf-88d7-47c2-ba08-fa15efd93655" />


---

## 🏗️ 3. System Architecture & Tech Stack
The application uses a layered full-stack and computer-vision architecture:

| Layer | Technologies | Role |
| :--- | :--- | :--- |
| **🖥️ Front End** | React.js, Vite | Interactive search bar, URL analyzer, image upload panel, and trust report UI |
| **⚙️ Back End** | Node.js, Express.js | REST API endpoints, request routing, attribute comparison, and scoring engine |
| **👁️ CV & OCR Engine** | Python, OpenCV, EasyOCR | Image pre-processing, SIFT/ORB feature matching, OCR label extraction, and GS1 barcode decoding |
| **🗄️ Database** | SQLite | Relational storage for products, official brand references, platform listings, and sellers |

---

## 🧩 4. Core System Modules
1. **🔎 Product Search Module:** Normalizes search queries and retrieves matching product records and platform listings.
2. **🌐 Product URL Module:** Extracts listing attributes from supported e-commerce links and flags blocked/missing fields as `Unavailable`.
3. **📸 Image Verification Module:** Pre-processes uploaded photos with **OpenCV**, compares packaging similarity against official reference images, reads printed labels via **EasyOCR**, and decodes **GS1/GTIN barcodes**.
4. **📊 Product Comparison Module:** Places listing attributes (`Name`, `Brand`, `Price`, `Size`, `Ingredients`, `Availability`) side by side against official reference records (`Matches`, `Differs`, or `Unavailable`).
5. **🧠 Trust Analysis Module:** Weighs individual evidence checks to calculate an explainable trust rating (`Higher`, `Moderate`, or `Lower` trust).
6. **💾 Database Module:** Manages relational records across four tables: `product`, `reference`, `listing`, and `seller`.
7. **📋 Results Module:** Renders the comparison matrix, trust score, point deductions, and source links.

---

## ⚖️ 5. Explainable Trust Scoring Scheme

| Evidence Check | What Is Compared | Weight |
| :--- | :--- | :--- |
| **🏷️ Product Identity** | Listed name & brand vs. official brand record | **High (3)** |
| **🔢 Barcode / GTIN** | Decoded barcode number vs. stored product GTIN | **High (3)** |
| **📝 Label Text (OCR)** | Extracted packaging text vs. official label text | **High (3)** |
| **🧪 Ingredients & Size** | Listed ingredients/pack size vs. official specifications | **Medium (2)** |
| **🖼️ Image Similarity** | Uploaded image features & layout vs. official reference image | **Medium (2)** |
| **💰 Price Anomaly** | Listed price vs. cross-platform range & official MSRP | **Medium (2)** |
| **🏪 Seller Information** | Seller authorization, ratings, and history | **Low (1)** |


## 🚀 6. Future Roadmap
* 🔌 Integrate additional authorized brand and marketplace APIs.
* 📈 Add historical price tracking with source timestamps.
* 🗂️ Expand product categories and downloadable PDF audit reports.
