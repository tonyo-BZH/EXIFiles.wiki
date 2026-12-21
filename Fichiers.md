Cette page indique, pour chaque type de fichier, ce que **EXIFiles** sait **lire** et ce qu'il sait **modifier**.


## Tableau récapitulatif

| Type | Famille | Extensions | Métadonnées lues | Métadonnées modifiables |
|---|---|---|---|---|
|🖼️| **JPEG** | `.jpg`,<br> `.jpeg`,<br> `.jfif`,<br> `.jpe`| Image (marque, modèle, auteur, logiciel, orientation…), EXIF (dates, pose, ouverture, ISO, focale, objectif…), GPS (coordonnées, carte, parcours), interopérabilité, miniature intégrée, IPTC, XMP (tous les espaces de noms), profil ICC | **Oui** : voir [Champs modifiables des images](#champs-modifiables-des-images-jpeg-png-webp).<br>**Suppression seulement** : IPTC, XMP, commentaire JPEG, miniature, données constructeur, numéros de série |
|🖼️| **PNG** | `.png` | Image, EXIF, GPS, XMP, profil ICC, et l'onglet **Textes PNG** : Author, Description, Comment, Title, prompts d'images générées… (y compris les textes compressés) et date de modification `tIME` | **Oui** : les champs EXIF, plus les textes Author, Description, Copyright, Software et Creation Time quand ils existent déjà.<br>**Suppression** : tous les textes, XMP, date `tIME` |
|🖼️| **WebP** | `.webp` | Image, EXIF, GPS, XMP, profil ICC | **Oui** : les champs EXIF.<br>**Suppression** : XMP |
|🖼️| **TIFF** | `.tif`,<br> `.tiff` | Image, EXIF, GPS (et XMP, IPTC, ICC s'ils sont présents) | Non |
|🖼️| **HEIC,<br> HEIF,<br> AVIF** | `.heic`,<br> `.heif`,<br> `.avif` | EXIF, GPS | Non |
|🖼️| **GIF,<br> BMP** | `.gif`,<br> `.bmp` | Aucune : ces formats ne contiennent pas de bloc EXIF (onglet Général et miniature seulement) | Non |
|🎵| **MP3** | `.mp3` | Balises ID3 (titre, artiste, album, année, piste, genre, commentaire, paroles, pochette, frames) et informations techniques : version MPEG, couche, durée, fréquence, canaux, débit, VBR, encodeur | **Oui** : [champs audio](#champs-modifiables-des-fichiers-audio) et pochette (ID3v2 ; l'ID3v1 éventuel est mis à jour) |
|🎵| **M4A,<br> MP4 audio seul** | `.m4a`,<br> `.mp4` | Balises iTunes (titre, artiste, album, année, genre, piste, pochette…) et informations techniques : codec (AAC, ALAC…), durée, fréquence, canaux, débit | **Oui** : champs audio et pochette (sauf « Éditeur / label ») |
|🎵| **FLAC** | `.flac` | Tous les champs Vorbis, pochette et informations techniques (fréquence, canaux, profondeur, durée) | **Oui** : champs audio et pochette |
|🎵| **Ogg,<br> Opus** | `.ogg`,<br> `.oga`,<br> `.opus` | Tous les champs Vorbis, pochette intégrée et informations techniques | **Oui** (Ogg Vorbis et Opus) : champs audio et pochette |
|🎵| **WAV** | `.wav` | `LIST INFO` (titre, artiste, album, date, genre, commentaire, copyright, logiciel…), `bext`, ID3, iXML et informations techniques | **Oui** : champs audio et pochette (bloc `LIST INFO` et, si nécessaire, bloc ID3) |
|🎵| **AIFF** | `.aif`,<br> `.aiff` | Titre, auteur, copyright, annotation, ID3 et informations techniques | **Oui** : champs audio et pochette (blocs texte AIFF et, si nécessaire, bloc ID3) |
|🎵| **WMA** | `.wma` | Titre, auteur, copyright, description, champs étendus (album, genre, année, piste, compositeur…), pochette et informations techniques | **Oui** : champs audio et pochette (pochette de 64 Ko maximum, réduite automatiquement) |
|🎞️| **MP4,<br> MOV,<br> M4V,<br> 3GP** | `.mp4`,<br> `.mov`,<br> `.m4v`,<br> `.3gp`,<br> `.3g2` | Technique (codec, résolution, images par seconde, débit, rotation, pistes audio et texte, durée), **dates** (conteneur et date QuickTime avec fuseau), **position GPS** (Android `©xyz`, 3GP `loci`, QuickTime / iPhone ISO 6709) avec carte et parcours, **marque, modèle, logiciel**, titre, description, auteur, copyright, **chapitres** | **Oui** : [champs vidéo](#champs-modifiables-des-vidéos), avec Confidentialité (GPS, dates, appareil, auteur, description) et « Tout supprimer » |
|🎞️| **MKV,<br> WebM** | `.mkv`,<br> `.webm` | Technique (codecs, pistes vidéo, audio et sous-titres, durée), date et application d'écriture, balises (titre, auteur, commentaire…), chapitres, pièces jointes, position si une balise `location` existe | Non (lecture seule) |
|🎞️| **AVI** | `.avi` | Technique (codecs, résolution, images par seconde, pistes audio), titre, artiste, commentaire, date, logiciel (`INFO`, `IDIT`) | Non (lecture seule) |
|🎞️| **WMV** | `.wmv`,<br> `.asf` | Technique (codec vidéo et audio, résolution, durée), date de création, titre, auteur, copyright, description | Non (lecture seule) |
|📄| **Autres fichiers** | PDF, documents Office, texte… | Onglet Général seulement : nom, chemin, extension, type, taille, date de modification | Non |

## Règles de l'écriture

- Les modifications sont **toujours enregistrées dans une copie** nommée `nom_modif.ext` (par exemple `photo_modif.jpg`, `morceau_modif.mp3` ou `film_modif.mp4`). Le fichier d'origine n'est jamais modifié.
- Le **mode Édition** s'active avec l'interrupteur « Visualisation / Édition » en bas de page. Il s'applique aux photos JPEG, PNG et WebP, aux fichiers audio MP3, FLAC, Ogg, Opus, M4A, WAV, AIFF et WMA, et aux vidéos MP4, MOV, M4V et 3GP.
- Le **son** et l'**image** ne sont jamais recompressés : seules les métadonnées changent. L'enregistrement d'une copie de vidéo recopie le fichier, sans le charger entièrement en mémoire.
- La **modification en lot** ne concerne que les **photos**. Pour éviter des archives ZIP trop lourdes, le bouton « Modifier en lot » est **grisé dès que la liste contient un fichier audio ou vidéo** ; retirez-les de la liste pour l'utiliser.
- Pendant la modification en lot, l'**ajout de fichiers est impossible** (boutons « Fichiers » et « Dossier », zone de dépôt et démonstration sont grisés) : quittez d'abord ce mode.

## Se géolocaliser sur la carte

Dans l'onglet **GPS** du mode Édition (photos, vidéos, et modification en lot de photos), le bouton **🎯 Me géolocaliser** centre la carte sur votre position actuelle :

- le navigateur vous demande d'abord l'**autorisation** de vous localiser ;
- la carte se recentre et affiche un point bleu avec un cercle indiquant la **précision** de la mesure (« précision ± 35 m ») ;
- les champs latitude et longitude ne sont **pas** remplis automatiquement : ajustez le viseur si besoin, puis cliquez sur « Mettre ces coordonnées en métadonnées » ;
- si la précision est supérieure à 500 m (ordinateur sans GPS, position déduite de la connexion), un avertissement s'affiche.

La géolocalisation n'est autorisée par les navigateurs que sur une page sécurisée (adresse `https://` ou `localhost`). L'application n'envoie et n'enregistre jamais votre position ; en revanche, pour calculer une position à partir du Wi-Fi, le navigateur peut interroger le service de localisation de son éditeur (Google, Microsoft, Apple…).

## Champs modifiables des images (JPEG, PNG, WebP)

| Champ | Contenu |
|---|---|
| Description de l'image | texte libre |
| Auteur | texte libre |
| Copyright | texte libre |
| Logiciel | texte libre |
| Marque de l'appareil | texte libre |
| Modèle de l'appareil | texte libre |
| Date de prise de vue | date et heure |
| Date de numérisation | date et heure |
| Date de modification (EXIF) | date et heure |
| Temps de pose (s) | exemple : `1/250` |
| Ouverture (f/) | exemple : `2.8` |
| Sensibilité ISO | nombre |
| Focale (mm) | nombre |
| Objectif | texte libre |
| Latitude (degrés décimaux) | de -90 à 90 |
| Longitude (degrés décimaux) | de -180 à 180 |
| Altitude (m) | nombre |

Pour les PNG, les champs Auteur, Description, Copyright, Logiciel et Date de prise de vue sont aussi reportés dans les textes `Author`, `Description`, `Copyright`, `Software` et `Creation Time` lorsque ces textes existent déjà dans le fichier, afin d'éviter deux valeurs contradictoires.

## Champs modifiables des fichiers audio

| Champ | Contenu |
|---|---|
| Titre | texte libre |
| Artiste | texte libre |
| Album | texte libre |
| Artiste de l'album | texte libre |
| Date / année | exemples : `2024` ou `2024-05-12` |
| Piste | exemples : `3` ou `3/12` |
| Disque | exemples : `1` ou `1/2` |
| Genre | texte libre |
| Compositeur | texte libre |
| Commentaire | texte sur plusieurs lignes |
| Paroles | texte sur plusieurs lignes |
| Copyright | texte libre |
| Éditeur / label | texte libre (indisponible pour M4A et MP4) |
| BPM | nombre |
| **Pochette** | image JPEG ou PNG à choisir sur l'ordinateur (les autres images sont converties en JPEG), ou suppression |

- Un champ **vidé** est **supprimé** du fichier. Un champ **non modifié** est laissé tel quel, ainsi que toutes les balises que l'application ne propose pas de modifier.
- **Détails par format** :
  - **MP3** : la version d'ID3v2 du fichier (2.3 ou 2.4) est conservée ; un fichier sans balise reçoit une balise ID3v2.3.
  - **WAV et AIFF** : les champs que le format prévoit nativement (titre, artiste, album, date, piste, genre, commentaire, copyright pour le WAV ; titre, artiste, copyright, commentaire pour l'AIFF) sont écrits dans les blocs natifs ; les autres champs et la pochette sont écrits dans un bloc ID3 ajouté au fichier.
  - **Ogg** : seuls les fichiers Ogg Vorbis et Opus sont modifiables (pas Ogg FLAC ni Speex).
  - **WMA** : la pochette est limitée à 64 Ko par le format ; une image plus grosse est réduite automatiquement.

## Champs modifiables des vidéos

| Champ | Contenu |
|---|---|
| Titre | texte libre |
| Description / commentaire | texte libre |
| Auteur / artiste | texte libre |
| Copyright | texte libre |
| Logiciel | texte libre |
| Marque de l'appareil | texte libre |
| Modèle de l'appareil | texte libre |
| Date de création | exemple : `2026-07-15 09:25:01` (heure locale) |
| Latitude, longitude (degrés décimaux), altitude (m) | de -90 à 90, de -180 à 180, nombre |

- La **date de création** est écrite dans l'en-tête du fichier (film et pistes) et dans les balises de date déjà présentes (QuickTime avec fuseau horaire, `creation_time`). L'heure saisie est l'heure locale de votre ordinateur ; le fichier la mémorise en heure universelle.
- La **position GPS** est écrite dans toutes les formes déjà présentes dans le fichier (balise Android `©xyz`, boîte 3GP `loci`, clé QuickTime `ISO 6709`). Si le fichier n'en contient aucune, une balise `©xyz` est créée.
- Le bouton **Confidentialité** propose : position GPS, dates, appareil (marque, modèle, logiciel), auteur et copyright, titre et description. **Tout supprimer** retire en plus toutes les autres balises et les chapitres ; le son et l'image ne sont pas modifiés.
- Les **chapitres** sont conservés lors d'une modification (sauf avec « Tout supprimer ») mais ne sont pas éditables.

## Confidentialité et « Tout supprimer » pour les images

Pour les **images**, le bouton **Confidentialité** permet de supprimer par groupes les informations sensibles :

- position GPS (latitude, longitude, altitude, direction…) ;
- auteur, copyright et propriétaire de l'appareil ;
- description et commentaire ;
- appareil, objectif et logiciel (marque, modèle…) ;
- numéros de série (boîtier et objectif) ;
- dates et heures (prise de vue, numérisation, modification) ;
- miniature intégrée (elle peut contenir la photo d'origine) ;
- données propres au constructeur (MakerNote) ;
- bloc IPTC (légendes, mots-clés, signature…) ;
- bloc XMP (métadonnées Adobe et autres) ;
- commentaires et textes intégrés (commentaire JPEG, textes PNG, prompts…).

Le bouton **Tout supprimer** retire toutes les métadonnées qu'il est possible de retirer :

- **images** : l'image elle-même, son orientation et son profil de couleurs sont conservés ;
- **fichiers audio** : toutes les balises et la pochette sont supprimées ; le son n'est pas modifié ;
- **vidéos** : toutes les balises, la position, les dates et les chapitres sont supprimés ; l'image et le son ne sont pas modifiés.

Dans tous les cas, la suppression n'est appliquée qu'à la copie enregistrée.

## Informations affichées pour les fichiers audio et vidéo

Pour chaque fichier audio, le détail propose :

- **Technique** : format, codec, durée, fréquence d'échantillonnage, canaux, profondeur, débit, encodeur, types de balises présentes ;
- **Tags audio** : titre, artiste, album, artiste de l'album, date, piste, disque, genre, compositeur, commentaire, paroles, copyright… et la pochette ;
- **Tous les champs** : la liste brute des champs d'origine (pour FLAC, Ogg, Opus, WAV, AIFF et WMA).

Pour chaque fichier vidéo, le détail propose :

- **Technique** : format, durée, débit, et une ligne par piste (codec et profil, résolution, images par seconde, rotation, fréquence et canaux de l'audio, sous-titres) ;
- **Métadonnées** : titre, description, auteur, copyright, logiciel, marque et modèle de l'appareil, date ;
- **GPS** : coordonnées décimales, altitude et valeur d'origine, avec la **carte** ; les vidéos géolocalisées portent l'icône 🛰️ dans la liste et figurent dans le **parcours** ;
- **Chapitres** (MP4, MOV, MKV…) et **Tous les champs** (liste brute).

Dans la liste des fichiers, la colonne **Détails** affiche la durée, la fréquence et les canaux (audio) ou la durée et la résolution (vidéo). La **pochette** d'un fichier audio, ou la **première image** d'une vidéo, sert de miniature (si le navigateur sait lire cette vidéo).

La lecture des métadonnées ne dépend pas des formats que le navigateur sait jouer : un fichier WMA, AIFF, WMV ou une vidéo HEVC est lu même si le navigateur ne peut pas le lire ; seule sa miniature manquera.

## Remarques et limites

- **JPEG XL** (`.jxl`), **GIF** et **BMP** : pas de lecture des métadonnées (le GIF et le BMP n'ont pas de bloc EXIF).
- **Modification d'un JPEG** : certaines étiquettes EXIF rares ou propres au constructeur peuvent ne pas être conservées. La case « Données propres au constructeur » de la fenêtre Confidentialité permet de les retirer volontairement.
- **JFIF** : les fichiers `.jfif` sont lus et modifiés comme les JPEG ; l'en-tête JFIF est conservé en première position dans la copie.
- **WebP** : un WebP « simple » est converti au format étendu lorsqu'on lui ajoute des métadonnées (c'est une obligation du format) ; l'image n'est pas modifiée. Si le bloc EXIF d'un WebP dépasse 64 Ko, seuls l'EXIF et le GPS sont lus (le XMP et le profil ICC sont ignorés).
- **XMP** : les espaces de noms courants (dc, photoshop, xmp, xmpRights, lr, Iptc4xmpCore) portent des libellés en français ; les autres sont affichés sous la forme `espace:clé`.
- **Fichiers audio et vidéo** : les fichiers MP4 « fragmentés » (certains enregistrements en direct) ne sont pas modifiables ; les balises APE d'un MP3 ne sont pas touchées. Les vidéos MKV, WebM, AVI et WMV sont en **lecture seule**.
- **Télémétrie** : les données de position enregistrées image par image par certaines caméras (GoPro, DJI, caméras embarquées) ne sont pas lues.
- **Miniatures de vidéo** : elles dépendent des codecs du navigateur ; l'HEVC (H.265) des iPhone, par exemple, n'est pas lu par tous les navigateurs.
- **Navigateurs** : l'enregistrement dans le dossier de votre choix utilise les fenêtres d'enregistrement de Chrome et Edge ; les autres navigateurs téléchargent les copies. Chrome refuse certains dossiers système (Bureau, Documents, Téléchargements).
- **HEIC** : la lecture repose sur la bibliothèque de lecture EXIF ; elle n'a pas été vérifiée sur des fichiers réels.
