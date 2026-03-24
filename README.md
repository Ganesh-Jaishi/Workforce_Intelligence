# ALAR — Skill Gap Analyser Backend

This project is a FastAPI backend server for skill gap analysis, providing various services inlined within a single application.

## Project Structure

- `service/main.py`: Main FastAPI application and entry point.
- `service/courses.csv`: Data file used by the backend.
- `static/`: Contains HTML, CSS, and JS files for the frontend.
- `instruction.txt`: Quick instructions for running the backend.

## Requirements

Install the required Python packages:

```
pip install fastapi uvicorn[standard] python-multipart pdfplumber easyocr --break-system-packages
```

## Running the Project

1. Open a terminal and navigate to the project directory:
   ```
   cd "C:\Users\harsh\Downloads\ALAR\IIH-v6.1"
   ```
2. Start the FastAPI server:
   ```
   uvicorn service.main:app --reload --port 8000
   ```
3. The backend will be available at `http://localhost:8000`.

## Usage

- The backend serves APIs for skill gap analysis and related services.
- Static frontend files are located in the `static/` directory and can be opened in a browser for UI interaction.

## Deployment

- Ensure all dependencies are installed.
- Run the server as described above.
- Push the project to GitHub using standard git commands.

---

For more details, see comments in `service/main.py` and the `instruction.txt` file.
