# Iris Dataset - Linear Discriminant Analysis (LDA) Project  

This project demonstrates Linear Discriminant Analysis (LDA) applied on the classic Iris dataset for dimensionality reduction and classification.  

---

Project Overview  
- The Iris dataset is one of the most famous datasets in machine learning.  
- Goal: Use LDA to reduce dimensions to 2 components, visualize the data, and check classification accuracy.  
- Achieved 100% accuracy using scikit-learn’s LDA.  

---

 Steps Implemented
1. Load the Iris dataset (`sklearn.datasets.load_iris`)  
2. Split data into train(80%) and test(20%) sets  
3. Apply Linear Discriminant Analysis with 2 components  
4. Visualize transformed data in 2D  
5. Train classifier and evaluate performance  

---

 Visualization  

Scatter plot of the LDA projection:  

- Circles (o) → Training data  
- Crosses (x) → Test data  
- Colors represent different iris species   

---
 Results  
- Accuracy: 100%  
- Perfect separation of the 3 Iris classes after LDA transformation  

---
Tools & Libraries Used  
- Python  
- Google Colab  
- scikit-learn (`LinearDiscriminantAnalysis`, `train_test_split`, `accuracy_score`)  
- matplotlib (for visualization)  

---
 File Structure  
- `iris_lda.ipynb` → Google Colab notebook with full implementation  
- `README.md` → Project documentation  

---
 How to Run  
1. Clone the repository:  
   ```bash
   git clone https://github.com/yourusername/iris-lda-project.git
