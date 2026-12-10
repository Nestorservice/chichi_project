# Mboa Resto

Prototype de marketplace de restauration camerounaise. Le dépôt réunit le catalogue, le panier et les écrans de commande, ainsi qu’une API qui calcule des tags à partir des données déclarées pour les plats. Ces informations sont indicatives et ne constituent pas un avis médical. Utiliser uniquement des données fictives pour les essais.

## Où commencer

- [`frontend/`](frontend/) : interface React + Vite. Scripts déclarés : `npm run dev`, `npm run build`.
- [`backend/`](backend/) : API Node.js + Express. Le code actuel utilise MySQL via `mysql2`. Scripts déclarés : `npm start`, `npm test`.
- [Schéma SQL](backend/schema.sql) et [diagrammes](diagrammes_complets.md) : modèle de données et parcours.

## Configuration et limites

Les README des sous-dossiers contiennent des instructions historiques. Pour la base, les dépendances et les variables à définir, suivre les manifestes et [l’adaptateur actuel](backend/src/db.js), pas les références à PostgreSQL de l’ancienne documentation. Le backend configure déjà CORS dans son point d’entrée. Le [guide de déploiement](DEPLOY.md) décrit une configuration envisagée avec Railway et Vercel; il ne prouve pas qu’elle est en service.
