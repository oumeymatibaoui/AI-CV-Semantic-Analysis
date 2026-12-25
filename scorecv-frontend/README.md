# ScoreCV | Frontend recrutement

Frontend React + Vite pour le backend FastAPI `Score_Cv_Api`.

## Pages

- Tableau de bord : statistiques en direct, tendances mensuelles, distribution des scores, offres populaires et candidats les mieux classés.
- Offres : recherche, filtre, candidats associés, score CV par offre.
- Candidats : recherche, filtre par score, liste et contact email.
- Analyse des scores : meilleurs scores par offre, répartition, classement.

## Installation (Windows, PowerShell / CMD)

1. Installer Node.js LTS (https://nodejs.org/).
2. Ouvrir le dossier `scorecv-frontend` dans VS Code.
3. Dans le terminal :

```cmd
npm install
copy .env.example .env
npm run dev
```

4. Ouvrir http://localhost:4200

Démarrer FastAPI dans un autre terminal :

```cmd
cd C:\Users\OUMAIMA\Documents\GitHub\Score_Cv_Api
venv\Scripts\activate
python -m uvicorn app.main:app --reload --port 8001
```

## Configuration API

`.env` :

```env
VITE_API_BASE_URL=http://127.0.0.1:8001
```

Les données affichées proviennent de :

| Page | Route FastAPI |
|---|---|
| Offres et leurs candidatures | GET `/api/offres/avec-candidatures` |
| Candidats groupés par mois | GET `/api/candidats/all_candidats` |
| Nombre de candidats / mois | GET `/api/candidats/candidats-per-month` |
| Nombre d'offres / mois | GET `/api/offres/offers-per-month` |
| Meilleurs scores / offre | GET `/api/candidats/bonCandidat` |

Le frontend supporte le format `score` dans l'intervalle `[0,1]` ou `[0,100]` et l'affiche en pourcentage.

## CORS

Votre FastAPI autorise déjà `http://localhost:4200`. Si vous ouvrez le frontend sur `http://127.0.0.1:4200`, ajoutez cette origine dans `CORSMiddleware` aussi.

## Limites actuelles

- Le backend partagé expose principalement des routes GET ; par conséquent le frontend est consultatif : pas de bouton de création d'offre, de candidature, de téléversement CV ou d'actualisation des scores par POST.
- La route `GET /api/candidats/all_candidats` ne renvoie que les candidats de l'année courante, avec une offre liée. Le total peut donc différer des candidatures de toutes les années.
- Les scores proviennent de la base PostgreSQL et non de valeurs fictives. Si une route échoue, le frontend indique une erreur et continue d'afficher les autres données disponibles.
- `cv_path` est un chemin de fichier côté serveur. Le backend n'a pas de route de téléchargement des CV ; le frontend ne prétend donc pas fournir un lien vers les fichiers.
- Le frontend ne fournit pas d'authentification. Ajouter la sécurité backend avant la mise en production (les données personnelles ne devraient pas être accessibles publiquement).

## Production

```cmd
npm run build
```

Les fichiers statiques sont dans `dist/`.
