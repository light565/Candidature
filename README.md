# Candidature Universitaire — correction définitive du chargement des universités

## Pourquoi l'ancien système pouvait afficher « les 2 APIs sont indisponibles »

Le site était entièrement dépendant de deux requêtes externes exécutées directement dans le navigateur. Si une API était temporairement indisponible, si une requête était bloquée par le navigateur ou si la connexion était mauvaise, la liste des universités ne pouvait pas apparaître.

## Nouvelle solution

Le projet utilise maintenant :

1. API pays CountriesNow.
2. API universités Hipo en HTTPS.
3. Si Hipo échoue, un catalogue JSON du projet Hipo est téléchargé depuis GitHub en HTTPS et filtré localement par pays.
4. Si l'API des pays échoue, une petite liste de secours de pays reste disponible.

La source Hipo confirme que son dataset contient les noms, pays, domaines et pages web des universités et qu'il peut être utilisé directement comme fichier JSON. citeturn585440search2

## Important pour tester

Ouvre le projet avec un serveur local (VS Code + Live Server) plutôt que `file:///.../index.html`.

Ensuite :
- choisis un pays ;
- attends le chargement ;
- les universités doivent apparaître.

## Google Sheets

Dans `config.js` :

```js
const GOOGLE_SHEETS_WEB_APP_URL = "URL /exec";
```

Le script `google-apps-script/Code.gs` doit être déployé comme Application Web :
- exécuter en tant que : Moi ;
- accès : Tout le monde ;
- utiliser l'URL `/exec`.

## GitHub Pages

Envoie `index.html`, `config.js` et `assets/` dans le repository.
Puis Settings > Pages > Deploy from a branch > main > /(root).

## Conseil de test

Après avoir remplacé les fichiers sur GitHub Pages :
1. ouvre le site ;
2. fais `Ctrl + F5` ;
3. ouvre `F12 > Console` seulement si le problème persiste.

Hipo documente actuellement son endpoint public de recherche et indique aussi que son dépôt contient le fichier `world_universities_and_domains.json`. citeturn585440search0turn585440search2
