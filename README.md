# Skin Safe - Skin Cancer Detection Web App

## Description

Cette application web clinique permet de détecter automatiquement si une image de peau est bénigne ou maligne à l’aide d’un modèle d’intelligence artificielle basé sur le deep learning.

L'application permet de :

- S’authentifier
- Téléverser une image
- Obtenir une prédiction (Bénin / Malin)
- Enregistrer les résultats dans une base de données MySQL
- Consulter l’historique des patients
---
## Technologies utilisées
- Python
- Flask 
- TensorFlow / Keras 
- NumPy
- HTML/CSS
- MySQL
- XAMPP
---
## Prérequis
- Python 3.8+
- XAMPP (MySQL activé)
---
## Structure du projet
```
SKIN\_CANCER\_APP/
│
├── app.py
├── database.sql
├── README.md
├── .gitignore
│
├── static/
│   ├── style.css
│   └── uploads/
│
├── templates/
│   ├── login.html
│   ├── dashboard.html
│   ├── predict.html
│   ├── result.html
│   └── patients.html
│
├── screenshots/
│
└── model/
    └── vgg16_malignant_benign.h5
```
---
## Lancer l'application
1\. Installer les dépendances :
```bash
pip install flask tensorflow mysql-connector-python numpy
```
2\. Lancer XAMPP et démarrer MySQL  
3\. Créer la base de données skin_cancer_db
4\. Lancer l'application :
```bash
python app.py
```
5\. Ouvrir dans le navigateur :
```
http://127.0.0.1:5000
```
---
## Accès
- Username: admin  
- Password: 1234  
---
## Démonstration
### Connexion
![Login](screenshots/login.png)
### Tableau de bord
![Dashboard](screenshots/dashboard.png)
### Prédiction
![Prediction](screenshots/predict.png)
### Résultat
![Result](screenshots/result.png)
### Historique
![Patients](screenshots/patients.png)


"# Skin-Safe" 
