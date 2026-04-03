# Site QCM Mini-Projets SSI

Ce site web permet de s'entraîner aux QCM pour les 4 mini-projets de Sécurité des Systèmes d'Information.

## Structure

- `index.html` : Page principale avec menu pour choisir un mini-projet
- `projet1.html` : QCM pour Mini-Projet 1 (Sécurisation et Analyse Réseau)
- `projet2.html` : QCM pour Mini-Projet 2 (Permissions Linux et Chiffrement)
- `projet3.html` : QCM pour Mini-Projet 3 (Attaques Réseau et Applications Web)
- `projet4.html` : QCM pour Mini-Projet 4 (Firewall et IDS)

## Utilisation

1. Ouvrez `index.html` dans un navigateur web.
2. Choisissez un mini-projet.
3. Répondez aux 20 questions du QCM.
4. Cliquez sur "Soumettre le QCM" pour voir votre score.

## Lancement du serveur

Pour lancer un serveur local :

```bash
cd qcm-site
python3 -m http.server 8000
```

Puis ouvrez http://localhost:8000 dans votre navigateur.

## Contenu des QCM

Chaque QCM contient 20 questions à choix multiple basées sur les rapports des mini-projets.