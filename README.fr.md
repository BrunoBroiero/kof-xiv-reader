# KOF XIV Reader

[English](README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Français** ·
[Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) ·
[한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

> Cette traduction n'a pas été relue par une personne francophone. Les corrections sont
> bienvenues.

Un mod de lecteur d'écran pour **THE KING OF FIGHTERS XIV** (Steam, PC). Il lit les menus,
l'histoire, les listes de commandes, les défis et le texte à l'écran avec le lecteur d'écran
que vous utilisez déjà (NVDA, JAWS, ...), dans la langue dans laquelle tourne le jeu.

Par Bruno Broiero, avec l'aide de Claude.

## Ce qu'il fait

- **Menus et options** : l'écran où vous êtes, l'entrée sélectionnée et sa description,
  chaque réglage et sa valeur.
- **Commandes** : l'appareil de chaque joueur et ce à quoi chaque action est assignée,
  touches du clavier comme boutons de la manette.
- **Mode histoire** : chaque ligne de dialogue et chaque fin.
- **Listes de commandes** : comment chaque coup s'exécute, en cinq notations (F10 change).
- **Défis et tutoriel** : le combo demandé, étape par étape, et le texte de chaque leçon.
- **Sélection du personnage, données du joueur, galerie, menus en ligne et replays.**
- **Descriptions** : avec le curseur sur un combattant ou un stage, F2, F3 ou le stick droit disent à quoi il ressemble.
- **Le combat, à la demande** : vie, barres de puissance et chrono de l'attaque chrono
  (voir les touches).
- **Avis, confirmations et messages système**, où qu'ils apparaissent.

## Téléchargement

La dernière version est dans [Releases](../../releases) : un zip avec les trois fichiers
ci-dessous et ce README dans toutes les langues du jeu.

## Installation

Il faut la version Steam PC de KOF XIV, Windows x64 et un lecteur d'écran en marche.

**Seules les copies officielles sont prises en charge.** Le mod est conçu pour la version officielle actuelle du jeu. Sur une copie crackée, modifiée ou non mise à jour, il peut mal fonctionner, et les problèmes qui ne se produisent que là ne seront pas corrigés.

Copiez les trois fichiers du zip dans le dossier du jeu, à côté de `kofxiv.exe` :

```
winmm.dll
prism.dll
tolk.dll
```

Lancez le jeu. Le mod dit « KOF XIV Reader » dès qu'il fonctionne. Aucun fichier du jeu
n'est modifié ni renommé.

Pour désinstaller, supprimez ces trois fichiers, et le dossier `docs` s'il est là.

## Touches

Hors combat :

| Touche | Ce qu'elle fait |
|--------|-----------------|
| F1, ou stick droit à gauche ou à droite | Lit tout ce que l'écran a à lire |
| F2, ou stick droit vers le haut | Élément précédent |
| F3, ou stick droit vers le bas | Élément suivant |
| Haut / Bas | Comme F2 et F3, sur les écrans où les flèches ne déplacent rien : listes des commandes, tableaux, crédits |
| F10, ou clic du stick droit | Change la façon de dire les commandes, entre cinq notations |

En combat, les mêmes touches lisent la vie et les jauges de power (POWER) du jeu :

| Touche | Ce qu'elle fait |
|--------|-----------------|
| F1, ou clic du stick droit | Les deux joueurs : vie et power. En Contre-la-montre, le temps écoulé |
| F2, ou stick droit à gauche | Vie du joueur 1 |
| F3, ou stick droit vers le haut | Power du joueur 1 |
| F4, ou stick droit à droite | Vie du joueur 2 |
| F5, ou stick droit vers le bas | Power du joueur 2 |
| F10 | Change la notation des commandes |

Dans un défi et dans le tutoriel, les touches continuent de lire le combo et la leçon,
pas la vie : voir la section suivante.

Toujours :

| Touche | Ce qu'elle fait |
|--------|-----------------|
| F11, ou les deux clics de stick ensemble | Éteint le lecteur, puis le rallume. Chaque lancement commence lecteur allumé |
| F7 | Arrête de parler |
| F8 | Dit quel lecteur d'écran le mod a trouvé |
| F9 | Marque cet instant dans le journal, en silence : « le problème est ici » |

## Ce que lisent F1, F2, F3 et le stick droit

Beaucoup d'écrans montrent plus que ce qui est sous le curseur : une liste des commandes,
le tableau d'un résultat, les crédits, le combo d'un défi. Le mod ne lit pas tout cela à
l'arrivée, ce serait interminable. Il le garde et le donne avec ces touches : F3 passe à
l'élément suivant, F2 revient au précédent, F1 dit tout d'un coup. À la fin, F3 ne dit
rien : c'est ainsi que l'on sait qu'il n'y a plus rien. À la manette, le stick droit fait
pareil : bas est F3, haut est F2, gauche ou droite est F1.

Ce qu'est un élément dépend de l'écran :

- **Liste des commandes** (depuis le menu pause) : chaque coup avec sa manipulation. Haut
  et Bas fonctionnent aussi. Gauche et Droite changent de page, comme dans le jeu. F10
  change la notation et répète le coup dans la nouvelle.
- **Défis** : chaque étape du combo. Au départ, le combo est dit en entier. Pendant le
  combat, touches et stick restent sur le combo plutôt que sur la vie : F3 ou stick bas
  l'étape suivante, F2 ou stick haut la précédente, F1 ou stick sur un côté le combo
  entier, et le clic change la notation. Les flèches déplacent le combattant, pas le
  lecteur. Si tu ouvres la liste des commandes depuis la pause, les touches lisent la
  liste ; en la fermant, le combo revient.
- **Tutoriel** : chaque phrase de la leçon. Touches et stick comme dans un défi.
- **Résultats**, après un combat : la réplique du vainqueur est dite d'elle-même, et
  c'est aussi la première ligne de ce qui est gardé, donc les touches la redisent.
  Suivent les bonus et les points, une ligne par élément.
- **Crédits** : trop longs pour être lus à la vitesse de l'écran. F3 et F2 les parcourent
  par pages.
- **Données joueur** : l'historique du personnage et les rangs, une ligne par élément. Le
  profil se lit seulement avec F1 à F3, parce que là les flèches déplacent le menu.
- **Sélection de l'ordre** : F1 répète contre qui l'on se bat.
- **Avis** : F1 dit le message, ses détails s'il en a, et l'option sélectionnée. F2, le
  message et l'option. F3, seulement les détails.

## Les cinq façons de dire une commande

Dans le jeu, une commande est une rangée d'images : des flèches, des boutons, un plus. Le
mod en fait des mots, et comme les joueurs arrivent d'endroits différents (la salle
d'arcade, les forums, ou ni l'un ni l'autre), il propose cinq façons d'entendre la même
chose. F10, ou un clic du stick droit, passe de l'une à l'autre, et celle choisie est
gardée pour la prochaine fois.

Une même commande, un quart de cercle avant et coup de poing fort, dans les cinq :

| Notation | Comment ça sonne |
|---|---|
| Normal | bas, diagonale bas avant, avant plus Coup de poing fort |
| Arcade | quart de cercle avant, Coup de poing fort |
| Arcade simplifié | QCF, C |
| FGC | 2 3 6, Coup de poing fort |
| FGC simplifié | 2 3 6, C |

- **Normal** nomme chaque flèche et ne présume rien. La plus longue à entendre, et celle
  par laquelle commencer : une diagonale s'appelle une diagonale, une entrée n'est donc
  jamais prise pour deux.
- **Arcade** nomme la forme que dessine la main plutôt que les flèches qu'elle traverse :
  quart de cercle, demi-cercle, dragon punch et leurs inverses. C'est ainsi que les
  joueurs se disent une commande à voix haute.
- **FGC** utilise les chiffres du pavé numérique, ceux que la communauté écrit : 2 c'est
  bas, 6 c'est avant, 3 la diagonale entre les deux. Avant, c'est là où regarde ton
  combattant, les chiffres ne changent donc pas quand tu changes de côté.
- **Simplifié** n'ajoute rien, il raccourcit les deux précédentes : la forme devient ce
  qu'un joueur écrit (QCF, HCB, DP) et les boutons deviennent les lettres de la borne, A
  coup de poing rapide, B coup de pied rapide, C coup de poing fort, D coup de pied fort.
  La plus rapide à entendre, une fois l'abréviation acquise.

Deux boutons dessinés collés se pressent ensemble, et sont joints par un plus dans toutes
les notations. Une suite de flèches qu'aucune forme n'explique est lue flèche par flèche :
plus long, mais jamais faux.

## Signaler un problème

Appuyez sur **F9** au moment où quelque chose est mal lu, quittez le jeu normalement et
envoyez `KofXIVReader.log` depuis le dossier du jeu (la session précédente est conservée
sous `KofXIVReader.prev.log`). Pas besoin de noter ce que vous avez entendu : le journal
contient les mots exacts.

## Code source

Le code n'est pas encore public ; il le sera une fois le mod bien rodé. Ce qui est publié
ici est libre de téléchargement et d'utilisation.

Le mod contient deux fichiers qui ne sont pas les siens, `prism.dll` et `tolk.dll`, tous
deux issus de [PRISM](https://github.com/ethindp/prism) sous licence Mozilla Public License
2.0 : voir [THIRD-PARTY.md](THIRD-PARTY.md).

## Traductions

Ce README est fourni dans toutes les langues du jeu. Seules les versions anglaise et
espagnole ont été relues par un locuteur ; les corrections aux autres sont bienvenues.
