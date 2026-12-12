# Text CAPTCHA Security Assessment

Code from my bachelor's thesis at the University of Guilan. I tested how well text based CAPTCHAs hold up against OCR, and how usable they are.

## What is here

- CAPTCHA generators for different styles: simple letters, Gimpy style, numbers, equations and a hybrid of letters and an equation (`simple1.py`, `simple2.py`, `gimpy1.py`, `gimpynum1.py`, `equation1.py`, `hybrid1.py`)
- `reader1.py`: a small Tkinter app that opens a CAPTCHA image and tries to read it with Tesseract OCR, with grayscale and threshold preprocessing
- `evaluation.py`: statistics and charts comparing result sets, using NumPy, SciPy and Matplotlib
- `report (persian).pdf`: the thesis report, in Persian

## Built with

Python, Pillow, pytesseract with Tesseract OCR, Tkinter, NumPy, SciPy and Matplotlib.

## Run it

Install Tesseract OCR first, then the Python packages:

```sh
pip install pillow pytesseract numpy scipy matplotlib
python reader1.py
```

Note: `reader1.py` points to a Windows Tesseract path. Change `tesseract_cmd` if Tesseract is installed somewhere else.
