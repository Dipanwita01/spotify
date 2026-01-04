## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Sentence-Transformers
- PyTorch

---

## 🔑 Key Optimization

Embedding full lyrics caused **semantic dilution** due to model token limits.  
To solve this, only the **first 50–60 words of each song** were embedded, preserving song identity and improving accuracy.

This technique significantly boosts real-world performance.

---

## 📁 Project Structure

spotify-lyric-search/
│
├── data/
│ └── spotify_lyrics.csv
│
├── src/
│ ├── init.py
│ ├── bert_model.py
│ └── bert_predict.py
│
├── bert_main.py
├── requirements.txt

✅ Submission Checklist

✔ GitHub repository
✔ Clean project structure
✔ README with installation & executiondru
✔ Python script demonstrating prediction accuracy
✔ Reproducible results