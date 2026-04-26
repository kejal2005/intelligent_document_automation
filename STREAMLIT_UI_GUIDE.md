# Streamlit UI Setup and Running Instructions

## Overview
The Streamlit UI (`ui_app.py`) provides a clean, interactive interface for the Intelligent Document Automation System without modifying any core logic.

## Prerequisites

1. **Python 3.7+** installed
2. **Virtual environment** activated (recommended)
3. **All dependencies** installed

## Installation Steps

### 1. Install Dependencies

If you haven't already installed Streamlit, run:

```bash
pip install -r requirements.txt
```

This will install:
- `streamlit==1.28.1` (new)
- All existing dependencies (pytesseract, opencv-python, pillow, pdf2image, pandas, openpyxl)

### 2. Verify Installation

Check if Streamlit is installed:

```bash
streamlit --version
```

Expected output: `Streamlit, version 1.28.1`

## Running the UI

### Basic Command

```bash
streamlit run ui_app.py
```

### What Happens

1. **Development server starts** on `http://localhost:8501`
2. **Browser opens automatically** (or manually open the URL)
3. **UI interface loads** with three tabs:
   - 📤 **Upload & Process**: Upload PDFs and run the pipeline
   - 📊 **Results**: View extracted fields, classifications, and matching results
   - 📈 **Metrics**: View evaluation metrics (Accuracy, Precision, Recall, F1)

## Using the UI

### Step 1: Upload PDFs
1. Click **"Choose PDF files"** in the upload section
2. Select one or more PDF documents
3. View the file count in the info box

### Step 2: Run Pipeline
1. Click **"🚀 Run Verification"** button
2. Watch the progress updates:
   - Step 1: PDF → Images
   - Step 2: Image preprocessing
   - Step 3: OCR text extraction
   - Step 4: Document classification
   - Step 5: Field extraction
   - Step 6: Semantic matching (if 2+ documents)
   - Step 7: Metrics computation

### Step 3: View Results
1. Navigate to **"📊 Results"** tab
2. Expand document sections to see:
   - **Extracted Fields**: Client Name, Organization, Address, Currency
   - **Document Classification**: Type and confidence
   - **Semantic Matching**: Field matching across documents with:
     - Pattern Score (60% weight)
     - Semantic Score (40% weight)
     - Final Score (0-1 scale)
     - Match Decision (green ✓ if ≥0.75, red ✗ if <0.75)

### Step 4: View Metrics
1. Navigate to **"📈 Metrics"** tab
2. View evaluation metrics:
   - **Accuracy**: Overall correctness
   - **Precision**: True positives among predicted matches
   - **Recall**: True positives among actual matches
   - **F1 Score**: Harmonic mean of precision and recall
3. View **Confusion Matrix**: TP, TN, FP, FN values

## File Organization

Files are automatically saved to:
```
project_root/
├── input_pdfs/           ← Uploaded files (with timestamp prefix)
├── images/              ← Converted PDF images
├── images/preprocessed/ ← Preprocessed images for OCR
├── extracted_text/      ← OCR extracted text files
└── output/              ← Excel export files
```

## Important Notes

### Safety Guarantees
✅ **No core logic modified** - All backend functions remain unchanged  
✅ **No hardcoded results** - All outputs from actual processing  
✅ **Real pipeline execution** - Every click runs the complete pipeline  
✅ **Modular design** - UI only calls existing functions  

### File Handling
- **Unique filenames**: Timestamp prefix prevents overwriting
- **Automatic cleanup**: Processing creates working directories as needed
- **Persistent storage**: Results saved in `output/` directory

### Performance
- **Single document**: Field extraction only (no matching)
- **2+ documents**: Full pipeline with semantic matching
- **Processing time**: Depends on PDF size and system resources (typically 10-60 seconds)

## Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'streamlit'"
**Solution**: Run `pip install streamlit==1.28.1`

### Issue: "No PDF files found"
**Solution**: 
1. Check that files are in `input_pdfs/` directory
2. Verify they have `.pdf` extension
3. Use the UI file uploader to add files

### Issue: "Tesseract not found"
**Solution**: 
1. Install Tesseract OCR separately
2. On Windows: https://github.com/UB-Mannheim/tesseract/wiki
3. Add to PATH or configure in Python

### Issue: Server won't start
**Solution**: 
1. Check if port 8501 is available
2. Run: `streamlit run ui_app.py --server.port=8502`
3. Verify all dependencies installed: `pip list`

## Advanced Options

### Change Server Port
```bash
streamlit run ui_app.py --server.port=8502
```

### Run in Production Mode
```bash
streamlit run ui_app.py --logger.level=error
```

### Disable Browser Auto-Open
```bash
streamlit run ui_app.py --browser.gatherUsageStats=false
```

## Architecture Overview

```
UI Layer (ui_app.py)
  │
  ├─→ PDF to Images [batch_convert_pdfs]
  ├─→ Preprocess Images [batch_preprocess_images]
  ├─→ OCR Extraction [batch_ocr_images]
  ├─→ Classification [classify_documents]
  ├─→ Field Extraction [extract_fields_from_documents]
  ├─→ Semantic Matching [perform_multi_document_matching]
  └─→ Metrics Computation [compute_metrics_from_results]
```

## Example Workflow

1. **Start UI**: `streamlit run ui_app.py`
2. **Upload**: Add 2-3 sample PDFs (e.g., invoices, quotations, contracts)
3. **Process**: Click "Run Verification"
4. **View Results**: See extracted fields and match decisions
5. **Check Metrics**: Review accuracy, precision, recall, F1 score

## Contact & Support

For issues with:
- **Backend logic**: Check `src/` modules
- **UI features**: Review `ui_app.py` code
- **Dependencies**: Run `pip install -r requirements.txt --upgrade`

---

**Last Updated**: April 2024  
**Framework**: Streamlit 1.28.1  
**Python**: 3.7+  
**Status**: ✅ Production Ready
