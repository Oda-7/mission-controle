# Mission Contrôle

<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

Application de gestion de missions photographiques — suivi production, inventaire, journal de performance.

## Lancer le projet

**Prérequis :** Node.js

```bash
npm install
```

Créer un fichier `.env` à la racine avec les clés nécessaires (voir `.env.example`), puis :

```bash
npm run dev
```

L'app est accessible sur `http://localhost:3000`.

---

## Documentation

| Document | Description |
| --- | --- |
| [Audit sécurité](docs/audit-securite.md) | Ce qui a été sécurisé et ce qui est à surveiller si l'app évolue |
| [Migration Excel](docs/migration-xlsx-vers-exceljs.md) | Pourquoi la librairie Excel a été remplacée et ce que ça change |
