# Topic 4: Document AI (Snowflake Cortex)

This section covers **Document AI** concepts, requirements, limitations, troubleshooting, and best practices as part of the **Snowflake SnowPro Specialty – Generative AI** preparation.

📘 Reference Repository:  
https://github.com/augustorosa/snowflake-snowpro-specialty-genai-study-notes

---

## 📄 What is Document AI?

**Snowflake Document AI** enables you to extract structured information from unstructured documents such as PDFs, images, and text files using Snowflake Cortex ML models.

---

## ✅ Document Requirements

Documents processed by Document AI **must meet all of the following requirements**:

### 📌 Page & Size Limits
- **Maximum pages:** 125 pages
- **Maximum file size:** 50 MB
- **Page dimensions:** ≤ **1200 x 1200 mm**

### 📌 Image Requirements
- **Minimum resolution:** 50 x 50 pixels  
- **Maximum resolution:** 10,000 x 10,000 pixels

### 📌 Supported File Formats
Document AI supports only the following formats:

- `PDF`
- `PNG`
- `DOCX`
- `EML`
- `JPEG`, `JPG`
- `HTM`, `HTML`
- `TEXT`, `TXT`
- `TIF`, `TIFF`

❌ Unsupported formats (example): CSV, XLSX, JSON

---

## 🔐 Internal Stage Requirement (IMPORTANT)

When creating an **internal stage** for Document AI, encryption **must** be set to:

### ✅ Correct Stage Creation Example

```sql
CREATE OR REPLACE STAGE my_pdf_stage
  DIRECTORY = (ENABLE = TRUE)
  ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE');


