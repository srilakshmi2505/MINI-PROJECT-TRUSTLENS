# 🛡️ TrustLens AI — Cross-Platform Product Authenticity & Trust Analysis System

**TrustLens AI** is a full-stack, explainable AI (XAI) web application designed to help online shoppers evaluate the authenticity and reliability of e-commerce product listings before purchasing. Unlike traditional price-comparison tools that only answer *"Where is it cheapest?"*, TrustLens AI cross-checks product metadata, pricing anomalies, packaging images, OCR label text, and barcodes against official brand reference data to produce an **explainable trust score**.

---

## 📌 Problem Statement

Online marketplaces expose shoppers to five major listing risks:
1. **Counterfeit or Imitation Products:** Items mimicking known brand names, logos, or packaging.
2. **Misleading Descriptions:** Exaggerated claims, hidden variants/sizes, or copied product descriptions.
3. **Image Mismatches:** Listing photos that differ from official packaging labels or designs.
4. **Price Anomalies:** Listings priced suspiciously far below the normal market range or official MSRP.
5. **Unreliable Sellers:** Sellers with little history, missing authorization, or inconsistent listing details.

**TrustLens AI** addresses these gaps by combining cross-platform comparison with computer-vision inspection and transparent scoring—while explicitly marking unreachable data as **`Unavailable`** rather than guessing.

---

## ✨ Key Features

* **🔍 Multi-Modal Product Verification:** Inspect products using a **product name/brand**, a **product listing URL**, or an **uploaded packaging photo**.
* **⚖️ Cross-Platform Attribute Comparison:** Compares product name, brand, price, size/variant, description, ingredients, and availability side by side (`Matches`, `Differs`, or `Unavailable`).
* **👁️ Computer Vision & Label Inspection:**
  * **Image Similarity:** Pre-processes images with **OpenCV** and compares visual packaging features (SIFT/ORB) against official reference images.
  * **OCR Label Extraction:** Reads printed label text and ingredient lists using **EasyOCR** to detect missing, misspelled, or altered words.
  * **Barcode / GTIN Decoding:** Decodes GS1 barcodes (EAN/UPC) to retrieve and cross-check official trade-item records.
* **🧠 Explainable Trust Assessment (XAI):** Outputs a weighted trust level (`Higher`, `Moderate`, or `Lower` trust) alongside itemized evidence logs, reasons for point deductions, and verifiable source links.
* **🛡️ Honest Missing-Data Handling:** Missing or restricted platform attributes are excluded from the denominator so incomplete listings are never unfairly penalized or rewarded.

---

## 🏗️ System Architecture & Tech Stack

TrustLens AI follows a three-layer modular architecture:

```text
┌─────────────────────────────────────────────────────────────────┐
│  PRESENTATION LAYER (React.js + Vite)                           │
│  Search Bar • URL Analyzer • Image Upload • Trust Report UI     │
└───────────────────────────────┬─────────────────────────────────┘
                                │ REST API (JSON)
┌───────────────────────────────▼─────────────────────────────────┐
│  APPLICATION LAYER (Node.js + Express.js)                       │
│  Request Routing • Attribute Comparison • Trust Scoring Engine  │
└───────┬───────────────────────┬───────────────────────┬─────────┘
        │                       │                       │
┌───────▼───────┐       ┌───────▼───────┐       ┌───────▼─────────┐
│ PYTHON ENGINE │       │   DATABASE    │       │ EXTERNAL DATA   │
│ OpenCV (SIFT) │       │    SQLite     │       │ Brand & Retail  │
│ EasyOCR, GTIN │       │ 4 Core Tables │       │ Product Sources │
└───────────────┘       └───────────────┘       └─────────────────┘
```

| Component | Technologies | Purpose |
| :--- | :--- | :--- |
| **Front End** | React.js, Vite | Responsive UI for search, URL verification, image scan, and audit dossiers |
| **Back End** | Node.js, Express.js | REST endpoints, module orchestration, and weighted trust calculation |
| **CV & OCR Services** | Python, OpenCV, EasyOCR | Image pre-processing, SIFT/ORB feature matching, OCR text reading, and barcode decoding |
| **Database** | SQLite | Lightweight relational storage for products, official references, listings, and sellers |

---

## 🧩 Core System Modules

