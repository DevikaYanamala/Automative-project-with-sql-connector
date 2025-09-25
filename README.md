# 🚗 Automobile Data Analysis Project  

## 📌 Overview  
This project demonstrates how to connect **SQL databases** with **Jupyter Notebook** to analyze the **Automobile dataset**.  
The workflow includes importing data from SQL, performing data cleaning, statistical analysis (skewness and kurtosis), and creating visualizations to understand the dataset better.  

---

## 🗂️ Project Workflow  
1. **Database Connection**  
   - Connected Jupyter Notebook to SQL using a connector.  
   - Imported the Automobile dataset.  

2. **Data Engineering**  
   - Handled missing values  
   - Encoded categorical variables    

3. **Statistical Analysis**  
   - **Skewness** → measured asymmetry of data distribution  
   - **Kurtosis** → measured peakedness/tailedness of data distribution  

4. **Data Visualization**  
   - Distplot
   
---

## ⚙️ Tech Stack  
- **Python**  
- **Jupyter Notebook**  
- **SQL Connector (MySQL / SQLite / PostgreSQL)**  
- **Libraries**: Pandas, NumPy, Seaborn  

---

## 📊 Key Insights  
- Identified skewed and normally distributed features using skewness values  
- Used kurtosis to understand whether data distributions were flat or peaked  
- Visualized relationships between automobile attributes  

---

## 🚀 How to Run  

```bash
# Clone the repository
git clone https://github.com/DevikaYanamala/your-repo-name.git

# Go inside the project folder
cd Automotive-project-with-sql-connector

# Install required libraries
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
