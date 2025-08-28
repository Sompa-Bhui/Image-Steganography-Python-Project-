# 🖼️ Image Steganography (Python Project)

This is a simple **Python project** that hides and reveals secret messages inside images using the **Least Significant Bit (LSB)** method.  

---

## 📌 Summary
- Developed in **Python**  
- Uses **stegano** library  
- Can **hide messages** inside PNG/JPG images  
- Can **decode and reveal hidden messages** from stego images  
- Runs on **Google Colab** or locally  

---

## ▶️ How it Works
1. Upload an image (e.g., `mypic.jpg`)  
2. Enter your secret message (e.g., `Hello World`)  
3. A new image is generated (`secret_mypic.jpg`) containing the hidden message  
4. Run decode option to reveal the hidden message  

---

## ⚙️ Requirements
- Python 3  
- stegano library  

Install dependency:  
```bash
pip install stegano
