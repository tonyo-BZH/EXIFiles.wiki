Cette appli HTML contient est un fichier qui intègre plusieurs scripts et bibliothèques pour éviter les dépendances externes, de façon à pouvoir fonctionner en local, même sans accès Internet.

* Les images et logos propres à EXIFiles sont **intégrés** au code HTML.

* la police de caractères "_OpenDyslexic_" _(version 0.91.12 du 19/06/2024)_ est **intégrée** au code HTML. Le site officiel permettant de voir les sources de cette police de caractère est ici : https://opendyslexic.org/

* La bibliothèque JS qui permet de lire les métadonnées des fichiers audios et vidéos des fichiers est **intégrée** au code HTML. Il s'agit de _jsmediatags.min.js_ _(en version 3.9.7)_ qui est la version minifiée de la bibliothèque JavaScript jsmediatags, conçue pour lire les métadonnées (ID3v1, ID3v2, MP4, FLAC) de fichiers audio directement dans le navigateur. le code source est ici : https://github.com/aadsm/jsmediatags

* La bibliothèque JS qui permet de lire les métadonnées des fichiers de types images est **intégrée** au code HTML. Il s'agit de _full.umd.js_ _(version 7.1.3 de EXIFR)_. le code source est ici : https://github.com/MikeKovarik/exifr , et en version compilée ici : https://cdn.jsdelivr.net/npm/exifr@7.1.3/dist/

* La librairie JS permettant de gérer l'affichage interactive des cartes directement dans la page web, et permettant de positionner les coordonnées GPS est **intégrée** au HTML. Il s'agit de "_Leaflet_" _(version 1.9.4+v1.d15112)_. Les sources de cette librairie sont ici : https://leafletjs.com


* La librairie JS permettant de gérer les modifications des EXIF de type .JPG est **intégrée** au HTML. Il s'agit de "_piexif.js_" _(version 1.0.4)_. Les sources de cette librairie sont ici : https://github.com/hMatoba/piexifjs
