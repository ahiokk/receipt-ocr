# Reading receipts with OCR and a local language model

[Read in Russian](README_RU.md)

![Receipt processing with Tesseract and Qwen](assets/project-banner-en.svg)

This notebook turns a scanned receipt into four JSON fields and uses them to answer a question about the purchase. In the five examples I checked, every response was valid JSON. **None matched all four reference fields.**

[Open the notebook](receipt-ocr-qa-mvp.ipynb) | [See the sample receipt](assets/sample-receipt.png)

## From a scan to an answer

1. Load a receipt from `jsdnrs/ICDAR2019-SROIE` and preprocess the image with Pillow.
2. Run Tesseract through `pytesseract` to extract the text.
3. Ask a local `qwen2.5:7b` model for the company, address, date and total. The notebook uses the OpenAI SDK with a compatible local endpoint.
4. Validate the output, record extraction problems and compare the fields against the reference.
5. Answer a question using the extracted data.

## What the five examples showed

| Check | Matches | Rate |
| --- | ---: | ---: |
| JSON parsed successfully | 5/5 | 100% |
| All four fields matched | 0/5 | 0% |
| `company` | 1/5 | 20% |
| `address` | 1/5 | 20% |
| `date` | 2/5 | 40% |
| `total` | 2/5 | 40% |

This is a small diagnostic sample. It shows why checking the output format alone misses mistakes in the extracted values. A wrong total can still produce a convincing answer to a purchase question.

## Run locally

Install Tesseract OCR, copy [.env.example](.env.example) to `.env` and install the Python dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Check the executable path and the local model server. The example uses these Windows settings.

```text
TESSERACT_CMD=C:\Program Files\Tesseract-OCR\tesseract.exe
LLM_BASE_URL=http://127.0.0.1:11434/v1
LLM_API_KEY=ollama
LLM_MODEL=qwen2.5:7b
```

Make sure the model is available at the configured endpoint. Open [receipt-ocr-qa-mvp.ipynb](receipt-ocr-qa-mvp.ipynb) in Jupyter and run the cells in order. Some cells set the server URL and model directly, so check the notebook as well as `.env` if you change either one.
