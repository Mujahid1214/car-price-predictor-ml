<div align="center">

# 🚗 Car Price Predictor ML

**Estimate the resale price of a used car in Pakistani Rupees (PKR)**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

</div>

## 📸 Screenshots

![Application demo](demo.png)

![Price prediction](predict.png)

## 👋 About this project

I built this web app to answer a simple question: **what is my used car worth?** Choose the company, model, year, fuel type and kilometres driven, and it returns an estimated price in PKR.

## ✨ Features

- Instant price estimate without reloading the page
- Model list filtered by company
- Clean dark design that works on desktop and mobile

## ⚙️ How it works

```mermaid
flowchart LR
    A[Quikr car listings] --> B[Cleaning with pandas]
    B --> C[Analysis]
    C --> D[One-hot encoding]
    D --> E[Linear regression]
    E --> F[Flask app]
    F --> G[Price in PKR]
```

## 📊 Data and model

| Item | Detail |
|---|---|
| Source | Used car listings from [Quikr](https://www.quikr.com) (India) |
| Raw data | 892 rows |
| Cleaned data | 816 rows, 25 companies |
| Model | Linear regression in a scikit-learn pipeline |
| R² score | 0.76 on the first 80/20 split; 0.92 on the best of 1,000 random 90/10 splits |

## 🚀 Run it locally

```bash
git clone https://github.com/Mujahid1214/car-price-predictor-ml.git
cd car-price-predictor-ml
pip install -r requirements.txt
python application.py
```

Then open http://127.0.0.1:5000

## 📚 What I learned

- Cleaning messy real-world data
- Building preprocessing and a model into one pipeline
- Judging a model honestly, not by its luckiest split
- Connecting a machine learning model to a web interface

## 🔭 Future improvements

The prices are based on older Indian listings converted at 1 INR = 3 PKR, so they are not Pakistani market prices. Next, I would train on Pakistani data and compare other models.

## 🙏 Credits

Based on [rajtilakls2510/car_price_predictor](https://github.com/rajtilakls2510/car_price_predictor), with PKR pricing and a redesigned interface. Background photo by Leiada Krözjhen on [Unsplash](https://unsplash.com/photos/a-sleek-black-sports-car-in-the-dark-CsIcSVQlQmA).

## 👤 Author

**Mujahid Hussain** · Full Stack AI Engineer
[GitHub](https://github.com/Mujahid1214) · [LinkedIn](https://www.linkedin.com/in/mujahid-hussain-b20518226)
