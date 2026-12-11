Cette page indique, pour chaque type de fichier, ce que **EXIFiles** sait **lire** et ce qu'il sait **modifier**.


## Tableau récapitulatif

| Type | Famille | Extensions | Métadonnées lues | Métadonnées modifiables |
|---|---|---|---|---|
|🖼️| **JPEG** | `.jpg`,<br> `.jpeg`,<br> (`.jfif` en lecture seule) | Image (marque, modèle, auteur, logiciel, orientation…), EXIF (dates, pose, ouverture, ISO, focale, objectif…), GPS (coordonnées, carte, parcours), interopérabilité, miniature intégrée, IPTC, XMP (tous les espaces de noms), profil ICC | **Oui** : voir [Champs modifiables](#champs-modifiables-jpeg-png-webp).<br>**Suppression seulement** : IPTC, XMP, commentaire JPEG, miniature, données constructeur, numéros de série |
|🖼️| **PNG** | `.png` | Image, EXIF, GPS, XMP, profil ICC, et l'onglet **Textes PNG** : Author, Description, Comment, Title, prompts d'images générées… (y compris les textes compressés) et date de modification `tIME` | **Oui** : les champs EXIF, plus les textes Author, Description, Copyright, Software et Creation Time quand ils existent déjà.<br>**Suppression** : tous les textes, XMP, date `tIME` |
|🖼️| **WebP** | `.webp` | Image, EXIF, GPS, XMP, profil ICC | **Oui** : les champs EXIF.<br>**Suppression** : XMP |
|🖼️| **TIFF** | `.tif`,<br> `.tiff` | Image, EXIF, GPS (et XMP, IPTC, ICC s'ils sont présents) | Non |
|🖼️| **HEIC,<br> HEIF,<br> AVIF** | `.heic`,<br> `.heif`,<br> `.avif` | EXIF, GPS | Non |
|🖼️| **GIF,<br> BMP** | `.gif`,<br> `.bmp` | Aucune : ces formats ne contiennent pas de bloc EXIF (onglet Général et miniature seulement) | Non |
|🎵| **MP3** | `.mp3` | Balises ID3 (titre, artiste, album, année, piste, genre, commentaire, paroles, pochette, frames) et informations techniques : version MPEG, couche, durée, fréquence, canaux, débit, VBR, encodeur | Non |
|🎵| **M4A,<br> MP4** | `.m4a`,<br> `.mp4` | Balises iTunes (titre, artiste, album, année, genre, piste, pochette…) et informations techniques : codec (AAC, ALAC…), durée, fréquence, canaux, débit ; pour une vidéo : codec et résolution | Non |
|🎵| **FLAC** | `.flac` | Tous les champs Vorbis, pochette et informations techniques (fréquence, canaux, profondeur, durée) | Non |
|🎵| **Ogg,<br> Opus** | `.ogg`,<br> `.oga`,<br> `.opus` | Tous les champs Vorbis, pochette intégrée et informations techniques | Non |
|🎵| **WAV** | `.wav` | `LIST INFO` (titre, artiste, album, date, genre, commentaire, copyright, logiciel…), `bext`, ID3, iXML et informations techniques | Non |
|🎵| **AIFF** | `.aif`,<br> `.aiff` | Titre, auteur, copyright, annotation, ID3 et informations techniques | Non |
|🎵| **WMA** | `.wma` | Titre, auteur, copyright, description, champs étendus (album, genre, année, piste, compositeur…), pochette et informations techniques | Non |
|📄| **Autres fichiers** | PDF, documents Office, texte, vidéos… | Onglet Général seulement : nom, chemin, extension, type, taille, date de modification (et durée ou résolution des vidéos lisibles par le navigateur) | Non |

## Règles de l'écriture

- Les modifications sont **toujours enregistrées dans une copie** nommée `nom_modif.ext` (par exemple `photo_modif.jpg`). Le fichier d'origine n'est jamais modifié.
- La **modification en lot** applique les mêmes changements à plusieurs fichiers ; les copies sont écrites dans un dossier choisi, ou réunies dans une archive ZIP selon le navigateur.
- Le **mode Édition** s'active avec l'interrupteur « Visualisation / Édition » en bas de page ; seuls les JPEG, PNG et WebP sont modifiables.

## Champs modifiables (JPEG, PNG, WebP)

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

## Confidentialité et « Tout supprimer »

Le bouton **Confidentialité** permet de supprimer par groupes les informations sensibles :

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

Le bouton **Tout supprimer** retire toutes les métadonnées qu'il est possible de retirer. L'image elle-même, son orientation et son profil de couleurs sont conservés. La suppression n'est appliquée qu'à la copie enregistrée.

## Informations affichées pour les fichiers audio

Pour chaque fichier audio, le détail propose :

- **Technique** : format, codec, durée, fréquence d'échantillonnage, canaux, profondeur, débit, encodeur, types de balises présentes ;
- **Tags audio** : titre, artiste, album, artiste de l'album, date, piste, disque, genre, compositeur, commentaire, paroles, copyright… et la pochette ;
- **Tous les champs** : la liste brute des champs d'origine (pour FLAC, Ogg, Opus, WAV, AIFF et WMA).

Dans la liste des fichiers, la colonne **Détails** affiche la durée, la fréquence et les canaux (ou la résolution pour une vidéo), et la **pochette** sert de miniature.

La lecture des métadonnées audio ne dépend pas des formats que le navigateur sait jouer : un fichier WMA ou AIFF est lu même si le navigateur ne peut pas le lire.

## Remarques et limites

- **Écriture audio** : pas encore prise en charge ; les fichiers audio sont en lecture seule.
- **JPEG XL** (`.jxl`), **GIF** et **BMP** : pas de lecture des métadonnées (le GIF et le BMP n'ont pas de bloc EXIF).
- **Modification d'un JPEG** : certaines étiquettes EXIF rares ou propres au constructeur peuvent ne pas être conservées. La case « Données propres au constructeur » de la fenêtre Confidentialité permet de les retirer volontairement.
- **WebP** : un WebP « simple » est converti au format étendu lorsqu'on lui ajoute des métadonnées (c'est une obligation du format) ; l'image n'est pas modifiée. Si le bloc EXIF d'un WebP dépasse 64 Ko, seuls l'EXIF et le GPS sont lus (le XMP et le profil ICC sont ignorés).
- **XMP** : les espaces de noms courants (dc, photoshop, xmp, xmpRights, lr, Iptc4xmpCore) portent des libellés en français ; les autres sont affichés sous la forme `espace:clé`.
- **Navigateurs** : l'enregistrement dans le dossier de votre choix utilise les fenêtres d'enregistrement de Chrome et Edge ; les autres navigateurs téléchargent les copies. Chrome refuse certains dossiers système (Bureau, Documents, Téléchargements) pour les lots.
- **HEIC** : la lecture repose sur la bibliothèque de lecture EXIF ; elle n'a pas été vérifiée sur des fichiers réels.
