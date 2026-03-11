# 🧠 Flashy – French to English Flashcard App

A simple and interactive **language learning flashcard application** built using **Python and Tkinter**.
The app helps users memorize **French vocabulary** by displaying flashcards that automatically flip after a few seconds to reveal the English translation.

---

## ✨ Features

* 📚 Random French vocabulary flashcards
* ⏱ Automatic card flip after **3 seconds**
* 🎯 Mark words as **Known** or **Unknown**
* 💾 Tracks progress by saving remaining words to learn
* 🖥 Clean and minimal **Tkinter GUI interface**
* 🔄 Automatically loads saved progress when restarted

---

## 🖼 How It Works

1. The program loads French words from a dataset.
2. A **French word** appears on the flashcard.
3. After **3 seconds**, the card flips to reveal the **English translation**.
4. The user can choose:

   * ❌ **Unknown** → Word will appear again later
   * ✅ **Known** → Word is removed from the learning list
5. The updated list is saved for future sessions.

---

## 🛠 Technologies Used

* **Python**
* **Tkinter** – GUI development
* **Pandas** – Data handling
* **Random module** – Random word selection
* **CSV files** – Persistent storage

---

## 📂 Project Structure

```
Flashy/
│
├── main.py
├── data/
│   ├── french_words.csv
│   └── words_to_learn.csv
│
├── images/
│   ├── card_front.png
│   ├── card_back.png
│   ├── right.png
│   └── wrong.png
│
└── README.md
```

---

## 📊 Data Handling Logic

* The app first tries to load:

```
data/words_to_learn.csv
```

* If the file **does not exist**, it loads the original dataset:

```
data/french_words.csv
```

* When a user marks a word as **known**, it is removed and the updated list is saved.

This ensures **personalized progress tracking**.

---

## ▶️ How to Run the Project

### 1️⃣ Clone the repository

```
git clone https://github.com/yourusername/flashy-app.git
```

### 2️⃣ Navigate to the project directory

```
cd flashy-app
```

### 3️⃣ Install dependencies

```
pip install pandas
```

### 4️⃣ Run the application

```
python main.py
```

---

## 🧩 Core Functional Components

### `next_card()`

* Selects a random French word.
* Displays the front card.
* Starts a timer to flip the card.

### `flip_card()`

* Flips the flashcard.
* Reveals the English translation.

### `is_known()`

* Removes known words.
* Saves updated progress to CSV.

---

## 🎯 Learning Logic

The app implements **spaced exposure learning**:

* Words marked **Unknown** are repeated.
* Words marked **Known** are removed from the pool.

This helps reinforce vocabulary through repetition.

---


## 📸 Application Preview

![project.gif](project.gif)

```
Flashcard Front → French Word
Flashcard Back → English Translation
```

---

## 📌 Author

**Manglam**

Python Enthusiast

---

