# Audit sécurité — Mission Contrôle

## Dernière mise à jour : 2026-06-12

---

## Ce qui a été corrigé

### La connexion Google pouvait être interceptée

Après la connexion avec un compte Google, les clés d'accès aux services (Drive, Calendar, Tasks) étaient envoyées de façon trop large — n'importe quelle page ouverte dans le navigateur au même moment aurait pu les récupérer et agir à la place de l'utilisateur.

**Corrigé** : les clés ne sont désormais transmises qu'à la fenêtre de l'application, et uniquement elle.

---

### Le serveur acceptait des requêtes depuis n'importe quel site

Un site malveillant ouvert dans le navigateur en même temps que l'app pouvait appeler le backend en se faisant passer pour l'application — et déclencher des actions sur Drive, Calendar ou Sheets.

**Corrigé** : le serveur n'accepte plus que les requêtes provenant de l'application elle-même.

---

### Le serveur acceptait des fichiers très lourds sans limite

N'importe qui pouvait envoyer des données très volumineuses en boucle pour bloquer le serveur.

**Corrigé** : la taille des données acceptées est maintenant limitée à 5 Mo, ce qui est largement suffisant pour l'usage normal de l'app.

---

### Un fichier Excel piégé pouvait corrompre toute l'application

La librairie utilisée pour lire et générer les fichiers Excel contenait une faille connue : un fichier `.xlsx` malveillant importé par un utilisateur pouvait modifier le comportement interne de l'application de façon silencieuse et imprévisible.

**Corrigé** : la librairie a été remplacée par une alternative maintenue et sans cette faille. Voir [Migration Excel](./migration-xlsx-vers-exceljs.md) pour les détails.

---

## Points à surveiller si l'app évolue

Ces points ne posent pas de problème pour un usage interne entre collègues. Ils deviendraient à traiter si l'application était un jour ouverte au public ou utilisée par des personnes extérieures.

### Les clés Google transitent à chaque action

À chaque fois que l'app interagit avec Drive, Calendar ou Tasks, les clés de connexion Google sont renvoyées au serveur. Si quelqu'un parvenait à injecter du code malveillant dans la page, il pourrait les récupérer.

Pour un usage en interne sur un réseau de confiance, c'est acceptable. Pour une app publique, il faudrait une gestion de session côté serveur.

### Les erreurs techniques sont visibles dans l'interface

Quand quelque chose plante côté serveur, le message d'erreur brut s'affiche dans l'app. C'est pratique pour déboguer, mais en production publique ça peut révéler des informations sur l'infrastructure.

### La configuration Firebase est dans le dépôt de code

Le fichier de configuration Firebase est versionné avec le code. Ce n'est pas un problème en soi — Firebase est conçu pour que cette configuration soit visible — mais il faut s'assurer que les règles de connexion dans la console Firebase limitent bien qui peut s'authentifier.

---

## Ce qui est bien en place

- Les clés serveur (Gemini, Google OAuth) ne sont pas dans le code — elles sont dans un fichier `.env` exclu du dépôt.
- Aucun mot de passe ou secret hardcodé dans le code source.
- L'IA intégrée demande toujours une confirmation avant de créer une tâche ou un événement Calendar. Elle ne peut pas agir à la place de l'utilisateur sans son accord explicite.
