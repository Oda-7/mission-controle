# Migration : xlsx → exceljs

## Date : 2026-06-12

---

## Pourquoi on a changé

La librairie utilisée pour lire et générer les fichiers Excel (`xlsx`, version 0.18.5) contenait une faille de sécurité sans correctif disponible : un fichier Excel malveillant importé par un utilisateur pouvait corrompre silencieusement toute l'application. De plus, l'équipe qui la maintenait a abandonné la version publique — elle ne reçoit plus aucune mise à jour de sécurité.

On l'a remplacée par **ExcelJS**, une alternative open-source activement maintenue, qui génère les mêmes fichiers `.xlsx`.

---

## Ce qui a changé pour l'utilisateur

Rien de visible. Les boutons d'export téléchargent toujours un fichier `.xlsx`, les imports lisent toujours les mêmes colonnes et onglets, et les fichiers générés avant la migration peuvent toujours être réimportés sans problème.

---

## Ce qui n'a pas changé

- Le format des fichiers générés est toujours `.xlsx` standard — compatible Excel, LibreOffice, Google Sheets.
- Les noms des onglets dans les exports sont identiques (« Production (Missions) », « Missions Secondaires », « Synthèse Inventaire », etc.).
- L'interface utilisateur est inchangée.

---

## État des vulnérabilités npm après migration

| Sévérité | Avant | Après |
| --- | --- | --- |
| Haute | 1 faille (librairie xlsx) | **0** |
| Modérée | 0 | 2 (dans une sous-dépendance d'exceljs, non exploitables ici) |

Les 2 failles modérées restantes sont dans une librairie tierce utilisée en interne par ExcelJS. Elles ne sont pas exploitables dans notre contexte, et le seul correctif officiel impliquerait de rétrograder ExcelJS vers une version plus ancienne — ce qui n'est pas recommandé.
