# 🐓 Chicken Blast — Le Coq Francis

Jeu de **puzzle type Block Blast** aux couleurs de **Le Coq Francis**, jouable dans le navigateur et lançable comme **Mini App Telegram**.

- 🌐 **En ligne :** https://franclecoq.github.io/ChickenBlast
- 🤖 **Telegram :** https://t.me/FrancisLeCoqBot/ChickenBlast

---

## 🎮 Le jeu en bref

Trois blocs t'attendent en bas de l'écran. **Glisse-les sur la grille 8×8** (ou touche le bloc puis la case visée) : ils s'aimantent à la place libre la plus proche. Dès qu'une **ligne** ou une **colonne** est pleine, elle **explose**. Pas de rotation. Quand plus aucun bloc ne rentre, c'est perdu.

### 🐓 Francis vit la partie

Son portrait, en haut à droite, réagit à chaque coup :

| Humeur | Quand |
|--------|-------|
| 😎 Serein | La grille respire |
| 😍 Euphorique | Une ligne explose (plus fort sur un multiple ou un combo) |
| 😱 Larme à l'œil | Ça sent le roussi, la place manque |
| 😭 En pleurs | La défaite approche : il se noie dans ses larmes, et l'eau qui monte est une vraie jauge de danger |

Les seuils sont calés sur 900 parties simulées : il pleure dans environ 8 cas sur 10 juste avant la défaite, et reste serein les trois quarts du temps.

### 🎯 Jeu Libre

Sans fin, avec un record par difficulté. Les blocs grossissent au fil de la partie. La partie est **sauvegardée** : on peut fermer et reprendre plus tard.

| Difficulté | Blocs | Accès |
|------------|-------|-------|
| ⭐ Facile | petits | Tous |
| ⭐⭐ Normal | moyens | Tous |
| ⭐⭐⭐ Difficile | gros | 🔒 Holders |
| ⭐⭐⭐⭐ Expert | énormes | 🔒 Holders |

### 🏆 Aventure (réservée aux holders $FRANC)

**3 vies** pour aller du poulailler à la Lune (12 niveaux, 4 mondes), **puis dans l'Espace** : des niveaux toujours plus durs, jusqu'à la dernière vie (niveau 50 au maximum). Trois sortes d'objectifs :

| Monde | Niveaux | Objectifs |
|-------|---------|-----------|
| 🐔 Le Poulailler | 1 à 3 | 6 lignes · 8 œufs d'or · 400 points |
| 🏡 Le Village | 4 à 6 | 10 lignes · 14 œufs d'or · 700 points |
| 🗼 Paris | 7 à 9 | 14 lignes · 16 œufs d'or · 1 000 points |
| 🌙 La Lune | 10 à 12 | 18 lignes · 24 œufs d'or · 1 400 points |
| 🚀 L'Espace | 13 et + | de plus en plus de lignes, d'œufs et de points, avec de plus gros blocs |

Un **œuf d'or** se ramasse en faisant exploser la ligne ou la colonne où il est caché.

### Score

- **+1 point** par case posée
- **Lignes explosées :** `10 × L² × combo`, où `L` est le nombre de lignes et colonnes sautées d'un coup
- **Combo** (jusqu'à ×5) : il monte à chaque explosion et survit à **2 poses** sans explosion ; la 3ᵉ le fait retomber
- **Grille entièrement vidée :** +300

### Système de points $FRANC (mode Aventure)

- Banque de départ : **200 $FRANC** (une seule fois, jamais négative)
- Niveau terminé : **+600 $FRANC**, soit **7 200** en atteignant le bout de la Lune, et davantage dans l'Espace
- Outil : **−200 $FRANC** (max **2 par niveau**)
  - 🔨 **Marteau** : casse une zone de 3×3
  - 🔄 **Nouveaux blocs** : remplace les trois blocs en attente
- **Seconde chance** : si plus rien ne rentre mais qu'un outil est encore payable, le jeu le propose avant de retirer une vie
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

Un seul fichier, `index.html` : aucun build, aucune dépendance hormis le script Telegram. Visuels, polices (Bangers et Fredoka One, licence OFL) et sons (synthétisés) sont embarqués.

- La grille, les blocs et les effets sont dessinés sur un **canvas** qui s'arrête dès que plus rien ne bouge, pour ménager la batterie.
- **Cinq décors de nuit** (poulailler, village, Paris, Lune, Espace) sont peints par le code, sans aucune image à télécharger. La grille, les boutons et les cartes prennent les couleurs du monde traversé.
- Chaque couleur de bloc porte son **symbole** (cœur, flamme, étoile, trèfle, goutte, lune, fleur, diamant), utile aussi aux daltoniens.
- Si le téléphone peine, le jeu **allège ses effets tout seul** ; il respecte aussi le réglage « réduire les animations ».
- Les règles (`MOTEUR` dans le code) sont séparées de l'affichage, donc simulables : la difficulté a été équilibrée avec un robot joueur.
- Le chrono, qui départage les ex aequo, ne compte que le temps réellement joué.
- La version précédente du jeu est conservée sur la branche `sauvegarde/v1-2026-12-26`.

Le déblocage holder réutilise le même backend que les autres jeux Francis (`/check-franc` sur Supabase) et le même écran de connexion wallet — un wallet connecté sur un jeu débloque tous les autres.

---

## LICENCE
© 2026 [$FRANC by FRANCIS LE COQ]. Tous droits réservés. Ce jeu et son code source sont une création originale dans le cadre du projet $FRANC. Le code est fourni à titre de consultation. Toute reproduction, redistribution, modification ou réutilisation, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite. $FRANC / Le Coq Francis et leurs visuels sont des marques du projet.


© 2026 [$FRANC by FRANCIS LE COQ]. All rights reserved.
This game and its source code are proprietary works created for the $FRANC project.
The source code is made available for inspection purposes only. No part of this game, its source code, assets, or related materials may be copied, reproduced, distributed, modified, published, or otherwise reused without the prior written consent of the copyright holder.
$FRANC, Francis Le Coq, and all related names, logos, characters, and visual identities are trademarks and intellectual property of the project.

🐓 *Cocorico !*
