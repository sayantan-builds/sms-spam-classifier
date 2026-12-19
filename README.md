cat << 'EOF' > README.md
# SMS Spam Classifier (NLP)

A Machine Learning Natural Language Processing (NLP) project that classifies SMS messages as **Spam** or **Normal** using **TF-IDF Vectorization** and **Multinomial Naive Bayes** (`scikit-learn`).

## Features
- Preprocesses text messages using TF-IDF with English stop-word removal.
- Trains a Multinomial Naive Bayes classifier and evaluates accuracy.
- Predicts whether unseen SMS messages are Spam or Normal with confidence percentages.

## Tech Stack
- **Language:** Python
- **Libraries:** Scikit-Learn, Pandas, JupyterLab
EOF
git add README.md
git commit -m "Add project README"
git push
