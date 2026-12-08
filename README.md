# PDF Outline Extractor

Dockerized tool that extracts hierarchical document outlines (H1-H4 with page numbers) from PDF files using PyMuPDF font-size analysis, without ML dependencies.

## Features

- Works across arbitrary PDF layouts without hardcoded document templates
- Infers heading hierarchy (H1-H4) from font size distribution and styling
- Outputs structured JSON with document title and page-referenced headings
- Runs completely offline inside Docker (`linux/amd64`)

## Quick Start

### Prerequisites
- Docker
- PDF files placed in `input/`

### Run with Docker

1. Place PDFs in `input/`:
   ```bash
   mkdir -p input
   # copy PDF files into input/
   ```

2. Build the image:
   ```bash
   docker build -t pdf-outline-extractor .
   ```

3. Run the container:

   **Linux / macOS (Bash):**
   ```bash
   docker run --rm -v "$(pwd)/input:/app/input" -v "$(pwd)/output:/app/output" pdf-outline-extractor
   ```

   **Windows (PowerShell):**
   ```powershell
   docker run --rm -v "${PWD}/input:/app/input" -v "${PWD}/output:/app/output" pdf-outline-extractor
   ```

   **Windows (CMD):**
   ```cmd
   docker run --rm -v "%cd%\input:/app/input" -v "%cd%\output:/app/output" pdf-outline-extractor
   ```

4. Check `output/` for the generated JSON files (one per input PDF).

## Output Format

```json
{
  "title": "Document Title",
  "outline": [
    {
      "text": "Introduction",
      "level": "H1",
      "page": 1
    },
    {
      "text": "Background Information",
      "level": "H2",
      "page": 2
    }
  ]
}
```

## Additional Docker Usage

### Custom Input/Output Paths
```bash
docker run --rm \
  -v "/path/to/your/pdfs:/app/input" \
  -v "/path/to/save/results:/app/output" \
  pdf-outline-extractor
```

### Run Detached
```bash
docker run -d --name pdf-processor \
  -v "$(pwd)/input:/app/input" \
  -v "$(pwd)/output:/app/output" \
  pdf-outline-extractor

docker logs pdf-processor
docker stop pdf-processor && docker rm pdf-processor
```

### Force `linux/amd64` Build
```bash
docker build --platform linux/amd64 -t pdf-outline-extractor .
```

## Local Development

```bash
pip install -r requirements.txt
python main.py
```

## Constraints & Environment

- Target runtime: under 10 seconds for a 50-page PDF
- Memory budget: under 16 GB RAM, up to 8 CPU cores
- Target platform: `linux/amd64`
- Dependencies: `PyMuPDF` and `NumPy`
- Offline execution (no network calls)

## Project Structure

- `main.py` - PDF parsing and heading extraction logic
- `Dockerfile` - Container build for `linux/amd64`
- `requirements.txt` - Python dependencies
- `input/` - Source PDF directory
- `output/` - Generated JSON outlines

## Troubleshooting

- **No output generated:** Verify PDF files are placed directly inside `input/`.
- **Volume permission errors:** Run `chmod 755 input output` on Linux/macOS.
- **Large PDFs hitting memory limits:** Pass `--memory=16g` to `docker run`.
