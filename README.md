# AKG Cloud Migration Project – Day 1 ✅

## 🔧 Tools Used
- **Azure Data Factory (ADF)**
- **Azure Blob Storage**
- **Azure Portal**

## 🎯 Objective
Set up foundational components of the pipeline:
- Create Resource Group, Storage Account, ADF
- Prepare Landing and Raw zones (containers)
- Upload sample file
- Build first pipeline to move data from Landing to Raw

## 📁 Folder Structure (Blob Containers)
akgdatastore (Storage Account)
├── akg-landing ← Landing Zone (external/raw files)
└── akg-raw ← Raw Zone (for further processing)

## 📌 Steps Performed

### 1. Created Resources
- Resource Group: `akg-rg`
- Storage Account: `akgdatastore`
- Containers:
  - `akg-landing`
  - `akg-raw`
- Azure Data Factory: `akg-adf-dev`

---

### 2. Uploaded File to Landing Zone
- **Filename**: `products.csv`
- **Sample Data**:
product_id,product_name,category
101,Laptop,Electronics
102,Desk,Furniture
103,Mouse,Electronics

---

### 3. Created Linked Service
- **Linked Service Name**: `LS_AKG_Blob`
- **Connection**: Azure Blob Storage
- **Authentication**: Account Key
- **Integration Runtime**: AutoResolveIntegrationRuntime (default)

---

### 4. Created Datasets
- **Source Dataset**: `DS_AKG_Products_Landing`
  - Format: DelimitedText
  - Container: `akg-landing`
  - File: `products.csv`
- **Sink Dataset**: `DS_AKG_Products_Raw`
  - Format: DelimitedText
  - Container: `akg-raw`
  - File: `products.csv`

---

### 5. Created Pipeline: `PL_AKG_LandingToRaw`
- **Activity**: Copy Data
- **Source**: `DS_AKG_Products_Landing`
- **Sink**: `DS_AKG_Products_Raw`

---

## 🔍 Why These Choices?
| Component | Why |
|----------|-----|
| **Two containers** | Separate Landing (external) and Raw (internal raw layer) aligns with Medallion-like architecture. |
| **Linked Service** | Abstracts the connection details so multiple datasets can reuse it. |
| **Datasets** | Defines file format/location for Source and Sink. |
| **Pipeline** | Core logic to orchestrate data movement. |
| **Copy Activity** | First step in any ETL/ELT pipeline. |

---

## ✅ Outcome
Successfully moved data from **akg-landing** to **akg-raw** via ADF pipeline. This simulates ingestion of raw external data into AKG’s internal lake.
