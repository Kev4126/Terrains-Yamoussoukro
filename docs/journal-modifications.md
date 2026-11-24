# Journal des modifications - Terrains Yamoussoukro

Ce fichier garde la trace de **chaque modification** du site : ce qui a été fait, dans quel ordre, l'état avant, l'état après, et où (VS Code, Git, GitHub, Render).
À placer dans le dépôt : `docs/journal-modifications.md`.

Règle : une ligne par modification, ajoutée **avant** le commit.

---

## 1. Fichiers du projet et leur fonction

| Fichier ou dossier | Fonction |
|---|---|
| `app.py` | Cœur de l'application Flask : routes (pages), accès à la base SQLite, comptes et sessions, protection CSRF, en-têtes de sécurité, annonces, photos, avis, administration |
| `schema.sql` | Création des tables de la base (MCD) |
| `donnees_initiales.sql` | Chargement initial : ville, quartiers, types de titre et de terrain, comptes et annonces de test |
| `terrains.db` | Base SQLite (générée au premier lancement, ne pas la publier) |
| `secret.key` | Clé qui signe les sessions (générée au premier lancement, dans `.gitignore`) |
| `uploads/` | Photos envoyées par les propriétaires et notaires |
| `templates/base.html` | Gabarit commun (en-tête, pied de page, messages) |
| `templates/index.html` | Page d'accueil : liste des terrains et filtres |
| `templates/terrain.html` | Fiche d'un terrain : photos, informations, vendeur, avis et formulaire d'avis |
| `templates/inscription.html`, `connexion.html` | Création de compte et connexion |
| `templates/mon_compte.html`, `modifier_profil.html`, `profil.html` | Espace personnel, modification du profil, page profil publique |
| `templates/publier.html`, `mes_annonces.html`, `supprimer_annonce.html` | Publication, suivi et suppression des annonces |
| `templates/admin.html` | Espace administrateur (valider ou refuser les annonces, vérifier les comptes) |
| `templates/erreur.html`, `404.html` | Pages d'erreur |
| `static/style.css` | Apparence de tout le site |
| `reparer.py` | À compléter (fonction exacte à confirmer) |
| Dossier des tests | À compléter (51 tests, couverture 100 % au 2026-11-11) |

---

## 2. Journal

### Modification 1 - 2026-11-24 - Espacements du bloc des avis

**Contexte :** les styles écrits directement dans le HTML (`style="..."`) sont ignorés par le navigateur, car `app.py` impose `style-src 'self'` dans la politique de sécurité (CSP).

**Déroulé :**
1. Lecture de `terrain.html`, `style.css` et `app.py` : aucun défaut dans le code des avis.
2. Cause trouvée pour l'espacement : 5 attributs `style="..."` bloqués par la CSP.
3. Décision : déplacer ces styles dans `style.css` sous forme de classes.

| Fichier | État initial | Nouvelle modification |
|---|---|---|
| `static/style.css` | Aucun style pour le formulaire d'avis | Ajout de `.bloc-avis .vide-texte`, `.form-avis`, `.form-avis h3`, `.form-avis .champ`, `.avis-connexion` |
| `templates/terrain.html` | 5 attributs `style="..."` dans la section `bloc-avis` | Remplacés par les classes `form-avis` et `avis-connexion` (et suppression des styles intégrés) |

**Actions à faire :**

| Où | Action | Fait |
|---|---|---|
| VS Code | Modifier `static/style.css` et `templates/terrain.html` | [ ] |
| Navigateur | Tester en local une fiche terrain (Ctrl+F5) | [ ] |
| Git | `git add static/style.css templates/terrain.html` puis `git commit -m "Avis : styles déplacés dans style.css"` | [ ] |
| GitHub | `git push` vers `Kev4126/Terrains-Yamoussoukro` | [ ] |
| Render | Vérifier dans les Logs que le déploiement est terminé | [ ] |

### Diagnostic - 2026-11-24 - Avis qui ne s'affiche pas

**Aucune modification de fichier.** Le flux complet (fiche, formulaire, enregistrement, affichage) a été reproduit avec les vraies fonctions `fiche()` et `poster_avis()` et le schéma SQL : il fonctionne.

Causes restantes à vérifier, par ordre de probabilité :
1. Une autre copie de `terrains.db` est consultée (chemin lu : celui de `app.py` ou la variable `TERRAINS_DB`).
2. Le formulaire n'envoie pas l'avis (utilisateur non connecté, ou erreur 400 de jeton CSRF).
3. Cache du navigateur (Ctrl+F5).
4. Render n'a pas la dernière version (commit non poussé).

Test décisif : en local, connecté, noter le message affiché après « Publier mon avis ».

Constat de conception : le vendeur peut noter sa propre annonce et un même compte peut poster plusieurs avis. Correction prévue au Sprint 6 (avis lié à un achat).

---

## 3. Modifications prévues (non faites)

| Sprint | Contenu |
|---|---|
| 4 | Sécurité : supprimer ou changer les comptes de test, limite des tentatives de connexion. Quartier proposé par le propriétaire, validé par l'administrateur (colonne `quartier.valide`) |
| 5 | Justificatifs : table `document`, envoi sécurisé, fichiers non publics |
| 6 | Rôle « acheteur », table `achat`, avis lié à l'achat (migration de la table `avis`), masquage par l'administrateur |

Détails du schéma : voir le document « MCD Terrains Yamoussoukro v2 ».
