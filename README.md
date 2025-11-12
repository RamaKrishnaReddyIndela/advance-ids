# AI-Based Intrusion Detection System (IDS)

An AI-driven intrusion detection system that uses machine learning to detect malicious network traffic with high accuracy.

## Features

- Network traffic analysis and feature extraction
- Machine learning models for intrusion detection
- Real-time traffic monitoring
- Interactive visualization dashboard
- Model training and evaluation

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ai-ids.git
   cd ai-ids
   ```

2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate  # On Windows
   source venv/bin/activate  # On Linux/Mac
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Download the dataset (e.g., CICIDS2017 or NSL-KDD) and place it in the `data/` directory.
2. Preprocess the data:
   ```bash
   python src/preprocess.py
   ```
3. Train the model:
   ```bash
   python src/train.py
   ```
4. Run the Streamlit dashboard:
   ```bash
   streamlit run app.py
   ```

## Project Structure

```
ai-ids/
├── data/                   # Dataset storage
├── models/                 # Saved models
├── notebooks/              # Jupyter notebooks for exploration
├── src/
│   ├── __init__.py
│   ├── preprocess.py      # Data preprocessing
│   ├── train.py           # Model training
│   ├── predict.py         # Prediction functions
│   └── utils.py           # Utility functions
├── app.py                 # Streamlit dashboard
├── requirements.txt       # Python dependencies
└── README.md
```

## License

MIT License
