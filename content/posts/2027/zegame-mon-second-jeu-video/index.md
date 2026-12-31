---
title: "ZeGame : mon second jeu vidéo, de DirectX 6 à WebAssembly"
description: "Retour sur ZeGame, mon jeu de rôle isométrique codé en C++ et assembleur entre 1998 et 2001 : moteur, algorithmes, outils et portage en WebAssembly."
date: "2027-01-02T06:00:00+01:00"
url: /2027/01/zegame-mon-second-jeu-video/
author: Antoine Rey
categories:
  - retour-d'expérience
tags:
  - c++
  - assembleur
  - algorithme
  - pattern
  - open-source
  - genai
usePageBundles: true
featureImage: ecran-chargement-logo-nains.jpg
featureImageAlt: "Écran de chargement de ZeGame : le portail d'une cité de nains et le logo du jeu, un nain grimaçant au bonnet rouge"
featureImageCap: "L'écran de chargement et le logo du jeu, dessinés par Jojotonic."
thumbnail: ecran-chargement-logo-nains.jpg
toc: true
summary: |-
  En 2019, je publiais un article sur [Black Hell, mon premier jeu vidéo](/2019/02/black-hell-mon-premier-jeu-video/), codé en 1996 en **Turbo Pascal** et
  **assembleur x86** lorsque j'étais lycéen.

  Aujourd'hui, plus de 25 ans après sa dernière version, j'aimerais vous faire découvrir mon **second jeu vidéo** nommé **ZeGame**, codé en **C++** et
  **Assembleur** lors de mes études entre 1998 et 2001.
  Avec plus de **50 000 lignes de code**, il s'agit sans aucun doute de mon projet personnel le plus ambitieux.
  À l'époque, il est tout de même bon de le rappeler : pas d'assistant IA de codage pour générer le code ni d'IDE surdoués en complétion et refactoring.

  Je viens de lui offrir une seconde vie sous le nom de **ZeGame Reborn**, un portage jouable
  [directement dans votre navigateur](https://arey.github.io/zegame-reborn/). Je raconte cette renaissance en fin d'article.
  D'ici là, « Reborn » désignera cette version de 2026.

  ![Vue isométrique de ZeGame Reborn : le héros se tient près d'une voie ferrée, au milieu des feuilles mortes et des ruines](/2027/01/zegame-mon-second-jeu-video/premiere-carte-zegame-reborn.jpg)
---

En 2019, je publiais un article sur [Black Hell, mon premier jeu vidéo](/2019/02/black-hell-mon-premier-jeu-video/), codé en 1996 en **Turbo Pascal** et
**assembleur x86** lorsque j'étais lycéen.

Aujourd'hui, plus de 25 ans après sa dernière version, j'aimerais vous faire découvrir mon **second jeu vidéo** nommé **ZeGame**, codé en **C++** et
**Assembleur** lors de mes études entre 1998 et 2001.
Avec plus de **50 000 lignes de code**, il s'agit sans aucun doute de mon projet personnel le plus ambitieux.
À l'époque, il est tout de même bon de le rappeler : pas d'assistant IA de codage pour générer le code ni d'IDE surdoués en complétion et refactoring.

Je viens de lui offrir une seconde vie sous le nom de **ZeGame Reborn**, un portage jouable
[directement dans votre navigateur](https://arey.github.io/zegame-reborn/). Je raconte cette renaissance en fin d'article.
D'ici là, « Reborn » désignera cette version de 2026.

## Il était une fois ZeGame

### L'équipe

En juin 1998, après avoir fait connaissance sur des forums de discussion ([Usenet](https://fr.wikipedia.org/wiki/Usenet)) et des listes de diffusion orientés
développeurs (eGroups), je lance ZeGame en binôme avec **Joël Mouclier** (_Jojotonic_) :
je code seul le moteur 3D isométrique et les éditeurs, pendant qu'il imagine l'univers et réalise les graphismes.
Déjà auteur de BD ([_Dragons_](https://www.bedetheque.com/serie-1989-BD-Dragons-Contremarche-Mouclier.html) et
[_Sémio_](https://www.bedetheque.com/serie-2541-BD-Semio.html)), Jojotonic était un infographiste indépendant talentueux, ce qui lui vaudra d'être embauché
chez [Infogrames](https://fr.wikipedia.org/wiki/Infogrames) l'année suivante.

En mai 1999, [**Guy-Roger Duvert**](https://fr.wikipedia.org/wiki/Guy-Roger_Duvert) (à l'époque compositeur amateur et aujourd'hui compositeur de musiques de
films et réalisateur du long-métrage [Virtual Revolution](https://www.allocine.fr/film/fichefilm_gen_cfilm=247756.html)) tombe sur la page web du jeu et
propose bénévolement ses compositions : il complète notre trio comme musicien, puis scénariste.
Même après le retrait progressif de Joël à l'été 1999, c'est cette équipe de trois qui porte ZeGame jusqu'en 2001.

### Le thème

Fini les shoot'em up. Place à un **jeu de rôle** solo (RPG) inspiré par nos expériences vidéoludiques des années 90 :
_Zelda_, _Ultima_ (7 et Underworld), _Baldur's Gate_, _Fallout_, _The Elder Scrolls_ ou bien encore Final Fantasy 7.
ZeGame plonge le joueur dans un univers volontairement décalé : **le monde des Nains**.
Loin du médiéval-fantastique classique (sans dragons ni magie traditionnelle), on y incarne un jeune humain évoluant au gré de ses choix dans un décor à la
fois féerique et industriel façon Jules Verne (la french touch). Machines à vapeur, tuyaux et métal rouillé tapissent les 3 niveaux proposés.

Forcés de remonter à la surface par manque de ressources souterraines, des **nains savants** y bâtissent usines et métros tandis que leurs champignons géants,
infectés par une bactérie, deviennent hostiles.
Entre **humains pacifistes**, **ogres écervelés** en salopette armés de clés à molette, **robots** de cuivre pilotés de l'intérieur et moines alchimistes
maniant grenades à gaz et lance-flammes pour doubler tout le monde, l'aventure ZeGame cultivait clairement la parodie et le second degré.

![Vue isométrique de ZeGame Reborn : le héros se tient près d'une voie ferrée, au milieu des feuilles mortes et des ruines](premiere-carte-zegame-reborn.jpg)
_Le héros au départ de la première carte, dans ZeGame Reborn._

### Open Source

La première version publique du jeu, la 1.00 alpha pour Windows, date du 30/12/1999.
Le 14 octobre 2000, j'ai publié son code source et un kit de développement, suivis en novembre par les sources des outils.
Le code source était aussi librement accessible sur **SourceForge** via [**CVS**](https://fr.wikipedia.org/wiki/Concurrent_versions_system).
Rappelez-vous, à cette époque, pas de Git ni de SVN et encore moins de GitHub.

Afin d'archiver le projet (pour la postérité ?), en 2020, j'ai consigné sur GitHub le code source [github.com/arey/zegame](https://github.com/arey/zegame)
et son site web d'époque : [arey.github.io/zegame](https://arey.github.io/zegame/) (miroir de [zegame.free.fr](http://zegame.free.fr/)).

Petite anecdote : au tout démarrage du jeu, un premier site avait été mis en ligne par Jojotonic.
Puis, début 2000, il fut hébergé par **BabelOueb**, un portail et hébergeur web gratuit francophone exclusivement dédié aux jeux vidéo.
ZeGame disposait de son propre **nom de domaine** www\.zegame.net visible sur la
[Wayback Machine d'Internet Archive](https://web.archive.org/web/20000902035955/http://www.zegame.net/).

### Reconnaissance

![Antoine Rey devant son stand au salon Milia 2000, à côté d'un PC sur lequel tourne ZeGame:right](stand-milia-2000.jpg "Mon stand au Milia 2000, avec la mention « winner - Joystick Competition ». À l'écran, ZeGame tourne sur un Athlon 700 MHz fourni par AMD.")

En février 2000, le projet gagne une visibilité inattendue :
je remporte le concours organisé par le défunt [**magazine Joystick**](https://fr.wikipedia.org/wiki/Joystick_%28magazine%29) pour exposer ZeGame au salon
multimédia [**Milia 2000**](https://www.lesechos.fr/2000/02/les-valeurs-des-jeux-video-a-la-fete-pour-louverture-du-salon-francais-du-multimedia-737811) à
Cannes, du 15 au 18 du mois.
Pendant le salon, je tiens un stand sur l'espace AMD du Game Developer Village et j'assiste à des conférences sur les relations développeurs/éditeurs.
J'y croise [Ian Livingstone](https://fr.wikipedia.org/wiki/Ian_Livingstone), l'un des auteurs des _Défis Fantastiques_.
Juste derrière mon stand se trouvait celui de [Chris Roberts](https://fr.wikipedia.org/wiki/Chris_Roberts), le créateur de
[_Wing Commander_](https://fr.wikipedia.org/wiki/Wing_Commander_(jeu_vid%C3%A9o)), et de son frère Erin, qui avaient tous deux travaillé sur la série avant de
fonder [Digital Anvil](https://fr.wikipedia.org/wiki/Digital_Anvil). Ça m'a fait sourire :
ce jeu a été l'un des premiers titres PC auxquels je jouais chez mon ami Patrick.
Autre clin d'œil : dans les allées, on pouvait jouer aux **_Fourmis_**, le jeu de stratégie de Microïds adapté du roman de Bernard Werber.
J'y avais travaillé [comme programmeur](https://mobygames.com/game/2784/les-fourmis/credits) pendant un stage durant l'été 1999.

Ma victoire au concours Milia est citée dans le numéro 113 de mars 2000 de _Joystick_, page 16 :

| [![Couverture du magazine Joystick n° 113 de mars 2000::largeur_300](joystick-113-couverture.jpg)](joystick-113-couverture.jpg) | [![Page 16 du magazine Joystick n° 113 : l'article Concours Milia annonce la victoire de ZeGame::largeur_300](joystick-113-page-16.jpg)](joystick-113-page-16.jpg) |
| :---: | :---: |
| La couverture | La page 16 (cliquez pour agrandir) |

_Source : [Joystick n° 113, mars 2000, page 16](https://dn790007.ca.archive.org/0/items/joystick113/Joystick%20113_text.pdf) (Internet Archive)_

Dans la foulée du Milia, le 22 février, accompagné de ma cousine, je suis invité sur le plateau de **JVTV**, l'émission de jeux vidéo de la web-TV
[**CanalWeb**](https://fr.wikipedia.org/wiki/CanalWeb) animée par Sébastien Lubrano.
Ce passage fait connaître le jeu à un plus large public et débouche sur une proposition d'hébergement chez BabelOueb, à l'origine de la création de
_www\.zegame.net_.

## Les fondations

### Un moteur de jeu maison

À la fin des années 90, pas d'[Unity](https://unity.com/) ni de [Godot](https://godotengine.org/) :
développer un jeu vidéo, c'était d'abord développer son moteur. Celui de ZeGame devait savoir :

![Un nain en rouge présente un grand livre de plans, entre un meuble à livres, un établi et un kiosque:right::largeur_300](architecte-nain.png "Un architecte nain, devant ses plans. Dessin de Jojotonic.")

- **Afficher** le monde en 3D isométrique, jusqu'à 33 images par seconde, avec ses ombres et ses transparences.
- **Animer** les personnages et les objets : le héros court, saute et frappe, les vases se brisent.
- **Sonoriser** l'atmosphère : diffuser la musique d'ambiance et gérer les bruitages, plus faibles à mesure qu'on s'en éloigne.
- **Obéir** au joueur, au clavier comme à la manette.
- **Déplacer** les personnages non-joueurs (PNJ) en contournant les obstacles.
- **Scénariser** les rencontres : frappez un vase, un nain renégat pourrait bien en sortir.
- **Charger** les cartes, les images et les sons.
- **Proposer un mode multijoueur** par Internet, le summum de la modernité en 2001.

À chacune de ces fonctionnalités, on peut associer un module plus ou moins maison. Fort heureusement, ZeGame n'a pas tout réinventé.
La gestion du hardware reposait majoritairement sur [**Microsoft DirectX**](https://fr.wikipedia.org/wiki/DirectX), déjà massivement utilisé à l'époque par
les développeurs de jeux vidéo.

| Module          | ZeGame (2001)                                | Reborn (2026) |
| --------------- | -------------------------------------------- | ------------- |
| **Graphisme**   | **DirectDraw**, **Direct3D**, **assembleur** | C++20, [SDL3](https://www.libsdl.org/)   |
| **Animation**   | Scripts maison `.ina`                        | _inchangé_    |
| **Son**         | **DirectSound**, mpglib                      | [miniaudio](https://miniaud.io/)     |
| **Contrôles**   | **DirectInput**                              | SDL3          |
| **Déplacement** | Algorithme A*                                | _inchangé_    |
| **Scénario**    | Scripts maison `.zfs`                        | _inchangé_    |
| **Ressources**  | Archives maison `.zgp`                       | _inchangé_    |
| **Réseau**      | **DirectPlay**, PHP                          | _abandonné_   |

PS : dans la version portée en 2026, les différents modules DirectX ont été remplacés par des librairies Open Source et portables.
Le reste du code a plus de 25 ans.

Le **jeu** a été développé avec **Microsoft Visual C++ 6** et **DirectX 6** (puis 8 pour les contrôles et le réseau).
Les différents **éditeurs** l'ont été avec **Borland C++ Builder 3**.
Créer un jeu vidéo ne demandait pas seulement un moteur, mais aussi tout un ensemble d'outils auxquels je consacre une partie plus loin.
Là encore, si on retourne en 1998, la palette d'outils dédiés à la création de jeux vidéo et accessibles était limitée.
À savoir, [Unreal Engine](https://fr.wikipedia.org/wiki/Unreal_Engine) coûtait une fortune et se limitait aux FPS.
Et [RPG Maker](https://fr.wikipedia.org/wiki/RPG_Maker) ne supportait pas la 3D isométrique.

### Une architecture en couches

L'architecture de ZeGame repose sur 3 couches (tiens, tiens, comme on les retrouve).
En bas, tel un **DAO**, **DirectX** donne accès à la carte graphique, à la carte son et aux périphériques.
Au milieu, le **moteur** enveloppe ces API bas niveau et les expose sous forme de **service**.
Tout en haut, on retrouve la **logique du jeu** qui **contrôle** personnages, scénario et scripts.

Le chef d'orchestre est la [**boucle de jeu**](https://gameprogrammingpatterns.com/game-loop.html).
Voici une version simplifiée de la fonction principale `MainLoop` définie dans
[ZeGameMain.cpp](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ZeGameMain.cpp#L418) :

```cpp
void MainLoop()
{
    // 1. lire le clavier et le joypad
    DI->AnalyseKeys();
    // 2. gérer le son
    GameSoundManager->SoundEffectManage();
    // 3. exécuter les scripts
    GOList->ScenarioManager();
    // 4. animer le héros et les autres personnages
    Hero->Update();
    LGP.Update();
    // 5. dessiner la scène
    ViewMap->AfficheViewCamera();
    // 6. afficher la nouvelle scène à l'écran
    DS->FlipSurfaces();
}
```

### Programmation Orientée Objet

Dans Black Hell, je n'avais qu'effleuré les objets avec Turbo Pascal.
Le langage C++ m'a permis d'exploiter les concepts de Programmation Orientée Objet (POO) : **héritage** et **polymorphisme**.

Côté **héritage**, le héros, les ogres et les décors héritent tous d'une même classe parente
[GameObject](https://github.com/arey/zegame/blob/v1.75/sources/MapEditor/GameObject.h#L66). Elle porte ce qui leur est commun :
un identifiant, une mémoire, des états et un script.

[![Diagramme de classes : Personnage, DecorsObjet et ScenarioObject héritent de GameObject, Personnage hérite aussi de PhysicObject et PersoPNJ hérite de Personnage::largeur_600](diagramme-classes-gameobject.png)](diagramme-classes-gameobject.png)

Là où une classe Java n'a qu'une seule classe mère, le C++ en accepte plusieurs. ZeGame en profite :
un [Personnage](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.h#L126) est à la fois un objet du jeu piloté par des scripts et un
objet physique doté de points de vie.

```cpp
class Personnage : public GameObject, public PhysicObject
```

C'est pratique, mais pas gratuit. Chaque classe mère arrive avec ses propres attributs :
un personnage se retrouve ainsi avec deux identifiants, `iObjectID` et `m_iPhysicID`.
ZeGame échappe néanmoins au fameux [**problème du diamant**](https://fr.wikipedia.org/wiki/Probl%C3%A8me_du_diamant), car `GameObject` et `PhysicObject` n'ont
pas d'ancêtre commun.

Depuis Java 8, les méthodes `default` des interfaces permettent une forme d'héritage multiple, mais du comportement seulement, pas de l'état.
Pour les points de vie d'un personnage, je passerais aujourd'hui par de la composition : il _possède_ un corps physique, plutôt qu'il n'en _est_ un.
**Préférer la composition à l'héritage** :
le [Gang of Four](https://fr.wikipedia.org/wiki/Design_Patterns) le conseillait déjà en 1994, mais à l'époque, l'héritage était roi.

C'est dans les scripts que le **polymorphisme** est le mieux employé. Chaque action (jouer un son, créer un personnage, attendre ...)
hérite de [TAction](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnActions.h#L32) et redéfinit la méthode `PlayAction`.
En voici trois exemples, en version simplifiée :

```cpp
// Jouer un son
void TAction_SoundPlay::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    GameSoundEffectManager->playSoundFrom(iSoundID, posX, posY);
}

// Créer un personnage
void TAction_PersosCreate::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    Personnage *pnj = new PersoPNJ(iPersoType);
    pnj->SetPosition(posX, posY);
    LGP.AddPerso(pnj);
}

// Mémoriser un événement
void TAction_GONewMemory::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    pGO->AddMemory(iMemoryID);
}
```

Le moteur du jeu les exécute sans savoir laquelle il a sous la main :

```cpp
vActions[iPos]->PlayAction(RunningAction, pGO);
```

Même principe pour les fichiers, lus depuis le disque ou la mémoire, et pour les sons au format WAV ou MP3.

### Les design patterns de ZeGame

Le code de ZeGame s'appuie sur plusieurs _design patterns_, dont quatre du catalogue du Gang of Four. En voici cinq, avec leur équivalent dans le monde Java.

**Singleton.** Certaines classes ne doivent exister qu'en un seul exemplaire :
le serveur multijoueur, le gestionnaire de scénarios ou celui du retour de force.
Elles héritent toutes d'un même gabarit, [Singleton\<S\>](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/Singleton.h#L54), écrit en
septembre 2000 d'après un article de Scott Bilas, publié la même année dans le premier volume de
[*Game Programming Gems*](https://gameenginegems.com/gemsdb/book.php?id=3) (acheté aux US).
Son constructeur prévoit même le cas de l'héritage multiple, où l'adresse de l'objet vu comme `Singleton` peut différer de son adresse réelle :

```cpp
int offset = (int)(S*)1 - (int)(Singleton<S>*)(S*)1;
ms_Singleton = (S*)((int)this + offset);
```

Précaution inutile : mes singletons n'ont jamais eu d'autre classe mère. Dans Reborn, un simple `static_cast` remplace ce calcul.
En Java, j'écrirais un `enum` à une seule valeur, comme le conseille Joshua Bloch dans *Effective Java*, ou je laisserais faire **Spring**, dont les _beans_
sont des singletons par défaut.

**Command.** Ce sont les actions de script vues plus haut.
Chacune est un objet doté d'une méthode `PlayAction`, que le moteur range dans une liste et exécute le moment venu. En Java, on pense à `Runnable`.

**[Flyweight](https://fr.wikipedia.org/wiki/Poids-mouche_%28patron_de_conception%29).**
Dix vases peuvent partager [un même script](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnScript.cpp#L1292), chargé une seule fois en
mémoire. Chaque vase ne retient que [l'endroit où il en est](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnScript.h#L115).
En version simplifiée :

```cpp
class TScript            // partagé : un seul exemplaire par fichier .zfs
{
    std::vector<ScriptLine*> vScript[SCN_TRIGGER_MAX];   // conditions et actions
};

class TRunningScript     // propre à chaque vase : quelques entiers
{
    int  iNumScriptLine;   // ligne du script
    int  iPosition;        // action en cours
    int  iFinalTimer;      // heure à attendre avant de continuer
    bool bWaiting;         // en attente ?
};
```

Java fait de même avec les petits entiers : `Integer.valueOf(42)` renvoie toujours le même objet.

**Strategy.**
La recherche de chemin [AEtoile\<Heuristik\>](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FPath.h#L184), que je détaille plus loin,
accepte n'importe quelle façon d'estimer une distance. J'en ai codé deux, avec ou sans déplacement en diagonale.
Là où Java passerait par une interface, comme `Comparator` pour un tri, le C++ fait ce choix dès la compilation, grâce aux templates.

**[Event Queue](https://gameprogrammingpatterns.com/event-queue.html).** Quand le héros frappe un vase, il ne déclenche pas lui-même le script :
il [envoie un événement](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.cpp#L735), déposé dans la liste d'évènements du vase, qui
le traite à son prochain tour :

```cpp
CreateEvent(EVENTS_STATUS_DIRECT, EVENTS_TYPE_JOUEUR, SCN_TRIGGER_PLAYER_FRAPPER, decors);
```

Le héros n'a donc pas à savoir ce que fera le vase. Ce pattern-là n'est pas dans le livre du Gang of Four, mais l'idée est ancienne :
Java 1.1 avait déjà sa classe [`EventQueue`](https://docs.oracle.com/javase/8/docs/api/java/awt/EventQueue.html), qui distribue les clics et les touches du
clavier aux interfaces AWT. **Kafka** et **RabbitMQ** reposent aujourd'hui sur le même principe.

## Programmation bas niveau

### Un peu d'assembleur

Avec une résolution de 640x480 et un taux de rafraîchissement de 33 images par seconde, il fallait calculer jusqu'à 10 millions de pixels par seconde sur un
Pentium II. Pour copier des sprites, DirectDraw s'en charge très bien.
Mais il ne sait [pas mélanger les couleurs](https://learn.microsoft.com/en-us/windows/win32/api/ddraw/nf-ddraw-idirectdrawsurface7-blt) :
ni ombre, ni transparence. Il fallait donc accéder directement à la mémoire de l'image et traiter les pixels un par un.
C'est pour ces boucles que j'ai renoué avec l'**assembleur x86**, déjà pratiqué dans Black Hell et nourri par les démos des _demomakers_.
Les routines sont regroupées dans [DDLibAsm.cpp](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DDLibAsm.cpp).

**L'ombre des personnages.** Dans l'image du sprite, une couleur réservée signale l'ombre. À cet endroit, on assombrit le décor de moitié :

```nasm
cmp  ax, TRANSLUENCECOLOR16   ; pixel d'ombre
jne  SkipNotShadow2
mov  AX, [EDI]                ; lit le pixel du décor
shr  AX, 1                    ; divise par deux rouge, vert et bleu…
and  AX, 0111101111101111b    ; ... sans que les couleurs débordent l'une sur l'autre
mov  [EDI], AX                ; réécrit le pixel
```

| ![Sprite du héros et de son ombre noire sur un fond rose fluo](ombre-1-sprite.png) | ![Le héros copié sur le décor, avec une ombre noire et opaque](ombre-2-copie.png) | ![Le héros sur le décor, avec une ombre qui laisse voir les pavés](ombre-3-resultat.png) |
| :---------------------------------------------------: | :--------------------------------------------------: | :--------------------------------------------------: |
|                  Le sprite d'origine                  |                    Copié tel quel                    |                     Avec l'ombre                     |

_Le fond rose fluo joue le rôle du fond vert au cinéma : tout pixel de cette couleur est ignoré à l'affichage._

ZeGame s'affiche en 16 bits, soit 65 536 couleurs, un compromis courant à l'époque entre qualité et vitesse.
Chaque pixel réserve 5 bits au rouge, 6 au vert et 5 au bleu. Un seul décalage divise donc les trois couleurs à la fois.
Le masque efface les bits passés d'une couleur à sa voisine. Prenons un pixel dont le rouge vaut 21, le vert 43 et le bleu 13 :

```text
              rouge  vert    bleu
départ        10101  101011  01101    21, 43, 13
après shr     01010  110101  10110    10, 53, 22   vert et bleu faux
masque        01111  011111  01111
après and     01010  010101  00110    10, 21,  6   les moitiés
```

**La transparence.** Par défaut, la **fumée** de la locomotive se mélange au décor par le calcul, couleur par couleur. Voici le rouge :

```nasm
and   EAX, RMask       ; rouge du sprite
and   EBX, RMask       ; rouge du décor
imul  EAX, alpha       ; sprite x opacité
imul  EBX, invAlpha    ; décor x (255 - opacité)
add   EAX, EBX
sar   EAX, 8           ; divise par 256
and   EAX, RMask
```

C'est une **moyenne pondérée** : plus la fumée est opaque, plus sa couleur l'emporte sur celle du décor.
Prenons un rouge de 20 pour la fumée, de 8 pour le décor, et une opacité de 100 sur 255 :

```text
fumée     20 x 100 = 2000
décor      8 x 155 = 1240
somme                3240
/ 256                  12    (12,66 tronqué)
```

| ![Sprite d'un nuage de fumée noire sur un fond rose fluo](fumee-1-sprite.png) | ![La fumée copiée sur le décor, totalement opaque](fumee-2-copie.png) | ![La fumée mélangée au décor, que l'on devine au travers](fumee-3-transparence.png) |
| :---: | :---: | :---: |
| Le sprite d'origine | Copié tel quel | Avec la transparence |

Dans Reborn, l'assembleur x86 a disparu : il n'aurait tourné ni sur un Mac Apple Silicon, ni sur un téléphone, ni dans un navigateur.
L'ombre tient désormais en une ligne de C++ :

```cpp
return (background >> 1) & 0x007F7F7F;
```

Avec le masque adapté au 16 bits, cette ligne aurait très certainement déjà fonctionné en 1999.
Le compilateur de Visual C++ 6 aurait sans doute généré les mêmes instructions que moi. Mais depuis Black Hell, j'avais gardé le goût de l'assembleur :
manipuler soi-même les registres du processeur, avouez quand même que c'est fun ?

### DirectX, module par module

Derrière le nom DirectX se cachent plusieurs API, chacune dédiée à un matériel.
Elles reposent sur [COM](https://fr.wikipedia.org/wiki/Component_Object_Model), le modèle objet de Microsoft.
On les appelle depuis C++ à travers des interfaces, un peu comme en Java. ZeGame en utilise 5. Les extraits qui suivent sont simplifiés :
j'ai volontairement retiré la gestion des erreurs.

**DirectDraw : l'affichage 2D.** Chaque image est composée hors de l'écran.
[BltFast](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DDlib.cpp#L1719) y copie les sprites un par un, en ignorant le fond rose.
Une fois l'image terminée, [Flip](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DDlib.cpp#L796) l'affiche d'un coup, sans scintillement :

```cpp
// Copier un sprite dans l'image en préparation
backBuffer->BltFast(x, y, spriteSheet, &spriteRect, DDBLTFAST_WAIT | DDBLTFAST_SRCCOLORKEY);

// Afficher l'image terminée
primary->Flip(NULL, DDFLIP_WAIT);
```

![Animation du double buffer : à gauche, les sprites s'ajoutent un par un à l'image en préparation ; à droite, l'écran affiche l'image précédente](directdraw-flip.gif)
_À gauche, l'image en préparation. À droite, l'écran du joueur. `Flip` échange les deux. L'animation est très ralentie :
dans le jeu, l'échange a lieu à chaque image._

**Direct3D : la nuit.** Dans un jeu en 2D isométrique, la 3D sert aux effets.
Pour faire tomber la nuit, [RenderFilter](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/D3DLib.cpp#L637) pose un rectangle bleu translucide
sur tout l'écran :

```cpp
device->SetRenderState(D3DRENDERSTATE_ALPHABLENDENABLE, true);
device->SetRenderState(D3DRENDERSTATE_SRCBLEND,  D3DBLEND_SRCALPHA);
device->SetRenderState(D3DRENDERSTATE_DESTBLEND, D3DBLEND_INVSRCALPHA);
device->DrawPrimitive(D3DPT_TRIANGLESTRIP, D3DFVF_TLVERTEX, vScreenFilter, 4, NULL);
```

| ![Une carte de ZeGame en plein jour](nuit-1-jour.jpg) | ![La même carte de nuit, recouverte d'un voile bleu](nuit-2-nuit.jpg) |
| :---: | :---: |
| Le jour | La nuit |

C'est le même mélange de couleurs que celui de la fumée, mais confié à Direct3D plutôt qu'au code assembleur.

**DirectSound : les bruitages.** Plus un bruit se situe loin du héros, plus il est faible.
[playSound](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/SoundLib.cpp#L123) règle aussi la balance entre les deux enceintes :

```cpp
pSoundFile->setPan(pan);             // balance gauche / droite
pSoundFile->increaseVolume(volume);  // volume selon la distance
pSoundFile->Play();
```

**DirectInput : les contrôles.** Pas d'événements `keydown` ici.
À chaque tour de boucle, [AnalyseKeys](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/DIlib.cpp#L248) photographie les 256 touches du
clavier en un seul appel :

```cpp
pDIKeyBoard->GetDeviceState(256, (LPVOID) &Keys);
Key_UP    = KEYDOWN(DIK_UP, Keys);
Key_LCTRL = KEYDOWN(DIK_LCONTROL, Keys);   // frapper
```

**DirectPlay : le réseau.** Un joueur héberge la partie, les autres la rejoignent.
En mars 2001, démarrer [le serveur](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MPServer.cpp#L62) tenait en quelques lignes :

```cpp
dpnAppDesc.dwFlags         = DPNSESSION_CLIENT_SERVER;
dpnAppDesc.guidApplication = g_guidZeGame;
dpnAppDesc.pwszSessionName = L"ZeGameSession";
m_pDPServer->Host(&dpnAppDesc, &pDP8AddrLocal, 1, NULL, NULL, NULL, 0);
```

## Quelques algorithmes et une trouvaille

### Afficher le monde avec l'algorithme du peintre

La 3D isométrique de ZeGame est en réalité de la 2D : les **décors** et les **personnages** sont de **simples sprites**.
Rien n'indique à la carte graphique lequel est devant l'autre.
Si le héros est dessiné après la barrière, il apparaît devant ; s'il est dessiné avant, il apparaît derrière. Tout est donc une question d'ordre.

ZeGame applique l'[**algorithme du peintre**](https://fr.wikipedia.org/wiki/Algorithme_du_peintre) :
on peint d'abord le fond, puis on recouvre en avançant vers le spectateur.
À chaque image, décors et personnages sont rangés dans une liste triée sur leur position verticale à l'écran, le
[TYBuffer](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.h#L287).
Une `multimap` de la [STL](https://fr.wikipedia.org/wiki/Standard_Template_Library) fait tout le travail, puisqu'elle garde ses éléments triés :

```cpp
std::multimap<int, sObjetAffichable> YFile;

YFile.insert(std::make_pair(cY, tObjetAffichable(pDecors)));
YFile.insert(std::make_pair(cY, tObjetAffichable(pPersos)));

// du plus lointain au plus proche
for (iter = YFile.begin(); iter != YFile.end(); iter++)
    // afficher l'objet
```

Voici la scène dessinée au ralenti. La ligne blanche indique la position verticale en cours, et l'objet ajouté est en jaune :

![Animation de l'algorithme du peintre : une ligne blanche descend l'écran et les cochons, la barrière et les personnages apparaissent du plus lointain au plus proche](algorithme-peintre-animation.gif)

Reste un piège : les objets longs. Une barrière en biais occupe cinq cases, mais n'a qu'une seule position dans la liste.
Triée d'un bloc, elle passe devant le héros alors qu'il se tient devant elle.
ZeGame prévoit donc de la découper en **lamelles verticales**, une par case, chacune
[triée séparément](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.cpp#L1479) :

| ![Le héros est masqué à tort par la barrière](barriere-1-bloc.png) | ![La barrière découpée en cinq lamelles verticales de couleurs différentes](barriere-2-lamelles.png) | ![Le héros est correctement affiché devant la barrière](barriere-3-tri.png) |
| :---: | :---: | :---: |
| Triée d'un bloc : le héros passe derrière | Découpée en cinq lamelles | Triée par lamelle : le héros passe devant |

### Faire défiler le sol sans tout redessiner

La **caméra suit le héros,** et le sol se décale de quelques pixels à chaque image.
Redessiner toutes les dalles visibles 33 fois par seconde serait inutile, car le sol change très peu d'une image à l'autre.

ZeGame dessine donc le sol **à l'avance**, dans une grille de 16 blocs d'un quart d'écran chacun, conservée si possible dans la mémoire de la carte
graphique : c'est le rôle de [TSolScroll](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.h#L230).
En 640x480, ce buffer occupe environ 2,5 Mo.
À chaque image, il suffit de recopier les morceaux de blocs visibles à l'écran, puis de dessiner les décors et les personnages par-dessus.

Lorsque l'écran approche du bord de la grille, celle-ci avance d'un cran.
Les blocs encore utiles sont conservés, et seuls les 4 nouveaux (en jaune) sont dessinés :

![Animation du défilement : l'écran, encadré en bleu, se déplace dans une grille de 16 blocs, et 4 nouveaux blocs jaunes apparaissent à droite lorsqu'il approche du bord](defilement-sol-animation.gif)

Aucun pixel n'est déplacé pour décaler la grille : on permute des pointeurs. La colonne qui sort à gauche est recyclée à droite, prête à être redessinée.
Voici [Tab2Right](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/MapLib.cpp#L1407), en version simplifiée :

```cpp
TabScreenX += BlocWidth;

// Permutation circulaire vers la gauche
for (int j = 0; j < 4; j++)
{
    DDSurface *Temp = TabBloc[0][j];
    for (int i = 0; i < 3; i++) TabBloc[i][j] = TabBloc[i+1][j];
    TabBloc[3][j] = Temp;
}

// Puis recalcule les bords
for (int u = 0; u < 4; u++) DrawBloc(3, u);
```

Quatre blocs, c'est la surface d'un écran.
Au lieu de redessiner cette surface à chaque image, le jeu ne le fait plus que toutes les 2 secondes environ quand le héros marche vers la droite, et toutes
les 0,7 seconde quand il court.

### Trouver son chemin avec A*

Un ogre veut rejoindre le héros, mais une barrière lui bloque le passage. S'il marche tout droit, il se cogne.
Pour la contourner, ZeGame utilise le célèbre algorithme [**A\***](https://fr.wikipedia.org/wiki/Algorithme_A%2A) (prononcez « A étoile »), codé en mars 1999
dans [FPath.cpp](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FPath.cpp#L142) en m'inspirant des
[pages d'Amit Patel](https://theory.stanford.edu/~amitp/GameProgramming/). Fait notable :
il les a commencées en 1997 et continue de les mettre à jour, près de 30 ans plus tard.

La carte est une grille de cases, libres ou occupées. L'algorithme part de l'ogre et explore les cases de proche en proche.
Pour choisir la prochaine, il additionne deux nombres :

- **le chemin déjà parcouru** depuis l'ogre : 10 par case, 14 en diagonale (une approximation de 10 × √2, sans nombre à virgule) ;
- **une estimation du chemin restant** jusqu'au héros, comme s'il n'y avait aucun obstacle.

La case au total le plus faible passe en premier. Voici le cœur de la boucle, en version simplifiée :

```cpp
while (!contOpen.empty())
{
    get_FirstNode(contOpen, N);      // la case la plus prometteuse
    contVisite.push_back(N);
    if (N.cN == B) break;            // C'est GAGNE !

    // pour chacune des 8 cases voisines encore inconnues
    N2.gval = N.gval + cout;                 // chemin déjà parcouru
    N2.hval = heuristique.Dist(map, gc, B);  // estimation du reste
    contOpen.push_back(N2);
    std::push_heap(contOpen.begin(), contOpen.end(), compGreater);
}
```

| ![Grille isométrique avec l'ogre et le héros sur des cases vertes, séparés par des obstacles sur des cases rouges](astar-1-grille.png) | ![Autour de l'ogre, les cases explorées en bleu, bordées par les cases candidates en jaune](astar-2-exploration.png) | ![Le chemin retenu, en vert, contourne la barrière jusqu'au héros](astar-3-chemin.png) |
| :---: | :---: | :---: |
| Le départ, l'arrivée et les obstacles | Les cases explorées (bleu) et candidates (jaune) | Le chemin retenu |

Et la même recherche en mouvement, case par case :

![Animation de l'algorithme A étoile : l'exploration s'étend case par case depuis l'ogre jusqu'au héros](astar-animation.gif)

Ici, 42 cases explorées suffisent pour trouver le chemin le plus court.
Sans l'estimation, on retombe sur l'[algorithme de Dijkstra](https://fr.wikipedia.org/wiki/Algorithme_de_Dijkstra) : même chemin, mais 244 cases à explorer.
Les algorithmes de graphes m'ont d'ailleurs rattrapé en 2017 avec [celui de Kruskal](/2017/09/algo-java-kruskal-recherche-arbre-couvrant-poids-minium/).

Dans les scripts du jeu, tout cela se cache derrière une simple instruction : `perso.MoveTo(3,3)`.

### Contourner un petit obstacle

Contre un mur, la règle est simple : la case est occupée, le héros s'arrête. Appliquée à un caillou ou à un champignon, elle devient vite agaçante :
le joueur resterait bloqué pour quelques pixels.

Pour ces petits décors, ZeGame remplace donc la case par un **cercle**.
Avant chaque pas, il trace un segment devant les pieds du héros et regarde si ses deux extrémités tombent dans le cercle :

- **aucune** : le passage est libre ;
- **les deux** : l'obstacle est en plein milieu, le héros s'arrête ;
- **une seule** : le héros ne fait que frôler l'obstacle. Le jeu compte de combien de pixels le décaler pour l'en sortir.
  Jusqu'à 9 pixels, il le décale et le laisse continuer. Au-delà, il l'arrête.

Savoir si un point est dans un cercle tient en une ligne, grâce à **Pythagore** :

```cpp
bool isInCircle(int cX, int cY, int rayon, int pX, int pY)
{
    int dx = pX - cX;
    int dy = pY - cY;
    return (sqrt(dx*dx + dy*dy) <= rayon);
}
```

Le reste se trouve dans [DetectColis_DecorsCircle](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.cpp#L1694), en version simplifiée :

```cpp
pt1 = isInCircle(cercleX, cercleY, rayon, x1, y1);
pt2 = isInCircle(cercleX, cercleY, rayon, x2, y2);

if (pt1 && pt2) return true;            // vraie collision
if (pt1 || pt2)
{
    // nombre de pixels à parcourir pour sortir du cercle
    int result = nbPixel(cercleX, cercleY, rayon, x1, y1, x2, y2, peDirection, DX, DY);
    if (result > MAX_DECAL_PIXELS) return true;
    newPeX += DX;                       // on décale le héros
    newPeY += DY;
}
return false;
```

Dans la première scène, le héros frôle un champignon et glisse sur le côté. Dans la seconde, il arrive trop au centre et s'arrête :

![Animation des collisions : le segment tracé devant les pieds du héros rencontre le cercle d'un champignon](collision-cercle-animation.gif)

### Enchaîner les animations

Le héros marche, court, saute, frappe, meurt. Mais il ne bascule pas d'une animation à l'autre n'importe comment.
Chaque personnage est en réalité une petite [**machine à états**](https://fr.wikipedia.org/wiki/Automate_fini), et les enchaînements autorisés sont décrits...
dans un fichier texte.

![Animation du héros qui passe de l'arrêt à la marche, puis à la course:right](enchainement-marche-course-animation.gif "De l'arrêt à la course. L'état courant s'affiche en bas ; le passage marche → course n'a lieu qu'aux images 0 ou 7 du cycle.")

Pour le héros, c'est `Hero.ina` : 13 animations et 103 transitions. Chaque ligne dit « depuis tel état, sur telle image, je peux passer à tel autre » :

```text
P:MARCHE1  F:COURSE1  A:7  B:7  I:COURSE1
P:MARCHE1  F:MEURT1   A:n  B:0  I:MEURT1
```

- `P` l'état de départ, `F` l'état visé, `I` l'état réellement adopté ;
- `A` l'image du cycle où la bascule est permise, `B` l'image sur laquelle on enchaîne.

On ne passe de la marche à la course que sur l'image 0 ou 7 du cycle, une par jambe d'appui.
Comme dans la vraie vie, on ne se met pas à courir au milieu d'un pas : on s'appuie sur un pied, et l'autre part plus loin.
Les deux animations ont alors presque la même pose, et la transition passe inaperçue. En revanche, on meurt à tout moment (`A:n`, « n'importe quelle image »).

À chaque tour de boucle, [Fut2PresEtat](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PersoLib.cpp#L491) compare l'état voulu à l'état
courant et choisit la transition qui convient. Tourner, faire demi-tour, s'arrêter net après une course :
tout est piloté par ces quelques lignes de données, sans recompiler une seule ligne de C++.

### Moteur de scripts

Un vase qui se brise et libère un nain, un robot qui rend les coups, une locomotive qui fume, un hibou qui hulule de temps en temps :
rien de tout cela n'est codé en dur dans le jeu. Ces comportements sont décrits dans des fichiers texte `.zfs`, que le **moteur de scripts** lit et exécute.
On peut ainsi imaginer une nouvelle rencontre ou en régler le rythme sans recompiler le jeu.

Aujourd'hui, on parlerait de [**DSL**](https://fr.wikipedia.org/wiki/Langage_d%C3%A9di%C3%A9) (_Domain-Specific Language_) :
un petit langage dédié à un seul domaine.
Celui de ZeGame sert à scénariser, et rappelle [**Gherkin**](https://cucumber.io/docs/gherkin/reference/), le langage de Cucumber, avec son _Given / When /
Then_. Chaque ligne de script répond à trois questions :

- **Quand ?** (_When_) Le déclencheur : le héros frappe l'objet, un personnage entre dans une zone...
- **À quelles conditions ?** (_Given_) Ce que l'objet a gardé en mémoire, le hasard, le temps écoulé...
- **Pour quoi faire ?** (_Then_) Les actions à enchaîner : changer d'animation, créer un personnage, jouer un son...

Voici deux lignes du script [VaseKiSeBrise2.zfs](https://github.com/arey/zegame/blob/v1.75/docs/gamedoc/zegame/World/VaseKiSeBrise2.zfs).
La première réagit au premier coup, la seconde au suivant :

```text
Trigger    = PLAYER_FRAPPER
Conditions = { DontKnow(FRAPPE_PAR_LE_HERO) }
Actions    = { NewState(BRISE2)! & WaitEnd(0) &
               CreateNPC(NAINRENEGAT1, 0.7, 0.5, offset, MISTER_LE_RENEGAT) & NewMemory(FRAPPE_PAR_LE_HERO) }

Trigger    = PLAYER_FRAPPER
Conditions = { Know(FRAPPE_PAR_LE_HERO) }
Actions    = { NewState(MISTER_LE_RENEGAT, MEURT1) & Sleep(3000) &
               DeleteNPC(MISTER_LE_RENEGAT) & Sleep(200) &
               NewState(REBUILD1) & DelMemory(FRAPPE_PAR_LE_HERO) }
```

Au premier coup, le vase se brise. `WaitEnd(0)` attend la fin de cette animation, signalée par le `!`, puis un nain renégat apparaît.
Le vase retient qu'il a été frappé.
Au second coup, le nain meurt, `Sleep(3000)` patiente 3 secondes, le corps disparaît et le vase se reconstruit, prêt à recommencer.
Le langage est même bilingue : `CreateNPC` peut aussi s'écrire `CreerPerso`, et `Sleep`, `Dormir`.

![Animation du script du vase : le héros brise le vase, un nain en sort, et l'action en cours est surlignée dans la liste des actions](script-vase-animation.gif)

Reste une difficulté : comment attendre sans figer le jeu, qui doit continuer d'afficher ses 33 images par seconde ?
La solution est une trouvaille maison, et sans doute la portion de code dont je suis le plus fier.
Chaque script en cours retient le numéro de l'action où il s'est arrêté.
À chaque tour de la boucle de jeu, [ScriptsManager](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/GameObject.cpp#L310) le reprend à cet
endroit, enchaîne les actions, et rend la main dès que l'une d'elles demande d'attendre. En version simplifiée :

```cpp
// Pour chaque script de l'objet en cours d'exécution
do
{
    scriptLine->ExecuteAction(running->iPosition, *running, this);
    if (!running->bWaiting) running->iPosition++;   // action suivante
}
while (!running->bWaiting && running->iPosition < nbTotalActions);
```

[Sleep](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/ScnActions.cpp#L591) ne dort donc pas :
il note l'heure du réveil, puis la compare à l'horloge du jeu à chaque passage.

```cpp
void TAction_Sleep::PlayAction(TRunningScript &RunningAction, GameObject *pGO)
{
    if (!RunningAction.bWaiting)      // premier passage
        RunningAction.iFinalTimer = GameHistory->GetTime() + riSleepTime->random();

    RunningAction.bWaiting = (RunningAction.iFinalTimer >= GameHistory->GetTime());
}
```

Plusieurs scripts progressent ainsi en même temps, sans créer un seul thread.
Sans le savoir, j'avais réinventé le principe des [**coroutines**](https://fr.wikipedia.org/wiki/Coroutine), que l'on retrouve aujourd'hui derrière
`async/await` en C# ou en JavaScript.

## L'outillage

Un moteur de jeu ne sert à rien sans **contenu**.
Or aucun logiciel du commerce ne savait produire des **décors**, des **animations** et des **cartes** au format de ZeGame.
J'ai donc développé **4 outils** avec Borland C++ Builder, publiés avec leur documentation dans un kit de développement en octobre 2000.
Le plus simple pour les présenter est de suivre une image, de sa création jusqu'au jeu.

### Du dessin au décor

Jojotonic modélise ses décors et ses personnages sous **3D Studio Max**, puis les retouche sous **Photoshop** et [**Pro Motion**](https://www.cosmigo.com/).
L'image obtenue est plate : rien n'indique au jeu où elle touche le sol, ni si l'on peut marcher dessus.

C'est le rôle du **Tile Editor**.
On pose l'image sur une grille isométrique, on sélectionne les losanges qu'elle occupe au sol, puis on précise pour chacun la hauteur, le type de terrain et
la gestion des collisions :

![Fenêtre du Tile Editor : un mur posé sur une grille isométrique, avec ses propriétés de terrain et de collision](tile-editor.jpg)

### Donner vie aux personnages

Chaque animation est rendue sous 8 angles, un par direction. L'**Anim Editor** assemble ces images dans une seule grande planche.
Celle de la course en compte 128, soit 16 par direction :

![Deux rangées de sprites du héros en train de courir, sur un fond rose fluo](planche-sprites-course.png)
_Un extrait de la planche : les 16 images de la course vers la gauche, puis le début de la direction suivante. Le fond rose n'est jamais affiché dans le jeu._

On y place ensuite, image par image, la zone des pieds et le centre de gravité, qui évite au héros de sursauter quand il passe de la marche à la course :

![Fenêtre de l'Anim Editor : une image de la course du héros, la liste des animations et l'éditeur de scripts](anim-editor.jpg)

En bas à gauche, on aperçoit le script `.ina` qui décrit les enchaînements autorisés entre deux animations.
Dans la documentation, je qualifiais moi-même cet éditeur de « _complex (and especially not very user-friendly)_ ».

### Composer une carte

Le **Map Editor** affiche la carte dans la même vue isométrique que le jeu. On choisit un sol ou un décor dans une palette, on clique et il est posé.
Les losanges virent au rouge si la place est déjà prise :

![Fenêtre du Map Editor : la carte en vue isométrique, entourée des palettes de décors et d'outils](map-editor.jpg)

C'est aussi là que l'on relie un objet à son script. On reconnaît ici le vase de la section précédente, avec `VaseKiSeBrise2` :

![Propriétés du vase dans le Map Editor, avec le script VaseKiSeBrise2 associé](map-editor-script-vase.jpg)

### Packager le tout

Images, sons, cartes et scripts représentent une multitude de petits fichiers.
**BuildPakFile** les regroupe dans quelques archives `.zgp` (format propriétaire _zegame package_), d'après un fichier de configuration :

```ini
[FILTER_0]
Type      = FOLDER
Folder    = Tiles\
Recursive = Yes
FilterIN  = bmp, dec, LiD
```

Côté jeu, le code qui charge une image ou un son ignore d'où elle vient.
La fonction [fopenFV](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FileVirtual.cpp#L282) cherche le fichier dans les archives et sur le
disque, dans l'ordre choisi, puis renvoie un objet qui se lit toujours de la même façon. C'est le principe d'un **système de fichiers virtuel**.

Les jeux de l'époque en étaient friands, à commencer par [*Quake*](https://fr.wikipedia.org/wiki/Quake) et ses fichiers `.pak`.
Mon code trahit d'ailleurs l'influence :
la méthode qui fouille les `.zgp` s'appelle [IsInPakFiles](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/FileManager.h#L52).
En Java, on retrouve l'idée dans [**Apache Commons VFS**](https://commons.apache.org/proper/commons-vfs/filesystems.html), qui lit de la même manière un
disque, un zip ou un serveur FTP, et dans le JDK, dont le module
[`jdk.zipfs`](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.zipfs/module-summary.html) ouvre un JAR comme un répertoire.

Avec le recul, ces outils m'ont demandé presque autant de travail que le jeu lui-même. L'éditeur de cartes a même eu droit à sa renaissance :
il est intégré à Reborn.

## 25 ans plus tard

### Chantiers inachevés

En parcourant le code, on tombe sur des chantiers à peine ouverts. Les idées foisonnaient. Mais beaucoup sont restées en l'état.
Elles contribuent à ce sentiment de jeu inachevé.

**Le moteur physique.** Fin août 2000, je pose les bases d'une modélisation du monde prenant en compte quelques lois de la physique.
Chaque [PhysicObject](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PhysicObject.h#L34) a une masse en grammes et un volume en mètres
cubes.
Les [projectiles](https://github.com/arey/zegame/blob/v1.75/sources/ZeGame/Sources/PhysicProjectileObject.h#L33) (flèches, lances, balles et même missiles) y
ajoutent une résistance à l'air :

```cpp
float m_fWeight;         // Masse de l'objet (en grammes)
float m_fVolume;         // Volume au repos de l'objet (en metre cube)
float m_fAirResistance;  // Resistance a l'air (grammes/metre/sec)
```

Il ne manquait que... l'application : aucun calcul n'utilise ces valeurs. Au démarrage, le jeu cherche un fichier `Projectile.cfg` qui n'a jamais été livré.
Seuls les points de vie, notés « variables provisoires », ont servi.

**Les autres chantiers prévus :**

- **Les combats** : l'ogre encaisse les coups, mais ne les rend jamais. Son animation d'attaque existait pourtant.
- **La météo** : un brouillard et un déclencheur de script `METEO` sont prévus, mais jamais activés.
- **La sauvegarde** : la fonction de chargement se résume à un commentaire. Mais aucune fonction de sauvegarde de l'état du monde n'est codée.
- **Le multijoueur** : les joueurs se connectent et voient leurs pseudos, sans jamais pouvoir se croiser dans le jeu.

### Renaissance

Avant de rédiger cet article, je me suis amusé à ressusciter le jeu développé à l'époque sur un Pentium II tournant sous Windows 98.

Le portage sur **macOS**, **Windows 11**, **Linux**, **Android** et même dans le navigateur avec [**WebAssembly**](https://webassembly.org/) a été réalisé par
[Claude Code](https://claude.com/product/claude-code).
En un après-midi, il a migré le code C++98 et DirectX 6 vers C++20, SDL3 et [CMake](https://cmake.org/).
Trois jours après le début du chantier, le jeu tournait sur toutes ces plateformes.
Sans IA générative, je ne me serais jamais lancé dans ce revival laborieux.
Le résultat est visible sur [arey.github.io/zegame-reborn](https://arey.github.io/zegame-reborn/). Je vous invite à tester pour le fun cette version WebAssembly.

Et pour ceux qui préfèrent regarder, voici le jeu en vidéo :

{{< youtube w2GoGBSNrMU >}}

## Conclusion

Contrairement à Black Hell, je n'ai jamais pu achever ZeGame comme je l'aurais aimé.
Après deux ans de développement très actif, l'essoufflement s'est fait sentir.
En avril 2001, je l'écrivais moi-même sur le [site du jeu](https://arey.github.io/zegame/news.html) : « _signe de la triste (sniff...)
perte de vitesse de ZeGame_ ».
L'ampleur du travail était colossale pour un seul développeur, et Jojotonic n'était plus aussi disponible pour apporter de nouveaux graphismes et de nouvelles
idées.

Je n'en garde pourtant aucun regret : j'ai beaucoup aimé cette période. Développer un jeu est une formidable école.
On s'y aguerrit en programmation et on touche à tout : algorithmie, optimisation, graphisme, son, réseau, architecture, outillage...
ZeGame m'a aussi ouvert les portes de mon stage chez Microïds.

Plus de deux décennies après, parcourir ce code m'a fait sourire. Les pratiques Clean Code n'étaient pas appliquées :
aucun test unitaire, des classes à rallonge, des commentaires qui paraphrasent le code... L'art d'écrire du code de qualité a changé, et c'est tant mieux.
Reborn, lui, compte plus de 120 tests automatisés.

En avril 2001, le fichier `ZeGame.txt` de la dernière version se projetait ainsi :

> Finally, it would become a good CRPG like daggerfall, ultima or baldur's gate with actions like in zelda or revenant, so see you soon ... in 14 years maybe.

Il en aura fallu 25. Dans Reborn, les ogres rendent enfin les coups. Le moteur physique, lui, attend toujours. Une version en 3D (avec Claude Fable ?)
me tenterait bien : rendez-vous dans 14 ans, peut-être.

Et vous, quel vieux projet dort au fond de vos disques durs ? Racontez-le-moi en commentaire. Avec l'IA générative, c'est peut-être le moment de le réveiller.

![Croquis à l'encre d'un jeune héros au regard sombre et d'un nain coiffé d'un chapeau](croquis-heros-nain.jpg)
_Un jeune héros et un nain, croqués par Jojotonic. © Joël Mouclier_
