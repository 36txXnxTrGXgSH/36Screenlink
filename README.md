# 36Screenlink

Utilise une tablette ou un téléphone Android comme écran étendu d'un PC Windows, en Wi-Fi ou en USB, avec tactile, clavier, stylet et son. Windows le voit comme un vrai moniteur. En français, réalisé avec Claude.

**[Télécharger](https://github.com/36txXnxTrGXgSH/36Screenlink/releases/latest)** · **[Page de présentation](https://36txxnxtrgxgsh.github.io/36Screenlink/)**

## Installation

Dans la page **Releases** du dépôt :

1. Sur le PC, téléchargez et lancez `36Screenlink-Setup.exe`.
2. Sur l'appareil Android, téléchargez et installez `36Screenlink.apk`, puis ouvrez l'application.
3. Comparez le code à 6 chiffres affiché sur le PC et sur l'appareil. S'il est identique, confirmez des deux côtés.
4. Pour un téléviseur Samsung : `36Screenlink-TV.wgt`, voir [Télévision Samsung](#télévision-samsung-tizen).

C'est tout : l'écran étendu apparaît. Ensuite, 36Screenlink démarre avec Windows, et il suffit d'ouvrir l'application.

PC et appareil doivent être sur le même réseau Wi-Fi.

| Avertissement possible | Quoi faire |
|---|---|
| « Windows a protégé votre ordinateur » | *Informations complémentaires*, puis *Exécuter quand même* : l'installateur n'est pas signé |
| Android bloque l'installation de l'APK | Autorisez l'installation depuis votre navigateur ou gestionnaire de fichiers |

## Prérequis

| Élément | Requis |
|---|---|
| **PC** | Windows 10 22H2 ou Windows 11, x64 |
| **GPU** | NVIDIA, AMD ou Intel, dédié ou intégré au processeur, avec encodage vidéo matériel HEVC ou H.264 et pilote à jour |
| **Android** | Android 11 ou plus récent |

Testé uniquement avec une RTX 3080, une tablette Lenovo Idea Tab Pro et un téléphone Motorola edge 60. AMD et Intel passent par Media Foundation, validé sur la RTX 3080 mais **pas encore sur un vrai GPU AMD ou Intel**. Sur un autre PC, Windows peut refuser le pilote, notamment avec Smart App Control.

## Tablette ou téléphone

La même application sert aux deux et s'adapte toute seule :

- **Tablette :** un grand second écran. L'orientation suit l'appareil.
- **Téléphone :** un petit écran d'appoint, pour une messagerie, un lecteur ou un tableau de bord à côté du clavier. Il s'ouvre en paysage, même avec la rotation d'Android verrouillée, et le menu parle de « Téléphone ».
- **Résolution sur téléphone :** l'écran Windows prend le mode le plus proche disponible. Sur le Motorola edge 60 (2712×1220, 120 Hz), c'est 2400×1080 à 60 Hz pour l'instant.

### Deux appareils en même temps

Une tablette et un téléphone peuvent être connectés ensemble, en USB ou en Wi-Fi : Windows voit alors trois écrans, le moniteur du PC et un écran par appareil.

- **Appairage :** chaque appareil a sa propre clé. Pour en ajouter un second, ouvrez l'application sur cet appareil, touchez *Nouvel appairage*, puis comparez le code. Le premier reste appairé.
- **Réglages :** mode d'affichage, fréquence et orientation se règlent depuis le menu de chaque appareil, pour lui seul.
- **Son :** la *Sortie son* de chaque menu propose le PC, cet appareil et chacun des autres appareils connectés, téléviseur compris. Le son part vers un seul appareil à la fois.
- **Glisser une icône :** le choix d'écran montre les trois écrans ; celui de l'autre appareil s'appelle « Autre appareil ».
- **Arrivée ou départ d'un appareil :** Windows réorganise les écrans. L'image de l'autre appareil se coupe alors environ deux secondes, le temps de repartir à la bonne place.
- **Affichage :** *Tablette seule* (ou *Téléphone seul*) ne garde que cet appareil : l'écran du PC s'éteint et l'autre appareil attend. *Tablette et téléphone* éteint seulement l'écran du PC : les deux appareils restent allumés. *Étendu* rallume tout.

## Télévision Samsung (Tizen)

Un téléviseur Samsung sous Tizen 5.5 ou plus récent peut lui aussi afficher l'écran du PC, à faible latence (60 à 100 ms selon l'image, en 4K sur un téléviseur 4K, sinon en 1080p, à 60 images/s ; détail plus bas). L'image passe directement au décodeur matériel du téléviseur par son lecteur WebAssembly, sans le tampon d'une demi-seconde d'un lecteur web ordinaire.

- **Réseau local seulement :** le téléviseur ne contacte que le PC, sur le réseau local, en flux chiffré. Rien ne sort vers Internet, aucun compte, aucun serveur.
- **Connexion :** ouvrez l'application sur le téléviseur ; elle cherche le PC sur le réseau et affiche un code à 6 chiffres. Comparez-le avec celui du PC, puis confirmez avec la touche **OK** de la télécommande.
- **Piloter le PC à la télécommande :**

  | Touche | Mode souris (par défaut) | Mode touches |
  |---|---|---|
  | Croix | déplace le pointeur, de plus en plus vite si on la tient | flèches du clavier |
  | OK | clic gauche ; maintenu : clic droit | Entrée |
  | Chaîne + / − | défilement | page précédente / suivante |
  | Retour | Échap | Échap |
  | Lecture/Pause, Volume, Muet | lecture/pause et volume du PC | idem |

- **Appui long :** chaque touche a une seconde fonction quand on la tient plus d'une demi-seconde.
  | Touche | Appui bref | Appui long |
  |---|---|---|
  | OK | clic | clic droit |
  | Retour | Échap | fermer la fenêtre (Alt+F4) |
  | Appui sur Chaîne | menu | changer de fenêtre : le sélecteur Alt+Tab de Windows, choix à la croix, OK pour ouvrir |
  | Appui sur Volume | couper le son | — (gardé par le téléviseur) |
  | Lecture/Pause | lecture ou pause | mode vidéo |
- **Mode vidéo :** la croix pilote le lecteur au clavier (YouTube, Netflix, Prime Video, VLC…) : gauche et droite reculent et avancent, tenues elles défilent ; haut et bas règlent le volume du lecteur ; OK met en pause (long : plein écran) ; Chaîne +/− passe à la vidéo suivante ou précédente.
- **Télécommande classique Samsung** (mode TV, avec pavé numérique) : MENU ouvre le menu (long : changer de fenêtre), EXIT fait Échap (long : fermer la fenêtre) et ne quitte plus l'application, TV/VIDEO fait lecture/pause (long : mode vidéo). Le pavé devient un pavé de raccourcis : 1 2 3 reculer, lecture/pause, avancer ; 4 5 6 vidéo précédente, plein écran, suivante ; 7 8 9 fenêtre précédente, fermer l'onglet, **fermer la fenêtre** (Alt+F4, en un appui) ; 0 écrire un texte (tenu : afficher le bureau) ; appui long : le chiffre. Ses touches de lecteur DVD (⏪ ⏩ ▶ ⏹), RETURN et la rangée du bas ne sont pas transmises par le téléviseur.
- **Selon le mode :** en mode *Touches*, CH ∨ / ∧ font Tab et Maj+Tab pour passer d'un élément à l'autre de la fenêtre (tenus : page suivante ou précédente), les chiffres se tapent tels quels (appui long : raccourci) et ENTER long ouvre le menu contextuel ; en mode vidéo, les chiffres sautent dans la vidéo (0 à 90 %, comme sur YouTube) et TV/VIDEO active les sous-titres. L'appui long sur MUTE reste au téléviseur (menu de synthèse vocale).
- **Aide :** le menu récapitule les touches (*Touches de la télécommande*) : une page par mode (Souris, Touches, Vidéo, Changer de fenêtre), parcourue avec ◀ ▶, où la télécommande dessinée s'anime touche par touche avec le rôle de chacune.
- **Menu :** un appui sur le bouton Chaîne (ou la touche Menu d'une autre télécommande) ouvre le menu : choix du pilotage, affichage (étendu, dupliqué, télévision seule), menu Démarrer, afficher le bureau, changer de fenêtre, saisie d'un texte avec le clavier du téléviseur, mesures, quitter.
- **Hors affichage du PC**, la télécommande retrouve son usage normal (volume et chaînes du téléviseur). Les touches Netflix, Prime Video, Rakuten et Accueil restent au téléviseur : le système les réserve. Sur l'UAC ou l'écran de verrouillage du PC, la télécommande n'agit pas.
- **Appairage :** OK confirme le code. Pour appairer un autre PC, appuyez sur le bouton Chaîne quand l'écran du PC n'est pas affiché, ou choisissez *Autoriser un nouvel appairage* dans le menu. Les touches 123, micro et mode Ambiant ne sont pas utilisables : comme Netflix, Prime Video et Rakuten, le téléviseur les garde pour lui.
- **Performances mesurées** sur un Samsung UE55TU8005 (gamme 2020, **Tizen 5.5**, navigateur Chromium 69), avec un PC équipé d'une RTX 3080 :

  | Mesure | Résultat |
  |---|---|
  | Image | 3840×2160 en HEVC sur un téléviseur 4K, sinon 1920×1080 en H.264 ; 60 images/s, débit réglé tout seul jusqu'à 30 Mb/s |
  | Latence en 4K | 60 à 75 ms sur un écran peu animé, environ 90 ms (95 % sous 155 ms) pendant une vidéo |
  | Latence en 1080p, vidéo plein écran | 75 à 85 ms en moyenne (médiane 82 ms, 95 % des images sous 135 ms), vers 28 Mb/s |
  | Latence en 1080p, écran peu animé | 60 à 75 ms (bureau, documents) |
  | Stabilité | 15 min de vidéo à 60 images/s : chaque minute entre 75 et 85 ms, sans dérive |
  | Où passe le temps | PC et réseau : 7 à 17 ms (encodage 2 à 6 ms, chiffrement sous 1 ms) ; lecteur vidéo du téléviseur : environ 65 ms, fixe sur ce modèle |

  La latence va de la capture sur le PC à l'instant où le lecteur du téléviseur présente l'image, horloges synchronisées. Elle n'inclut pas les traitements d'image propres au téléviseur, qui dépendent de ses réglages. Environ 80 ms conviennent pour regarder, présenter ou suivre un tableau de bord, mais restent trop élevés pour un travail fin à la souris : pour cela, un câble HDMI et le *Mode Jeu* restent plus rapides.
- **Réglage conseillé du téléviseur :** désactivez *Clarté de l'image* (Auto Motion Plus), *Contraste numérique* et *Amélioration du contraste* : ces traitements ajoutent du retard après l'affichage. En mode d'image *Dynamique* ou *Vif*, les couleurs paraissent criardes ; *Film* ou *Standard* donne un rendu fidèle.

- **Son :** le menu du téléviseur choisit où sort le son du PC : sur le PC, le téléviseur, ou la tablette et le téléphone connectés.
- **Dupliquer** garde l'écran du PC dans sa résolution ; un écran ultra-large ou 4K est réduit pour le téléviseur, avec des bandes noires, sans déformation. Préférez ce menu à la duplication de Windows (Win+P), qui impose la même résolution aux deux écrans.

**Installation :** l'application n'est pas publiée sur le magasin Samsung, et le paquet `36Screenlink-TV.wgt` de la release n'est pas signé : un téléviseur n'accepte que les applications signées par un certificat Samsung lié à lui. Le plus simple est l'outil gratuit **Apps2Samsung**, qui crée ce certificat avec votre compte Samsung, signe le `.wgt` et l'installe : passez le téléviseur en mode développeur (dans Applications, tapez 1 2 3 4 5 à la télécommande), indiquez l'adresse IP du PC, redémarrez le téléviseur, puis ouvrez le `.wgt` dans Apps2Samsung. Avec le kit Tizen Studio, le script [`tv/deploy-tv.ps1`](tv/) fait la même chose. C'est une prise en charge avancée, testée sur un Samsung UE55TU8005 (2020, Tizen 5.5).

## Utilisation

Sur l'appareil, **glissez depuis le bord gauche vers le centre** pour ouvrir le menu en verre dépoli. Touchez à côté ou la croix pour le refermer. L'épingle le garde ouvert : les touches à côté repartent alors vers Windows.

| Réglage | Effet |
|---|---|
| **Sortie son** | PC ou appareil. Sur l'appareil, le son du PC est coupé |
| **Clavier** | Ouvre le clavier à l'écran. Un clavier branché à l'appareil fonctionne aussi, raccourcis et touches F1 à F12 compris |
| **Étendu** | L'appareil prolonge le bureau |
| **Dupliquer** | L'appareil montre l'écran principal du PC |
| **Tablette seule / Téléphone seul** | L'écran du PC s'éteint. Il revient seul environ 15 s après une déconnexion |
| **Fréquence** | 60, 120 ou 144 Hz selon l'appareil |
| **Orientation** | Auto (suit l'appareil), Paysage ou Portrait, gardé d'une fois sur l'autre. Paysage par défaut sur un téléphone |
| **Tactile** | Se coupe pour dessiner au stylet sans que la paume clique |
| **Clavier auto** | Coupé par défaut. Activé, le clavier à l'écran s'ouvre quand vous touchez un champ où écrire dans Windows, et se referme quand vous en sortez |
| **Touche Windows, Afficher le bureau** | Raccourcis Windows |
| **Déconnecter** | Ferme l'application et retire le moniteur |

La touche Retour referme le menu ; deux appuis rapprochés ferment l'application.

- **Menu Démarrer :** l'icône 36Screenlink relance le service si besoin. Il démarre déjà avec Windows.
- **Quitter :** clic droit sur l'icône près de l'horloge, puis *Quitter*. L'application reste fermée jusqu'à l'icône du menu Démarrer ou au prochain démarrage de Windows.
- **Barre des tâches de l'appareil :** en mode Étendu, une fenêtre activée d'une touche sur l'appareil y vient, même si elle était sur l'écran principal. Elle y reste, jusqu'à ce que vous la déplaciez.
- **Envoyer une fenêtre sur un écran :** dans la barre des tâches de l'appareil, posez le doigt sur l'icône d'une application ouverte et glissez vers le haut. Un rectangle numéroté s'affiche pour chaque écran du PC : lâchez l'icône sur celui voulu. Si l'application a plusieurs fenêtres, touchez ensuite la miniature voulue. L'appui long sur l'icône ouvre toujours sa liste de raccourcis. Fonctionne aussi avec la barre de RustyFiles, quand elle remplace celle de Windows.
- **Clavier à l'écran :** quand il couvre le champ où vous écrivez, l'image de Windows remonte pour le garder visible, puis redescend à la fermeture du clavier.
- **Son depuis le PC :** clic droit sur l'icône près de l'horloge.
- **Clavier branché à l'appareil :** Android garde pour lui la touche Windows et Alt+Tab. Utilisez Ctrl+Échap pour le menu Démarrer, Alt+² (la touche sous Échap) pour Alt+Tab, ou la tuile Windows du menu.
- **Souris branchée à l'appareil :** déplacement, clic droit, clic du milieu et molettes arrivent dans Windows.
- **Veille :** tant que l'appareil est connecté, les écrans du PC ne se mettent pas en veille, sinon Windows cesserait de dessiner l'écran étendu. Le verrouillage automatique de session attend donc lui aussi la déconnexion.
- **Rotation :** l'écran Windows suit l'appareil, avec une coupure d'environ une seconde.
- **Résolution :** le mode le plus proche de l'appareil est choisi, jusqu'à 120 Hz. Sans mode identique, l'image a des bandes noires.
- **Déconnexion :** le moniteur disparaît après 10 à 15 s, et Windows récupère les fenêtres.
- **Batterie :** en flux, la tablette consomme plus que ce qu'un port USB ordinaire lui fournit, environ 6 % par heure mesurés. Pour une longue session, branchez l'appareil à un port USB-C PD ou à son chargeur.
- **Nouveau PC :** dans l'application, touchez *Nouvel appairage*, puis lancez 36Screenlink sur le PC. *Oublier ce PC* efface la clé d'appairage de l'appareil.

## Version portable

`36Screenlink-Portable.zip` se décompresse dans un dossier ou sur une clé USB, sans installation : lancez `36Screenlink.exe` et acceptez l'invite administrateur.

| | Installateur | Portable |
|---|---|---|
| Démarrage avec Windows | Oui | Non |
| Invite administrateur | À l'installation | À chaque lancement |
| Fenêtres administrateur, verrouillage, UAC | Oui ou en option | Non |
| Traces sur le PC | Retirées à la désinstallation | Pilote, retiré par *Retirer le pilote et quitter* |

Sans droits administrateur, l'écran étendu est impossible. N'utilisez pas le portable sur un PC où 36Screenlink est installé.

## Options de l'installateur

**Prise en charge USB :** télécharge Android Platform Tools chez Google. L'appareil doit avoir le débogage USB actif.

**Validation UAC et déverrouillage depuis l'appareil :** décoché par défaut. Avec cette option, toute personne tenant l'appareil, application ouverte, peut valider une invite UAC et agir sur le PC verrouillé. Protégez l'appareil par un code.

Avec cette option, l'appareil demande d'abord son code, son empreinte ou son visage : sans cette confirmation, le PC ignore toute saisie sur l'UAC ou l'écran verrouillé.

Sans cette option, l'écran de verrouillage et les invites UAC restent sur le PC.

## Désinstallation

Paramètres Windows > Applications > 36Screenlink > Désinstaller. Le pilote, le service, les certificats et les données sont retirés.

## Compilation

Prérequis : Visual Studio 2022 ou Build Tools avec C++, Windows SDK 10.0.26100, Android SDK, JDK 17 et Inno Setup 6. Une APK finale exige un `android/keystore.properties` à vous, jamais versionné, avec `storeFile`, `storePassword`, `keyAlias` et `keyPassword`.

```powershell
powershell -ExecutionPolicy Bypass -File windows/build-release.ps1 -Version 2.2.1
```

Le résultat se trouve dans `dist/release`.

## Sécurité

- Flux chiffré en AES-256-GCM, avec authentification mutuelle.
- La clé naît d'un échange ECDH, confirmé par un code des deux côtés. Elle n'est jamais transmise.
- Chaque session ajoute un ECDH éphémère : une clé volée plus tard ne déchiffre pas une session enregistrée.
- Des connexions muettes d'un autre appareil du réseau ne bloquent plus l'appareil Android, et un message malformé est ignoré.
- Elle est protégée par DPAPI sous Windows et Android Keystore sur l'appareil, dans un dossier réservé à SYSTEM et aux administrateurs.
- Le pilote est signé par un certificat créé sur votre PC, dont la clé privée est détruite aussitôt. Aucun certificat commun n'est distribué.
- Un appareil déjà appairé refuse un nouveau PC tant que vous ne touchez pas *Nouvel appairage*.

Le service fonctionne sous le compte SYSTEM. Un administrateur du PC peut lire la clé d'appairage, comme tout secret stocké sur la machine. Signalez les failles par un message privé plutôt que par un ticket public.

Ce qui est diffusé, et ce qui ne l'est pas : voir [CONFIDENTIALITE.md](CONFIDENTIALITE.md).

## Licence

Logiciel propriétaire, tous droits réservés : voir [LICENSE](LICENSE). Toute modification ou redistribution est interdite sans autorisation écrite de l'auteur. Les composants tiers gardent leurs licences, voir [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
