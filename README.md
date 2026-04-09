# PDF & XML Generator

Application full-stack de génération de fichiers PDF et XML, composée d'un backend Django, d'un frontend web Angular et d'une application mobile Flutter.

---

## Structure du projet

```
.
├── BACKEND/                    # API Django (Python)
│   ├── pdfandxmlgeneratorfile/ # Configuration Django
│   ├── manage.py
│   └── venv/                   # Environnement virtuel (non versionné)
│
├── FRONTEND WEB/               # Application Angular
│   └── pdfandxmlgeneratorfile/
│       ├── src/
│       ├── angular.json
│       └── package.json
│
└── FRONTEND MOBILE/            # Application Flutter
    └── pdfandxmlgeneratorfile/
        ├── lib/
        └── pubspec.yaml
```

---

## Prérequis

| Outil       | Version recommandée |
|-------------|---------------------|
| Python      | 3.10+               |
| Node.js     | 18+                 |
| Flutter     | 3.x                 |
| Angular CLI | 17+                 |

---

## Installation & lancement

### Backend (Django)

```bash
cd BACKEND

# Créer et activer l'environnement virtuel
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

# Installer les dépendances
pip install -r requirements.txt

# Appliquer les migrations
python manage.py migrate

# Lancer le serveur
python manage.py runserver
```

L'API sera disponible sur `http://localhost:8000`.

### Frontend Web (Angular)

```bash
cd "FRONTEND WEB/pdfandxmlgeneratorfile"

# Installer les dépendances
npm install

# Lancer en développement
ng serve
```

L'application sera disponible sur `http://localhost:4200`.

### Frontend Mobile (Flutter)

```bash
cd "FRONTEND MOBILE/pdfandxmlgeneratorfile"

# Récupérer les dépendances
flutter pub get

# Lancer sur un émulateur ou appareil connecté
flutter run
```

---

## Variables d'environnement

Créer un fichier `.env` à la racine du dossier `BACKEND/` (ne jamais le committer) :

```env
SECRET_KEY=votre_cle_secrete_django
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
```

---

## Technologies utilisées

- **Backend** : Django 6, Python, SQLite
- **Frontend Web** : Angular 17, TypeScript, SCSS
- **Frontend Mobile** : Flutter, Dart
