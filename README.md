# 🌿 Koleroga Disease Decision Support System (DSS)

## 📌 Project Overview

Koleroga (fruit rot) is a major disease affecting **arecanut plantations**, especially in coastal regions like Dakshina Kannada. Farmers often rely on preventive spraying without precise risk assessment.

This project develops a **Decision Support System (DSS)** that helps farmers:

* Predict disease risk using weather data
* Detect disease visually using images
* Suggest timely interventions


## 🎯 Objectives

* To predict Koleroga risk based on **weather parameters**
* To detect disease using **image-based analysis**
* To provide a **data-driven advisory system** for farmers

## 🧠 Technologies & Algorithms Used

### 1. Weather-Based Prediction

* Algorithm: **Random Forest Classifier**
* Inputs:

  * Temperature
  * Humidity
  * Rainfall
* Output:

  * Disease Risk Level (Low / Moderate / High)

### 2. Image-Based Detection

* Model: **CNN (MobileNetV2)**
* Purpose:

  * Classify infected vs healthy arecanut samples

### 3. Hybrid Approach

* Combines:

  * Weather prediction (risk level)
  * Image detection (confirmation)
* Provides **better accuracy and decision support**

## 📊 Dataset Description

* Weather data:

  * Temperature (°C)
  * Humidity (%)
  * Rainfall (mm/day)
* Historical data used for training (simulated + real references)

* Image dataset:

  * Diseased arecanut images
  * Healthy samples

## ⚙️ Project Structure

```
koleroga-dss/
│── dataset/
│   └── koleroga_data.csv
│
│── images/
│   ├── train/
│   └── val/
│
│── model/
│   ├── weather_model.py
│   └── cnn_model.py
│
│── main.py
│── README.md
```

## 🚀 How to Run the Project

### 1. Install Dependencies

```bash
pip install pandas numpy scikit-learn tensorflow pillow
```

### 2. Run Weather Model

```bash
python weather_model.py
```

### 3. Run CNN Model

```bash
python cnn_model.py
```

### 4. Run Combined DSS

```bash
python main.py
```


## 📈 Output

* Risk Prediction:

  * Low / Moderate / High
* Image Result:

  * Healthy / Diseased
* Advisory:

  * Suggested action timing for farmers

## 🌱 Practical Significance

* Helps farmers **avoid unnecessary spraying**
* Supports **precision agriculture**
* Improves **yield and disease management**
* Reduces **economic loss**


## ⚠️ Limitations

* Requires quality historical data
* Model accuracy depends on dataset size
* Field validation required for large-scale use


## 🔮 Future Scope

* Mobile application integration
* Real-time weather API integration
* Expansion to other crop diseases
* Integration with FPO platforms


## 👨‍🌾 Author

  Sushanth M S
  AMB2274
  BSc Agriculture (Final Year)
Interested in Agribusiness, AI in Agriculture, and Rural Development

## 📌 Note

This project is developed for academic and research purposes to support farmers using technology-driven solutions.

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share it with others!

