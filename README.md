# MLOps Recommender

Système de recommandation de films (MovieLens 1M) avec pipeline MLOps.

## Installation
git clone https://github.com/Votre_Username/mlops-recommender.git
cd mlops-recommender
python -m venv venv
.\venv\Scripts\Activate.ps1   # Windows PowerShell (Linux/Mac : source venv/bin/activate)
pip install -r requirements.txt

## Données
Télécharger ml-1m.zip depuis https://files.grouplens.org/datasets/movielens/ml-1m.zip
et l'extraire dans data/raw/

## Exécution
python src/data/load_data.py
python src/models/train.py

## Structure
src/ (code), data/ (raw, processed, features), models/, tests/, configs/, notebooks/, .github/workflows/