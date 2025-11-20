
# Application d'extraction de données depuis factures PDF scannées

## Description
Cette application utilise Streamlit et Tesseract OCR pour extraire les informations clés des factures PDF scannées :
- Date
- Immatriculation
- Net à Payer
- Désignation et Prix Unitaire

## Déploiement sur Streamlit Cloud
1. Créez un dépôt GitHub et ajoutez ces fichiers :
   - app_streamlit.py
   - requirements.txt
   - README.md
2. Connectez votre dépôt à [Streamlit Cloud](https://streamlit.io/cloud).
3. Lancez le déploiement et obtenez votre lien public.

## Exécution locale (optionnel)
```bash
pip install -r requirements.txt
streamlit run app_streamlit.py
```
