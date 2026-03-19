# TripAdvisor Hotel Review – Sentiment Analysis  
(Google Colab - Step-by-Step Guide)

This project analyzes hotel reviews and classifies them as Positive, Neutral, or Negative using a pre-trained Transformer model (like DistilBERT). You'll upload the dataset, preprocess the data, train the model, and visualize the results — all inside Google Colab.

---

## What You'll Learn

- How to clean and label real-world hotel reviews  
- How to use a BERT-based model for text classification  
- How to train and evaluate the model on your dataset  
- How to visualize training results and sentiment predictions  

---

## What You Need

- A Google Account  
- Your dataset file (example: tripadv_hotel_reviews.csv)  
- The notebook file: tripadv_hotel_reviewfin.ipynb  
- Internet connection (Google Colab runs in the browser)

---

## Step-by-Step Instructions to Run on Google Colab

---

### Step 1: Open the Notebook in Google Colab

You will run the entire project in Google Colab, which is an online Jupyter Notebook environment.

1. Go to https://colab.research.google.com  
2. Click on "File" → "Upload notebook"  
3. Upload the file named:  
   tripadv_hotel_reviewfin.ipynb

Once uploaded, it will open in a new tab and you're ready to start.

---

### Step 2: Upload the Dataset File

The notebook needs the dataset file to train the model. You will upload it manually.

1. Scroll to the cell that has the following code:

```python
from google.colab import files
uploaded = files.upload()
```

2. Run this cell by clicking the play button or pressing Shift + Enter

3. A file browser will appear.  
   Choose your dataset file (example: tripadv_hotel_reviews.csv)

Once uploaded, the file will be stored temporarily in Colab's memory and can be used in the notebook.

---

### Step 3: Install Required Python Libraries

Some libraries are required for this project. If they are not already installed, run this line:

```python
!pip install transformers datasets
```

This installs:
- transformers: for using BERT models  
- datasets: for handling and batching data easily  

This may take a minute to finish.

---

### Step 4: Data Preprocessing

This step is already written in your notebook. Just run the cells one by one.

What happens here:
- The dataset is loaded using pandas  
- Text is cleaned (removing punctuation, converting to lowercase, etc.)  
- Reviews are labeled as:
  - Rating 4 or 5 = Positive  
  - Rating 3 = Neutral  
  - Rating 1 or 2 = Negative

You don’t need to change anything unless your column names are different.

---

### Step 5: Tokenize and Prepare the Data

BERT models cannot read plain text, so we convert the text into tokens.

The notebook uses a DistilBERT tokenizer for this. Running these cells will:
- Convert each review into a sequence of numbers  
- Prepare the format required by the model

---

### Step 6: Model Training

The model is now trained on the processed data.

Using Hugging Face's Trainer class, the notebook will:
- Train the model  
- Show training and validation loss  
- Optionally save the best model

Training may take several minutes depending on the size of the dataset.

---

### Step 7: Evaluate and Visualize Results

After training, the model is evaluated.

The notebook will:
- Print Accuracy, Precision, Recall, and F1-score  
- Show visualizations like:
  - Bar chart of sentiment distribution  
  - Pie chart of predictions  
  - Training loss vs. epochs

---

### Optional: Save the Model

If the notebook has code to save the model, you can download it for future use.

---

## Common Issues and Fixes

| Issue | Solution |
|-------|----------|
| File not found | Make sure you upload the dataset in Step 2 |
| CUDA out of memory | Use a smaller dataset or lower the batch size |
| Colab crashes or freezes | Restart runtime from the Runtime menu and run again from the top |

---

## Need Help?

If you run into errors:
- Make sure the dataset is uploaded correctly  
- Check if the column names match the ones in the code  
- Restart the notebook and run all cells again  
- Ask for help if you're stuck
