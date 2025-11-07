#Text Analytics using NLTK & LDA

This project demonstrates how to perform basic **Natural Language Processing (NLP)** and **Text Analytics** using Python.  
It covers preprocessing, sentiment analysis, topic modeling, and visualization to extract insights from textual data.

---

##Overview

The notebook performs the following steps:

1. **Text Preprocessing:**  
   Tokenization, lowercasing, and stopword removal using NLTK.

2. **Sentiment Analysis:**  
   Uses **VADER (Valence Aware Dictionary and sEntiment Reasoner)** to compute sentiment polarity scores for each sentence.

3. **Topic Modeling:**  
   Applies **Latent Dirichlet Allocation (LDA)** from Scikit-learn to identify hidden topics within the text.

4. **Visualization:**  
   - Sentiment score distribution (using Seaborn)  
   - Top topic words bar charts (using Matplotlib)

---

##Technologies Used

- Python 3.x  
- NLTK  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

##Installation & Setup

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/Text_Analytics_Project.git
   
**Navigate to the project directory
cd Text_Analytics_Project

**Install dependencies
pip install -r requirements.txt

**Run the Jupyter Notebook
jupyter notebook text_analysis.ipynb

**Output:
Sentiment Score Distribution:
Displays the overall polarity of text data.

**Top Words per Topic:
Shows the most relevant terms for each discovered topic.

🧠 Use Cases
Analyzing social media posts
Understanding customer feedback
Exploring hidden themes in articles or reviews

🚀 Future Enhancements
Use a larger text dataset
Integrate SpaCy for advanced NLP
Create a Streamlit dashboard for interactive visualization
