# AIE314 Tutorial 1: Preprocessing Unstructured Data for LLM Applications

## Team Members
- Mohammed Ahmed shoukry (22100259)
- Abdelrahman Namir Ahmed Abdelkader (20100254)

## Project Description
This project involves preprocessing unstructured data from various document types (PDF, Word, Excel, PowerPoint, EPUB) and building a RAG bot capable of handling mixed media (text + images).

## How to Run the Code

1. **Clone the Repository** (or download the files):
   Ensure you have the following files in your directory:
   - `lab1.ipynb`
   - `computer_science_overview.pdf`
   - `computer_science_overview.docx`
   - `ExcelSample.xlsx`

2. **Set up a Virtual Environment (Optional but Recommended)**:
   It is good practice to run the code in a virtual environment.
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On macOS/Linux
   # or
   .venv\Scripts\activate     # On Windows
   ```

3. **Install Dependencies**:
   The notebook itself includes a cell to check and install missing dependencies, but you can also install them manually:
   ```bash
   pip install notebook PyPDF2 python-docx openpyxl nltk textblob
   ```

4. **Run the Notebook**:
   Launch Jupyter Notebook:
   ```bash
   jupyter notebook lab1.ipynb
   ```
   Or open the file in VS Code or Google Colab.

5. **Execute Cells**:
   Run the cells sequentially. The first cell will ensure all required libraries are installed and imported. The subsequent cells will process the sample documents.
