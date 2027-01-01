# Algerian Prayer Times API

**[Accéder à la version en ligne](https://algerian-prayer-times-api-lina-a760.vercel.app)** · [Portfolio](https://lina-tireche.tech) · [Dépôt GitHub](https://github.com/lina-techno/algerian-prayer-times-api)

![Vercel](https://img.shields.io/badge/VERCEL-PRODUCTION-111111?style=for-the-badge&labelColor=D4FF3F)

API REST d’horaires de prière indicatifs et interface de consultation en Algérie.

## Fonctionnalités

- Recherche des wilayas par nom français, arabe et code.
- Horaires du jour et dates personnalisées.
- Calendrier mensuel navigable.
- Export CSV et impression.
- Fuseau Africa/Algiers indépendant du serveur.
- Prochaine prière avec horaire du lendemain.
- Validation stricte des paramètres.
- OpenAPI JSON et tests automatisés.

## Stack technique

Node.js · Express · JavaScript ES modules · Vercel Functions · HTML/CSS

## Démarrage local

```bash
npm ci
npm test
npm start
```

## Organisation

`server.js` : routes, `utils/` : calculs, `public/` : interface, `data/` : wilayas, `test.js` : tests. Routes : `/api/health`, `/api/wilayas`, `/api/today/:code`, `/api/next/:code`, `/api/prayer-times/:code?month=1&year=2027&format=csv`, `/api/openapi.json`.

## Déploiement

Production Vercel dans l’équipe lina. Aucun secret nécessaire. Les fichiers générés et les secrets locaux sont exclus du dépôt.

## Limites et confidentialité

Les horaires sont des calculs indicatifs à partir des paramètres fournis (18°/17°), non un calendrier officiel certifié. Vérifier auprès des autorités ou de la mosquée locale.

---
[Lina Tireche](https://lina-tireche.tech) · [GitHub](https://github.com/lina-techno)
