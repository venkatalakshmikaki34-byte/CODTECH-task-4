# CODTECH-task-4
import os
from pypdf import PdfReader, PdfWriter

def merge_pdfs(input_files, output_filename):
    """Merges a list of PDF files into a single output PDF file."""
    writer = PdfWriter()
    for file in input_files:
        if os.path.exists(file):
            writer.append(file)
    with open(output_filename, "wb") as output_file:
        writer.write(output_file)
    print(f"Merged {len(input_files)} files into '{output_filename}'")

def split_pdf(input_file, output_directory="split_pages"):
    """Splits a single PDF file into individual single-page PDF files."""
    if not os.path.exists(output_directory):
        os.makedirs(output_directory)
        
    reader = PdfReader(input_file)
    for page_num in range(len(reader.pages)):
        writer = PdfWriter()
        writer.add_page(reader.pages[page_num])
        output_filename = os.path.join(output_directory, f"page_{page_num + 1}.pdf")
        with open(output_filename, "wb") as output_file:
            writer.write(output_file)
    print(f"Split '{input_file}' into {len(reader.pages)} pages in '{output_directory}/'")

# --- Execution ---
if __name__ == "__main__":
    # Create dummy files for demonstration
    for i in range(1, 3):
        w = PdfWriter()
        w.add_blank_page(width=612, height=792)
        with open(f"doc{i}.pdf", "wb") as f:
            w.write(f)

    # 1. Merge
    merge_pdfs(["doc1.pdf", "doc2.pdf"], "combined.pdf")
    # 2. Split
    split_pdf("combined.pdf", "extracted_pages")



    ***output***
    Merged 2 files into 'combined.pdf'
Split 'combined.pdf' into 2 pages in 'extracted_pages/'
