# Site de la Section 18 du CoNRS — Chimie et vivant

Site statique (HTML, Bootstrap, JavaScript) publié par GitHub Pages :
**https://section18-conrs.github.io**

## Mettre à jour le contenu

| Contenu | Où | Comment |
|---|---|---|
| Motions, sessions (emploi du temps, compte rendu) | `data/motions.json`, `data/sessions.json` | Éditeur en ligne : https://section18-conrs.github.io/admin/ (compte GitHub membre de l'organisation) |
| Membres | `data/membres.json` | Modifier le fichier |
| Actualités | `data/actualites.json` | Modifier le fichier |
| Espace membres (liens privés) | `prive/espace-membres.md` (jamais publié) | Voir ci-dessous |
| Modèles de rapport d'activité | `documents/modeles/` | `python3 outils/generer_modeles_rapport_activite.py` |

Le site se met à jour environ une minute après chaque envoi sur la branche `main`.

## Espace membres

Le contenu de l'espace membres est **chiffré** : seul `data/espace-membres.enc.json` est publié,
et le mot de passe n'apparaît nulle part dans le code.

1. Écrire le contenu (Markdown) dans `prive/espace-membres.md` — ce dossier est exclu de git.
2. Chiffrer : `python3 outils/chiffrer_espace_membres.py` (le mot de passe est demandé au clavier).
3. Envoyer `data/espace-membres.enc.json` sur GitHub.

La page « Rédaction des rapports » (`redaction.html`) génère les rapports de section en PDF ou LaTeX
directement dans le navigateur ; aucune donnée n'est envoyée sur un serveur.

## Outils

```
pip install -r requirements.txt
```

## Gestion

Le dépôt appartient à l'organisation GitHub `section18-conrs`. Pour transmettre la gestion,
ajouter la personne comme *Owner* de l'organisation (onglet *People*).
