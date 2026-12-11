# Verification report — resume extraction upgrade

## Implemented
- PDF and DOCX file-signature validation in Express and FastAPI.
- PDF page-count limit and password-protected/damaged PDF handling.
- Per-page PDF text extraction with OCR fallback.
- OCR alternatives (Tesseract PSM 6, 11 and 3) selected using confidence and text-readability heuristics rather than character count alone.
- DOCX paragraph/table traversal in document order, headers/footers, and OCR of embedded images.
- Extraction metadata and warnings returned to the React UI.
- Structured rendering of object-valued report sections instead of unconditional raw JSON output.
- Consistent 5 MB upload limit and one-file upload limit for resume analysis.
- Existing CrewAI/Groq analyzer retained.

## Checks actually run in this environment
- Python syntax compilation of `ai-service/main.py`: PASS.
- Node syntax checks for `backend/controllers/ai.controller.js`: PASS.
- Node syntax checks for `backend/middlewares/mutler.js`: PASS.
- Synthetic text-based PDF extraction through PyMuPDF: PASS.
- Synthetic DOCX paragraph/table extraction: PASS.
- Extraction quality validation on a synthetic resume-like PDF: PASS.

## Not verified here
- Live Tesseract OCR on scanned documents (requires the target Windows machine's Tesseract installation).
- Live CrewAI/Groq request (requires a valid local GROQ_API_KEY and network access).
- Full frontend production build and browser interaction (frontend dependencies were deliberately excluded from this source archive).
- MongoDB, login/authentication, Cloudinary, and end-to-end browser workflow.

## Known limitations
- OCR is inherently uncertain; this implementation does not guarantee 100% accuracy.
- Complex DOCX floating text boxes, SmartArt and unusual object layouts are not guaranteed to be extracted.
- Complex multi-column scans may still require manual review or a stronger layout-aware OCR engine.
- DOCX page count is not reported because pagination is renderer-dependent.
- The current upload limit remains 5 MB and the PDF page limit defaults to 20.
