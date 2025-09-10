
# ✈️ Airline Passenger Satisfaction Classification  

##  Project Overview  
Airlines receive feedback from thousands of passengers every day. Understanding satisfaction levels helps airlines:  
- Improve customer experience  
- Retain loyal passengers  
- Identify weak service areas  

This project applies machine learning to predict whether a passenger is **satisfied** or **neutral/dissatisfied**, based on demographic details, service ratings, and flight information.  


## Objectives  
- Predict passenger satisfaction (Satisfied / Neutral or Dissatisfied).  
- Explore data insights with **EDA**.  
- Build and evaluate ML models to identify the most accurate one.  

---

##  Dataset  
- **Source**: [Airline Passenger Satisfaction Dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)  
- **Size**: ~129,000 records  
- **Features**:  
  - Demographics: Age, Gender, Customer Type, Travel Type, Class  
  - Service Ratings: Seat comfort, Inflight wifi, Boarding, Cleanliness, etc.  
  - Flight Info: Departure & Arrival Delays  
- **Target**: Passenger Satisfaction (Satisfied / Neutral or Dissatisfied)  

---

## ⚙️ Data Preprocessing  
- Removed duplicates & unnecessary columns  
- Filled missing values (arrival delay with mean)  
- Treated outliers using IQR  
- Encoded categorical variables (Gender, Customer Type, Travel Type, Class)  
- Created dummy variables for Class  

---

## 🔍 Exploratory Data Analysis (EDA)  
- **Boxplots** → Outliers in delays & distances  
- **Histograms** → Most passengers are aged 20–50  
- **Count Plots** → More loyal & business travelers  
- **Correlation Heatmap** → Service quality strongly linked to satisfaction  

**Key Insights:**  
- Satisfaction is highly influenced by seat comfort, entertainment, online boarding, and cleanliness.  
- Flight delays significantly reduce satisfaction.  
- Business travelers tend to be more satisfied than personal travelers.  

---

## 🏆 Best Model  
### **XGBoost Classifier**  
- **Train-Test Split**: 80-20  
- **Accuracy**: **96–97%**  
- **Why XGBoost?**  
  - Handles large datasets efficiently  
  - Reduces overfitting through regularization  
  - Ensemble boosting provides high accuracy and reliability  

---

## 📈 Results & Conclusion  
- **XGBoost outperformed all other models** with ~97% accuracy.  
- It is the most effective model for predicting airline passenger satisfaction.  

---

## 📂 Repository Structure  
