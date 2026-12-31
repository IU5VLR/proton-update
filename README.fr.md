[English](README.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [中文](README.zh.md)

# PROTON

**Une station FT8, FT4 et JTTY complète pour Windows : récepteur, émetteur, opérateur automatique, carnet de trafic et commande depuis le téléphone dans un seul programme.**

by IU5VLR · Gabriele Ciampalini

**[⬇ Télécharger](https://github.com/IU5VLR/proton-update/releases/latest)** · gratuit pendant 30 jours

[![PROTON](docs/img/cover.fr.jpg)](https://iu5vlr.github.io/proton-update/?lang=fr)

![PROTON](docs/img/radio.png)

*L'écran Radio (interface en anglais). Les stations proviennent d'enregistrements d'essai publics.*

## Ce qu'est PROTON

PROTON est un logiciel pour radioamateurs licenciés. Vous reliez votre émetteur-récepteur au PC par son câble USB et PROTON fait tout ce dont une station a besoin pour les modes numériques : il écoute la bande, décode les signaux, transmet vos réponses, règle la radio et tient le log.

Aucun autre logiciel de modes numériques n'est nécessaire : le décodeur et l'émetteur sont les siens.

## Ce qu'il fait, en pratique

- **Décode le FT8 et le FT4** avec son propre récepteur et affiche chaque station avec drapeau, pays, distance et azimut.
- **Fait le QSO à votre place, si vous le voulez.** En AUTO, il choisit qui appeler, termine le contact et l'enregistre. En MANUEL, vous cliquez et il vous suit, comme dans les logiciels que vous connaissez déjà.
- **Vous dit qui mérite d'être appelé.** L'écran Classement ordonne les stations de chaque période : d'abord les nouveaux pays et les autres continents, et celui qui vous appelle toujours en tête.
- **Montre où vous êtes entendu**, en direct sur une carte, à partir des rapports de réception publics.
- **Ne perd personne qui vous appelle.** Ceux qui arrivent pendant un QSO attendent dans une file et reçoivent une réponse juste après.
- **Pilote la radio tout seul** : trouve le port, règle bande, mode et fréquence, lit la puissance et le ROS.
- **Tient le log** : export ADIF et Excel, avec eQSL, carnet QRZ.com et spots DX cluster envoyés dès que le QSO est enregistré.
- **Fonctionne depuis le téléphone.** Vous scannez un QR code et vous pilotez la station de partout, même en 4G et 5G, avec l'audio de la radio. Rien à installer sur le téléphone.
- **JTTY**, le nouveau mode en texte libre, avec enregistrement des QSO.
- **Neuf langues** : français, anglais, italien, allemand, espagnol, portugais, russe, japonais, chinois.

## Il sait qui va répondre.

Toutes les 15 secondes, PROTON examine chaque station entendue et estime la chance que le QSO aboutisse vraiment depuis votre station, aujourd'hui, sur cette bande. Puis il pèse ce que ce contact vaut pour vous.

- **En AUTO, c'est votre opérateur.** Il appelle, répond, termine et enregistre tout seul. Il donne la priorité à un appel d'un autre continent, met en file ceux qui arrivent pendant un QSO et cesse d'insister quand personne ne répond.
- **Dans le Classement, c'est vous qui commandez.** Les mêmes prévisions deviennent une liste ordonnée, avec la chance de réponse à côté de chaque indicatif. Vous choisissez d'un clic, et PROTON ne prend jamais la main.
- **Il vous dit pourquoi.** Chaque suggestion arrive avec ses raisons en mots simples : vient de finir un QSO, personne d'autre n'appelle, nouveau pays.

**Quand PROTON donne un chiffre, c'est ce qui arrive.** Vérifié sur 525 742 cas de régions et de jours qu'il n'avait jamais vus.

| PROTON dit | 20 % | 40 % | 60 % | 80 % |
|---|:---:|:---:|:---:|:---:|
| C'est arrivé | **20 %** | **38 %** | **57 %** | **77 %** |

**Deux stations appellent, une reçoit la réponse.** PROTON trouve laquelle 81 fois sur 100. Testé sur 67 419 appels qu'il n'avait jamais vus.

![Ranking](docs/img/ranking.png)

*L'écran Classement : qui appeler maintenant, avec la chance de réponse (interface en anglais).*

## Mesuré, pas promis

Nous avons fait tourner PROTON et les deux logiciels FT8 les plus répandus sur les mêmes enregistrements. **A** est le plus utilisé, **B** l'alternative la plus connue. Tous deux étaient réglés sur leur décodage le plus sensible.

### 1. Enregistrements de bande réelle

62 périodes de 15 secondes d'un jeu d'essai FT8 public, dont 38 sur une bande des 20 m chargée.

| | Messages décodés | Avantage de PROTON |
|---|---:|---:|
| PROTON, chaque période séparément | **1 836** | |
| Logiciel B | 1 645 | **+12 %** |
| Logiciel A | 1 460 | **+26 %** |
| PROTON comme vous l'utilisez (il se souvient des périodes précédentes) | **2 038** | **+24 %** sur B · **+40 %** sur A |

Parmi les messages décodés par A, 1,3 % ont échappé à PROTON. Parmi ceux décodés par B, 3,0 %.

### 2. Signaux faibles, avec vérité connue

600 signaux générés à des niveaux exacts dans du bruit blanc, 60 par niveau.

![sensitivity](docs/img/sensitivity.png)

| Niveau du signal | PROTON | A | B |
|---|:---:|:---:|:---:|
| −21 dB | **59 / 60** | 30 / 60 | 3 / 60 |
| −22 dB | **50 / 60** | 2 / 60 | 0 / 60 |
| −23 dB | **32 / 60** | 0 / 60 | 0 / 60 |
| −24 dB | **16 / 60** | 0 / 60 | 0 / 60 |
| Moitié des signaux décodée à | **−23 dB** | −21 dB | −20 dB |

### 3. Bande chargée, avec vérité connue

1 200 signaux générés, 40 par période, de très faibles à très forts.

| | PROTON | A | B |
|---|:---:|:---:|:---:|
| Tous les signaux | **95,9 %** | 85,6 % | 83,6 % |
| Signaux faibles (sous −15 dB) | **86 %** | 56 % | 46 % |

### Ce que cela signifie pour vous

PROTON décode des signaux **2 dB plus faibles que A et 3 dB plus faibles que B**. Pour être décodée par les autres logiciels, la même station aurait besoin d'environ 60 % de puissance en plus (A) ou du double de puissance (B). Cela concerne la réception : la portée de votre propre signal ne change pas.

### Comment nous avons mesuré, et les limites

- Les autres logiciels ont été utilisés tels qu'ils sont distribués, sans modification, dans les versions fournies par Ubuntu 24.04 LTS (décembre 2026). Des versions plus récentes peuvent se comporter autrement.
- Les signaux générés sont des messages standard dans un bruit gaussien, avec le rapport signal/bruit rapporté à 2500 Hz comme d'usage. Les bandes réelles ont aussi du fading et des interférences : c'est pourquoi nous montrons les deux types d'essai.
- Vos résultats dépendent de votre antenne, de votre bruit et de la propagation. Le mois gratuit sert à cela.

## Notre émetteur fonctionne mieux.

Décoder davantage, c'est la moitié du travail. L'autre moitié, c'est faire passer votre appel quand dix stations appellent la même. PROTON gère l'émission à votre place.

- **Il réserve l'appel.** Avec Réserver, votre appel attend tant que la station est occupée et part dès qu'elle peut vous écouter.
- **Un signal propre, automatiquement.** PROTON garde le niveau audio sous contrôle pour que l'ALC reste où il faut, et affiche puissance et ROS pendant l'émission.
- **Il ne gaspille aucune période.** Les réponses partent dès la période suivante, et quand un QSO se termine, celui qui vous appelait reçoit déjà sa réponse.

| | réponses pour 100 appels | |
|---|:---:|:---:|
| PROTON | **17** | |
| Logiciel B, réglages par défaut | 10 | **+70 %** |
| Logiciel A, réglages par défaut | 15 | **+13 %** |

Calculé à partir des taux de réponse mesurés sur 172 596 appels réels de 13 434 stations, dans la même période et à signal égal. Les deux autres logiciels sont avec leurs réglages d'émission par défaut.

## Construit comme un système de contrôle

- **Cœur écrit en Rust** : vitesse native, rien d'autre à installer, mémoire sûre. La fenêtre utilise des technologies web : PC, tablette et téléphone partagent la même interface.
- **Une conception empruntée aux systèmes temps réel des voitures et des installations industrielles** : beaucoup de petits processus, chacun avec une seule tâche, qui ne se parlent que par messages vérifiés. Si l'un s'arrête, il est relancé seul et les autres continuent.
- **Un gardien au-dessus de tout**, avec une règle : dans le doute, l'émetteur est coupé. Chaque émission a une échéance, et si le programme meurt la radio repasse en réception.
- **Fermez la fenêtre et tout s'arrête** en moins d'une seconde (0,6 s mesurée).
- **Protection de l'émetteur** : une limite réglable des minutes d'émission par heure.
- **Liaison distante chiffrée** de bout en bout, directe entre téléphone et station.
- **Plus de 800 contrôles automatiques** avant chaque version.
- **Aucun code repris d'autres logiciels** : le décodeur a été écrit à partir de zéro. Les licences des composants tiers sont listées dans le paquet.

![Dashboard](docs/img/dashboard.png)

*Le Dashboard : le QSO en cours et la carte des endroits où vous êtes entendu (interface en italien).*

<img src="docs/img/phone.png" width="300" alt="PROTON on a phone">

*La même station sur un téléphone.*

## Essayez-le gratuitement pendant 30 jours

1. [Téléchargez l'installateur](https://github.com/IU5VLR/proton-update/releases/latest) et lancez-le.
2. Reliez la radio par son câble USB.
3. Saisissez votre indicatif et votre locator. PROTON trouve la radio tout seul.

C'est la version complète : pas de carte bancaire, pas d'inscription. Pendant la bêta publique, le code de licence après les 30 jours est gratuit lui aussi : demandez-le à IU5VLR.

### Ce qu'il vous faut

- Windows 10 ou 11, 64 bits.
- Un émetteur-récepteur Icom (CI-V) ou Yaesu (CAT) avec USB. PROTON est développé et testé sur l'air avec un Icom IC-7300.
- Internet uniquement pour les cartes, les rapports de réception et la liaison avec le téléphone.

---

PROTON est une bêta publique, non commerciale, fournie sans aucune garantie. Chaque copie est personnelle et ne peut pas être redistribuée. L'émission relève de la responsabilité de l'opérateur licencié : respectez les règles de votre pays, y compris celles sur le fonctionnement automatique.

© 2026 IU5VLR · Gabriele Ciampalini
