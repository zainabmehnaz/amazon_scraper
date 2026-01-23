# Amazon Product Scraper 🛒

A Python-based Amazon product scraper built using **Playwright** that extracts **detailed product information** from Amazon listings.  
This project demonstrates real-world web scraping practices using modern tools.

⚠️ **Disclaimer**: This project is for **educational purposes only**. Scraping Amazon may violate their Terms of Service. Use responsibly.

---

## 🚀 Features

The scraper extracts a rich set of product data, including:

- Product title  
- Brand name  
- Price (current & original, if available)  
- Discount percentage  
- Product rating  
- Number of reviews  
- Availability / stock status  
- Product description  
- Product images (URLs)  
- Category  
- Product URL  

Designed to handle **dynamic content** and real Amazon product pages.

---

## 🧰 Tech Stack

- **Language**: Python  
- **Scraping Tool**: Playwright (used to handle dynamic, JavaScript-rendered pages)  
- **Data Handling**: JSON  
- **Automation Ready**: Can be integrated with n8n or AI pipelines  

---

## 📂 Project Structure

```bash
amazon-product-scraper/
│
├── scraper_amazon.py        # Main scraper script
├── data/
│   └── amazon_products.json # Scraped output
├── requirements.txt
├── README.md
└── .gitignore

⚙️ Installation

1:Clone the repository:

git clone https://github.com/zainabmehnaz/amazon-product-scraper.git
cd amazon-product-scraper



2:Create and activate a virtual environment:

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate


3:Install dependencies:

pip install -r requirements.txt
playwright install

▶️ Usage

Run the scraper:

python scraper_amazon.py


The scraped product data will be saved in the data/ folder.

📊 Sample Output
{
  "title": "Smartwatch XYZ",
  "price": "$129.99",
  "rating": "4.4",
  "reviews": "2345",
  "availability": "In Stock",
  "product_url": "https://www.amazon.com/..."
}

🔮 Future Improvements

Add proxy & user-agent rotation

Export data to database

Schedule scraping with n8n

Add multi-category & pagination support

Integrate AI-based product analysis

👩‍💻 Author

Zainab Mehnaz
Computer Science Student | AI Automation & Web Scraping Enthusiast

⭐ Contributing

Contributions, issues, and feature requests are welcome.

If you find this project useful, don’t forget to ⭐ the repository.


---

### ✅ After pasting this
Run:
```bash
git add README.md
git commit -m "Add clean README for Amazon product scraper"
git push