| # | Module | Responsibility |
| :--- | :--- | :--- |
| **1** | **Product Search Module** | Normalizes text queries and searches canonical product records and listings. |
| **2** | **Product URL Module** | Extracts listing details from supported e-commerce links; flags unsupported/blocked fields as `Unavailable`. |
| **3** | **Image Verification Module** | Resizes/converts uploaded photos with OpenCV, checks visual similarity, runs EasyOCR, and decodes barcodes. |
| **4** | **Product Comparison Module** | Evaluates listing attributes against official reference data (`Matches`, `Differs`, `Unavailable`). |
| **5** | **Trust Analysis Module** | Weighs all available checks into a normalized trust score with plain-language explanations. |
| **6** | **Database Module** | Manages relational records across `product`, `reference`, `listing`, and `seller` tables. |
| **7** | **Results Module** | Presents the side-by-side comparison table, trust score, factor deductions, and source links. |

---

## ⚖️ Explainable Trust Scoring Method

Each evidence check evaluates to **Consistent**, **Inconsistent**, or **Unavailable**:

| Evidence Check | What Is Compared | Example Inconsistency | Weight |
| :--- | :--- | :--- | :---: |
| **Product Identity** | Listed name & brand vs. official reference record | Misspelled or altered brand name | **High (3)** |
| **Barcode / GTIN** | Decoded barcode number vs. stored product GTIN | Barcode belongs to a different product | **High (3)** |
| **Label Text (OCR)** | Extracted packaging text vs. official label text | Missing or altered label wording | **High (3)** |
| **Ingredients & Size** | Listed ingredients/net quantity vs. reference | Different ingredient list or pack size | **Medium (2)** |
| **Image Similarity** | Uploaded photo features vs. official package image | Logo or packaging layout differs | **Medium (2)** |
| **Price Anomaly** | Listed price vs. cross-platform range & MSRP | Price far below normal market range | **Medium (2)** |
| **Seller Information** | Seller details, ratings, and authorization across listings | Unverified seller or high return/complaint rate | **Low (1)** |


## 🗄️ Database Schema (SQLite)

| Table | Key Columns | Description |
| :--- | :--- | :--- |
| **`product`** | `product_id (PK)`, `name`, `brand`, `category`, `size` | Canonical identity of a product |
| **`reference`** | `reference_id (PK)`, `product_id (FK)`, `official_name`, `image`, `ingredients`, `label_text` | Official brand baseline used for verification |
| **`listing`** | `listing_id (PK)`, `product_id (FK)`, `seller_id (FK)`, `platform`, `price`, `URL` | Platform-specific product offers |
| **`seller`** | `seller_id (PK)`, `name`, `platform`, `notes` | Seller reliability and authorization metadata |

---

## 🔄 System Workflow

1. **Input:** User enters a product name/brand, pastes a listing URL, or uploads a product image.
2. **Retrieval:** Backend queries the SQLite database and supported product sources.
3. **Inspection:** OpenCV, EasyOCR, and barcode decoders analyze any uploaded image while metadata is compared against official records.
4. **Scoring:** Trust analysis module calculates the weighted score and compiles itemized evidence logs.
5. **Report:** UI displays the side-by-side comparison table, trust level, and source links.

---

## ⚙️ Installation & Setup


### 1. Setup Python CV & OCR Services
```bash
cd python-service   
pip install -r requirements.txt
```

### 2. Setup Backend (Node.js & Express)
```bash
cd backend          
npm install
npm start
```

### 3. Setup Frontend (React + Vite)
```bash
cd frontend         
npm install
npm run dev
```

## ⚠️ Disclaimer & Ethical Use

* **Decision-Support Tool Only:** TrustLens AI is designed solely as an informational decision-support tool to help buyers spot suspicious listing inconsistencies and risk indicators before purchasing.
* **No Absolute or Legal Claims:** Because image quality, lighting, and third-party platform data can vary, the system intentionally avoids declaring any product or seller as definitively *"Fake"* or *"Genuine"* as a legal finding.
* **Transparent Evidence:** Every trust score is accompanied by the specific checks performed, the reasons for any deductions, and the sources of the underlying data so users can verify the findings directly with the official brand.
* **Honest Missing-Data Handling:** When product attributes cannot be retrieved from a platform, they are explicitly marked as **`Unavailable`** and excluded from the score calculation rather than being estimated or fabricated.
* **User Privacy:** Uploaded packaging images are processed strictly to fulfill the requested verification check and are not used for unauthorized tracking or third-party data sharing.



