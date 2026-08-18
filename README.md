# 🐓 Chicken Blast — Le Coq Francis

Jeu de **puzzle type Block Blast** aux couleurs de **Le Coq Francis**, jouable dans le navigateur et lançable comme **Mini App Telegram**.

- 🌐 **En ligne :** https://franclecoq.github.io/ChickenBlast
- 🤖 **Telegram :** https://t.me/FrancisLeCoqBot/ChickenBlast

---

## 🎮 Le jeu en bref

Trois blocs t'attendent en bas de l'écran. **Glisse-les sur la grille** (ou tape le bloc puis la case visée). Dès qu'une **ligne** ou une **colonne** est complètement remplie, elle **explose** et libère la place.

Pas de rotation, pas de chrono qui presse : le seul ennemi, c'est la grille qui se remplit. Quand plus aucun des trois blocs ne rentre, la partie s'arrête.

### Deux modes

- **🎯 Jeu Libre** — Choisis ta difficulté et joue sans fin, ton record perso est mémorisé par niveau. Les 2 premiers niveaux sont ouverts à tous ; les 2 niveaux supérieurs sont **réservés aux holders $FRANC**.
- **🏆 Aventure** — **Réservé aux holders $FRANC**. Enchaîne les niveaux avec 3 vies, remplis les objectifs de lignes, gagne des **$FRANC virtuels** et grimpe dans le TOP 3.

### Difficultés

| Niveau | Grille | Blocs | Objectif (Aventure) | Accès |
|--------|:------:|-------|:-------------------:|-------|
| ⭐ Facile | 8×8 | petits blocs | 6 lignes | Tous |
| ⭐⭐ Normal | 8×8 | + blocs moyens (tétrominos) | 10 lignes | Tous |
| ⭐⭐⭐ Difficile | 8×8 | + gros blocs (barres de 5, carré 3×3) | 14 lignes | 🔒 Holders |
| ⭐⭐⭐⭐ Expert | 9×9 | + gros blocs | 18 lignes | 🔒 Holders |

### Score

- **+1 point** par case posée
- **Ligne explosée :** `10 × L² × combo` — où `L` est le nombre de lignes/colonnes sautées d'un coup et `combo` le nombre de poses consécutives ayant explosé quelque chose (plafonné à **×5**)
- Faire sauter une ligne **et** une colonne du même coup rapporte donc bien plus que deux poses séparées

### Système de points $FRANC (mode Aventure)

- Banque de départ : **200 $FRANC** (une seule fois, jamais négative)
- Niveau terminé : **+600 $FRANC**
- Outil : **−200 $FRANC** (max **2 par niveau**)
  - 🔨 **Marteau** — casse un bloc déjà posé
  - 🔄 **Nouveaux blocs** — remplace les trois blocs en attente
- Le **TOP 3** est classé selon les $FRANC gagnés sur une partie

> 💡 Les $FRANC du jeu sont **virtuels** (score interne) et n'ont aucune valeur monétaire.

### 🏁 Fin d'une partie Aventure

L'écran de fin compare **cette partie** à **ton record**, côte à côte, avec l'écart :

```
  CETTE PARTIE          ANCIEN RECORD
   🪙 2 500       VS       🪙 2 000
     3 niv.                  3 niv.
        ⬆ +500 $FRANC de mieux !
```

Si le record tombe, la mention **NOUVEAU RECORD** s'affiche et un bouton *Voir le classement* apparaît pour aller regarder où tu te situes.

### 🏅 Classement mondial

Le TOP 3 du mode Aventure est **partagé entre tous les joueurs** (Supabase, table `chickenblast_scores`), accessible par le bouton **CLASSEMENT AVENTURE** du menu.

- **Un joueur = une ligne** : seul son **meilleur** run est conservé. Un nouveau run n'écrase le précédent que s'il rapporte **plus de $FRANC**, ou **autant en moins de temps**.
- **Ex aequo départagés au temps** : à $FRANC égaux, la partie la plus rapide passe devant. La durée du run s'affiche entre parenthèses à gauche des points (`(2:00) 🪙 3 000`).
- Le joueur voit le **podium**, trois petits points, puis **sa propre ligne avec son rang** (`📍 Toi · #5`). S'il est sur le podium, sa ligne y est simplement surlignée au lieu d'être répétée.
- Le classement est **lisible sans Telegram** (sur GitHub Pages) — simplement sans ligne « Toi », faute d'identité.
- Hors Telegram ou réseau coupé, le jeu retombe sur les scores stockés en local et l'affiche clairement.

### 📉 Budget d'appels Supabase

Le record personnel vit en `localStorage` et c'est lui qui décide s'il faut appeler le serveur. Une partie ordinaire ne coûte **rien** :

| Moment | Appels |
|--------|:------:|
| Démarrage de l'application | **0** |
| Ouverture du sous-menu Aventure | **0** (record perso lu en local) |
| Fin de partie sans record | **0** |
| Fin de partie **avec** record | **1** (écriture) |
| Ouverture du classement mondial | **1** (lecture) |

Le serveur reste l'autorité : il ne garde que le meilleur score, et chaque lecture resynchronise le record local — un `localStorage` vidé ou un autre appareil ne peut donc pas écraser un meilleur score par erreur.

L'écriture passe par l'Edge Function `chickenblast-scores`, qui **vérifie la signature HMAC-SHA256 des `initData` Telegram** avec `BOT_TOKEN` : sans signature valide, aucun score n'est enregistré. Les scores hors bornes et les pseudos contenant du markup sont également rejetés.

La partie en cours en mode Aventure est **sauvegardée automatiquement** : le bouton *Reprendre* la restaure telle quelle (grille, blocs, vies, score).

---

## 🌍 Langues

Français 🇫🇷 / Anglais 🇬🇧 — bascule via les drapeaux, préférence mémorisée.

---

## 🔧 Technique

Un seul fichier, `index.html` : aucune dépendance, aucun build. Les visuels de Francis sont embarqués en base64 pour que le jeu fonctionne hors ligne et dans la WebView Telegram.

Le déblocage holder réutilise le même backend que les autres jeux Francis (`/check-franc` sur Supabase) et le même écran de connexion wallet — un wallet connecté sur un jeu débloque tous les autres.

---

## LICENCE
© 2026 [$FRANC by FRANCIS LE COQ]. Tous droits réservés. Ce jeu et son code source sont une création originale dans le cadre du projet $FRANC. Le code est fourni à titre de consultation. Toute reproduction, redistribution, modification ou réutilisation, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite. $FRANC / Le Coq Francis et leurs visuels sont des marques du projet.


© 2026 [$FRANC by FRANCIS LE COQ]. All rights reserved.
This game and its source code are proprietary works created for the $FRANC project.
The source code is made available for inspection purposes only. No part of this game, its source code, assets, or related materials may be copied, reproduced, distributed, modified, published, or otherwise reused without the prior written consent of the copyright holder.
$FRANC, Francis Le Coq, and all related names, logos, characters, and visual identities are trademarks and intellectual property of the project.

🐓 *Cocorico !*
