# Content-Based Movie Recommendation System with Text Embeddings

An end-to-end Machine Learning project that builds a content-based recommendation system using deep learning text embeddings (via `sentence-transformers` and `PyTorch`) evaluated on the MovieLens 1M dataset.

---

## 📁 Project Structure

```text
ML/
├── data/
│   ├── raw/                 # Unprocessed raw dataset (MovieLens 1M .dat files)
│   └── processed/           # Cleaned and feature-engineered datasets
├── notebooks/               # Jupyter notebooks for EDA and prototyping
├── report/                  # Documentation, analysis reports, and slides
├── results/
│   ├── figures/             # Visualizations, plots, and loss curves
│   └── metrics/             # Evaluation benchmark scores and metrics
├── src/                     # Modular source code
│   ├── data/                # Data loading and preprocessing scripts
│   ├── embeddings/          # Text embedding extraction pipelines
│   ├── models/              # Recommendation model architectures
│   └── evaluation/          # Evaluation metrics (Recall@K, NDCG, etc.)
├── .gitignore
├── requirements.txt         # Project dependencies
└── README.md                # Project documentation and setup guide
```

---

## 🛠️ Prerequisites

- **Python 3.8+** (recommended: Python 3.10 or 3.11)
- **Git**
- **cURL** or **Wget** (for downloading data via CLI)
- **unzip**

---

## 🚀 Installation & Setup

### 1. Clone the Repository

Clone this repository using Git and navigate to the project root directory:

```bash
git clone https://github.com/ryn-ktf/ML.git
cd ML
```

### 2. Create and Activate a Virtual Environment

It is recommended to use a virtual environment to manage dependencies:

- **macOS / Linux:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```

- **Windows (Command Prompt / PowerShell):**
  ```bash
  python -m venv venv
  # In Command Prompt:
  venv\Scripts\activate
  # In PowerShell:
  venv\Scripts\Activate.ps1
  ```

### 3. Install Dependencies

Upgrade `pip` and install all necessary dependencies:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 🔄 Collaboration & Pull Request (PR) Workflow

To keep the repository clean and ensure the `main` branch stays stable, all contributors should work on feature branches and create Pull Requests instead of pushing directly to `main`.

### Step-by-Step Guide to Making a Pull Request

#### 1. Sync with the Latest `main` Branch
Before starting any new feature or fix, make sure your local `main` is completely up to date:
```bash
git checkout main
git pull origin main
```

#### 2. Create and Switch to a New Branch
Pick a clear branch name describing what you are working on (e.g. `feature/preprocess-data`, `feature/text-embeddings`, `fix/eval-metrics`):
```bash
git checkout -b feature/your-feature-name
```

#### 3. Make Your Changes
Write your code, train models, or add notebooks.
> **Important:** Never commit raw dataset files (`.dat`, `.zip`). The project's `.gitignore` automatically prevents raw data from being committed so the repository stays lightweight!

#### 4. Stage and Commit Your Changes
```bash
git status
git add .
git commit -m "feat: brief description of your changes"
```

#### 5. Push Your Branch to GitHub
Push your local branch to the remote repository:
```bash
git push -u origin feature/your-feature-name
```

#### 6. Open a Pull Request on GitHub
1. Open the repository on GitHub: [https://github.com/ryn-ktf/ML](https://github.com/ryn-ktf/ML).
2. Click the green/yellow **"Compare & pull request"** button that appears.
3. Add a clear title and description explaining what you built or fixed.
4. (Optional) Assign reviewers from the team.
5. Click **"Create pull request"**.
6. Once the team reviews and approves your PR, click **"Merge pull request"**!

#### 7. Update Your Local Machine Afterwards
Once your PR has been merged into `main` on GitHub:
```bash
git checkout main
git pull origin main
git branch -d feature/your-feature-name
```

---

## 📊 Dataset Setup (MovieLens 1M)

This project uses the **MovieLens 1M Dataset** provided by GroupLens Research.
Dataset link: [https://files.grouplens.org/datasets/movielens/ml-1m.zip](https://files.grouplens.org/datasets/movielens/ml-1m.zip)

The dataset contains:
- `movies.dat`: Movie information (ID, Title, Genres)
- `ratings.dat`: 1,000,209 ratings from 6,040 users on 3,900 movies
- `users.dat`: User demographic information (ID, Gender, Age, Occupation, Zip-code)

### Option A: Command-Line Download (Recommended)

Run the following commands from the root of the project to download and unpack the files directly into `./data/raw`:

**macOS / Linux:**
```bash
# 1. Download zip file into data/raw
curl -o data/raw/ml-1m.zip https://files.grouplens.org/datasets/movielens/ml-1m.zip

# 2. Extract files directly into ./data/raw (flattening the folder structure)
unzip -j data/raw/ml-1m.zip -d data/raw/

# 3. Clean up the zip archive
rm data/raw/ml-1m.zip
```

**Alternative using `wget` and standard `unzip`:**
```bash
wget -P data/raw https://files.grouplens.org/datasets/movielens/ml-1m.zip
unzip data/raw/ml-1m.zip -d data/raw/
mv data/raw/ml-1m/* data/raw/
rm -rf data/raw/ml-1m data/raw/ml-1m.zip
```

**Windows (PowerShell):**
```powershell
# 1. Download zip file
Invoke-WebRequest -Uri "https://files.grouplens.org/datasets/movielens/ml-1m.zip" -OutFile "data\raw\ml-1m.zip"

# 2. Extract into data/raw
Expand-Archive -Path "data\raw\ml-1m.zip" -DestinationPath "data\raw\temp"
Move-Item -Path "data\raw\temp\ml-1m\*" -Destination "data\raw\"
Remove-Item -Recurse -Force "data\raw\temp", "data\raw\ml-1m.zip"
```

### Option B: Manual Download

1. Download the archive from [MovieLens 1M Zip](https://files.grouplens.org/datasets/movielens/ml-1m.zip).
2. Unzip the downloaded `ml-1m.zip` file.
3. Move the contents (`movies.dat`, `ratings.dat`, `users.dat`, and `README`) directly into the `./data/raw/` directory.

### Verify Data Files

Your `./data/raw/` folder should look like this:

```text
data/raw/
├── movies.dat
├── ratings.dat
├── users.dat
└── README
```

---

## 💻 Quick Start & Usage

Start the Jupyter environment to explore the notebooks:

```bash
jupyter notebook
```

Or open JupyterLab:

```bash
jupyter lab
```

---

## 📦 Tech Stack

- **Deep Learning / NLP:** `torch`, `sentence-transformers`
- **Data Manipulation:** `pandas`, `numpy`
- **Machine Learning & Evaluation:** `scikit-learn`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Utility & Progress:** `tqdm`
- **Interactive Prototyping:** `jupyter`
