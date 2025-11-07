# AI-based-Chrome-Extension-for-Fake-Product-Detection
AI-powered Chrome Extension for detecting fake e-commerce products using NLP-based sentiment analysis, web scraping, and data visualization.

# Chrome Extension for Fake Product Detection

This project is a simple but useful **Chrome Extension** that helps users find out whether a product on an e-commerce website might be fake or not.  
It uses **Natural Language Processing (NLP)** to analyze customer reviews and detect suspicious patterns automatically.

---

## Overview
Online shopping often includes fake or misleading products.  
My extension collects reviews and seller details from e-commerce websites, processes the text, and performs **sentiment analysis** to check if the majority of reviews look unnatural or overly positive/negative.  
The final results are shown as easy-to-understand **graphs** so users can decide if a product seems trustworthy.

---

## Features
- Extracts reviews and seller data through **web scraping**.  
- Cleans and analyzes text using **NLP and sentiment analysis**.  
- Uses **Matplotlib** to visualize the sentiment of reviews (positive, neutral, negative).  
- Works as a **Chrome Extension** with a simple, user-friendly popup.

---

##  Technologies Used
- **Python**, **pandas**, **NumPy**, **scikit-learn**
- **BeautifulSoup** for web scraping
- **Matplotlib** for visualization
- **HTML**, **CSS**, **JavaScript** for the extension interface

---

## How It Works
1. User opens a product page on an e-commerce site.  
2. The extension scrapes the product’s reviews and seller details.  
3. The backend Python script processes the text and performs sentiment analysis.  
4. The results are displayed as sentiment charts inside the extension popup.
5. finally it get a trustscore whether to buy a product or not.

---

## Output Example
- A bar or pie chart showing how many reviews are positive, neutral, or negative.  
- A warning label for products with suspicious sentiment patterns.

---

##  Future Improvements
- Connect a small **TensorFlow model** for advanced fake review detection.  
- Support for multiple e-commerce platforms like Amazon and Flipkart.  
- Add a browser notification for quick alerts.

---

### ✨ About This Project
This project was developed to combine **AI + Web Technologies** and show how NLP can help improve user trust in online shopping.  
It’s my first hands-on implementation of **sentiment analysis and data visualization** using real-world product data.
