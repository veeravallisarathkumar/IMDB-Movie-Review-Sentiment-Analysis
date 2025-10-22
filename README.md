🎬 IMDB Movie Review Sentiment Analysis using Simple RNN
📄 Project Overview

This project focuses on building a Deep Learning model that classifies IMDB movie reviews as either Positive or Negative.
Using a Simple Recurrent Neural Network (RNN), the model captures sequential dependencies between words — allowing it to understand context and sentiment in text data.

The model is deployed using Streamlit, enabling real-time user interaction for sentiment prediction.

🧠 Skills & Technologies Used
Category	Skills / Tools
Programming Language	Python
Libraries & Frameworks	TensorFlow, Keras, NumPy, Pandas
NLP Techniques	Tokenization, Padding, Embedding
Deep Learning	Simple RNN (Recurrent Neural Network)
Deployment	Streamlit
Version Control	Git, GitHub
Other Skills	Data Preprocessing, Model Evaluation, Binary Classification
⚙️ Project Workflow
1️⃣ Data Preprocessing

Used IMDB dataset (pre-tokenized into word indices).

Applied padding and truncation to ensure uniform sequence length.

Prepared train/test splits for model training and evaluation.

2️⃣ Model Building
model = Sequential([
    Embedding(input_dim=10000, output_dim=32, input_length=200),
    SimpleRNN(64, activation='tanh'),
    Dense(1, activation='sigmoid')
])


Optimizer: Adam

Loss Function: Binary Crossentropy

Metrics: Accuracy

3️⃣ Model Evaluation

Achieved ~89% accuracy on test data.

Visualized training/validation loss and accuracy.

4️⃣ Deployment

Built an interactive Streamlit web app where users can input a movie review and get real-time sentiment predictions.

Example:

“The movie was absolutely fantastic!” → Positive
“Not worth watching at all.” → Negative

🚀 How to Run the Project
🧩 1. Clone the Repository
git clone https://github.com/veeravallisarathkumar/IMDB-Movie-Review-Sentiment-Analysis.git
cd IMDB-Movie-Review-Sentiment-Analysis

🧩 2. Install Dependencies
pip install -r requirements.txt

🧩 3. Run the Streamlit App
streamlit run SimpleRNN/main.py

📊 Results

Test Accuracy: ≈ 94%


Model successfully predicts sentiment from user input in real time.

Demonstrates understanding of Deep Learning, NLP, and Deployment concepts end-to-end

🎯 Key Learnings

Handling text data using tokenization, padding, and embeddings.

Understanding how RNNs retain sequential memory compared to ANNs.

Building and deploying a deep learning model with Streamlit.

Applying real-world MLOps concepts like reproducibility and modular coding.

👨‍💻 Author

Sarath Kumar Veeravalli
📍 Hyderabad, Telangana
📧 veeravallisarath024@gmail.com

🔗 LinkedIn
 | GitHub
