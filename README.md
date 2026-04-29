# ☀️ Solar Power Production Modeling Project

## 📌 Overview  
This project focuses on modeling and analyzing solar photovoltaic (PV) power production and comparing it with measured data.

The analysis is performed for two different periods:
- **Winter (February 1st – 7th)**
- **Summer (June 1st – 7th)**

The goal is to understand how well a **model-based power generation approach** can represent real solar energy production under different seasonal conditions.

---

## 🎯 Objectives  

- Model PV power production using generated/simulated data  
- Compare model results with real measured data  
- Analyze seasonal differences (winter vs summer)  
- Evaluate accuracy and limitations of the model  

---

## 👩‍💻 My Role  

In this project, I was responsible for:

- Developing the **solar power production model**
- Generating power output data based on solar behavior assumptions
- Processing and analyzing **measured PV data**
- Creating visual comparisons between:
  - Modelled power
  - Real measured power
- Interpreting deviations between simulation and reality  

---

## 🔄 Project Approach  

### 1. Modelled Data (Generated)
- Power production is simulated based on:
  - Daily solar cycle (sunrise to sunset)
  - Expected irradiance trends
- Produces smooth, idealized curves

### 2. Measured Data
- Real PV system data
- Includes:
  - Weather effects (clouds, variability)
  - Noise and irregularities

### Key Difference  
👉 Model = ideal conditions  
👉 Measured = real-world behavior  

---

## 📊 Results & Visualizations  

### 🔹 Modelled Power Production (Winter vs Summer)


::contentReference[oaicite:0]{index=0}


- February shows **lower peaks and shorter days**
- June shows **higher peaks and longer production periods**

---

### 🔹 June: Model vs Measured Power


::contentReference[oaicite:1]{index=1}


Insights:
- Measured data fluctuates due to weather
- Model remains smooth and ideal
- Peak values are similar but not identical  

---

### 🔹 February: Model vs Measured Power


::contentReference[oaicite:2]{index=2}


Insights:
- Much lower production overall  
- Larger deviation between model and real data  
- Weather impact is more significant  

---

## 📈 Key Findings  

- Solar production is **highly seasonal**
- The model captures:
  - Daily production shape  
  - Peak timing  
- The model does NOT capture:
  - Cloud effects  
  - Sudden drops in production  
- Deviations are larger in winter due to:
  - Low الشمس angle  
  - More unstable weather  

---

## ⚙️ Technologies Used  

- Python  
- Pandas  
- NumPy  
- Matplotlib  

---

## 🚀 How to Run  

1. Open the Python scripts or notebook  
2. Run the code to:
   - Generate modelled PV data  
   - Load measured data  
   - Plot comparisons  

---

## 📁 Project Structure  

---

## 🧩 Limitations  

- Model assumes ideal solar conditions  
- No detailed weather modeling  
- Does not include:
  - Temperature effects  
  - Panel efficiency losses  

---

## 🔮 Future Improvements  

- Integrate real weather data (irradiance, clouds)  
- Improve model accuracy  
- Add efficiency and system losses  
- Perform error analysis (RMSE, MAE)  

---

## ✨ Conclusion  

This project shows that:

> A simple solar model can capture general trends, but real-world PV performance is strongly affected by environmental conditions.

The comparison highlights the importance of combining:
- **Physical modeling**
- **Real measured data**

to achieve accurate energy predictions.

---
