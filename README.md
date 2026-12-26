# KnowledgeChain

**Version 3.** `knowledgechain.html` est une application autonome en un seul fichier HTML (français, pensée mobile d'abord, thème sombre) : un journal de connaissance local avec un vrai chaînage SHA-256. Elle est accompagnée de `verifier.html`, un vérificateur externe autonome qui relit un export JSON sans l'application. Cette version remplace la v2 sans changer le nom du fichier ni la clé de stockage.

## À savoir d'abord

- **100 % local** : aucune donnée ne quitte l'appareil. Pas de compte, pas de serveur, aucune requête réseau.
- **Une seule personne** : les boutons Valider et Rejeter enregistrent vos propres clics. Ce n'est ni une blockchain, ni un consensus décentralisé.
- **Règles** : 3 validations → Vérifié ; 1 rejet → En révision. Une révision crée une nouvelle contribution qui cible l'ancienne, conservée et marquée comme remplacée.
- **Rectification** : une contribution ne se modifie jamais sur place. « Rectifier » ajoute un nouveau bloc qui référence l'ancien (`rectifies`) ; l'ancien reste dans la chaîne et passe en statut « Rectifiée ». Ses votes sont clos.
- **Compteurs honnêtes** : ils partent de 0 et sont calculés à partir des blocs réellement enregistrés ; quand une recherche ou un filtre est actif, ils reflètent le résultat filtré et la portée (« sur N contributions archivées ») est affichée.
- **Compatibilité** : les blocs créés avec la v1 restent vérifiables et ne sont pas réécrits (voir plus bas).

## Ouvrir sur le téléphone

1. Copier `knowledgechain.html` sur le téléphone (par exemple dans Téléchargements).
2. Ouvrir le fichier avec Chrome.
3. Éviter les aperçus intégrés (Gmail, Drive, gestionnaire de fichiers) : le stockage local ou Web Crypto peut y être bloqué. Si c'est le cas, un bandeau dans l'application le signale.

Les données restent dans le stockage local de Chrome (clé `knowledgechain.v1`, conservée telle quelle pour ne pas perdre les données existantes). Effacer les données du navigateur ou désinstaller Chrome les supprime : exporter régulièrement.

## Nouveautés de la version 3

### 1. Rectification sans casser la chaîne

Un bloc déjà enregistré n'est jamais réécrit (son hash et tous les `prevHash` suivants changeraient). Pour corriger une contribution :

- bouton **Rectifier** sur la carte (ou dans Détails) → formulaire pré-rempli (titre, domaine, contenu, tags, case expert), bandeau « Rectification de la contribution #N » ;
- à l'envoi, un **nouveau bloc** est ajouté avec le champ `rectifies: N` (numéro d'entrée de la contribution rectifiée), couvert par le hash canonique v2 ;
- l'ancienne contribution reste visible dans le flux et dans la chaîne : badge **« Rectifiée · #N »** (N = nouvelle entrée), ligne « Rectifie #N » sur la nouvelle, lien dans la fiche Détails et dans les exports JSON et Markdown ;
- les votes sont clos : une contribution rectifiée n'accepte plus ni validation, ni rejet, ni révision, ni seconde rectification.

**Choix documentés.** La rectification d'une contribution « En attente » ou « Vérifiée » est permise. Rectifier une rectification est autorisé (chaîne de corrections #1 ← #7 ← #10). En revanche, on ne peut pas rectifier une contribution « En révision » (il faut d'abord la réviser), ni réviser une contribution rectifiée, ni combiner `revisionOf` et `rectifies` dans un même bloc. Les blocs hérités v1 n'admettent pas `rectifies` (champ réservé aux blocs `hashVersion: 2`) : la règle v1 de hachage reste intacte. **Pas d'ajout de tag après coup** : ce serait une modification sur place ; on rectifie l'entrée avec ses tags corrigés. Le statut « Rectifiée » est dérivé des blocs présents (`replacedBy`), jamais stocké à part.

### 2. Recherche et tags

- **Champ de recherche** (`#searchInput`) : porte sur le **titre, le contenu et les tags**, insensible à la casse et aux accents (repli `é→e`, etc.), multi-mots (tous les mots doivent être présents). Le libellé de domaine n'est pas inclus : le filtre de domaine existe séparément.
- **Filtres** : par domaine, par tag (liste déroulante des tags présents + clic sur un tag d'une carte) et par statut (**Vérifié / En révision / Rectifié** — l'option « En attente » couvre les contributions non vérifiées en attente).
- **Compteurs filtrés** : quand un critère est actif, les cartes de statistiques affichent le résultat réel filtré, avec la portée « sur N contributions archivées » et des libellés adaptés (« Savoirs trouvés », « Vérifiés dans les résultats »). Un état vide explicite propose d'effacer les filtres.

### 3. Vérificateur externe `verifier.html`

`verifier.html` est un fichier HTML autonome, hors ligne, sans dépendance ni requête réseau. Il prend un export JSON (fichier choisi ou JSON collé) et **recalcule toute la chaîne sans l'application** :

- SHA-256 implémenté en **JavaScript pur** (donc indépendant de Web Crypto, qui n'est pas garanti en `file://` sur certains navigateurs) ;
- JSON canonique (clés triées récursivement, compact) pour les blocs `hashVersion: 2` ; règle héritée v1 (ordre de champs fixe) pour les blocs sans `hashVersion` ou `hashVersion: 1` ;
- contrôle des numéros `seq`, des `prevHash` et des hashes recalculés, bloc par bloc ;
- verdict **« Chaîne valide »** (nombre de blocs, d'entrées, de votes, répartition canonique v2 / hérité v1, dernier hash) ou **« Chaîne invalide »** avec la **première entrée corrompue** : position, numéro de bloc, type, raison et code d'anomalie (`hash`, `link`, `seq`, `format`, `version`, `json`…).
- Il vérifie la chaîne (hashes et liens) mais ne rejoue pas les règles de statut (votes, révisions, rectifications) : pour cela, l'écran Intégrité de l'application contrôle le fichier avant import.
- Le HTML se suffit à lui-même : le CSS, le noyau et l'interface sont embarqués. Ouvert en local, il fonctionne sans connexion.

### 4. Compatibilité et format

- Le format d'export courant passe à `version: 3`. Les blocs restent inchangés au format v2 (`hashVersion: 2`, JSON canonique) ou v1 hérité ; les exports v1 et v2 restent importables et vérifiables.
- La clé de stockage locale `knowledgechain.v1` est conservée : les données existantes ne sont pas perdues.

## Nouveautés de la version 2

### 1. JSON canonique avant hachage

Chaque nouvelle contribution et chaque nouveau vote sont hachés en SHA-256 sur un **JSON canonique** du bloc :

- clés triées **récursivement** (ordre des unités UTF-16, donc indépendant de l'ordre d'insertion et de la locale) ;
- tableaux dans leur ordre d'origine ;
- format **compact**, sans espace ni retour à la ligne ;
- nombres finis uniquement ; `null`, booléens et chaînes encodés en JSON standard ;
- le bloc haché contient tous ses champs **sauf `hash`**, et inclut `hashVersion: 2` ; le `prevHash` fait donc partie de l'empreinte.

Conséquence : le même contenu donne toujours exactement la même chaîne à hacher, quel que soit l'ordre des clés dans le fichier JSON. La vérification recalcule chaque hash avec cette règle canonique pour les blocs `hashVersion: 2`.

### 2. Compatibilité avec les chaînes v1 (décision documentée)

Un bloc v1 a été haché avec l'**ancienne règle** : ordre de champs fixe, sans `hashVersion`. Le changer de règle changerait son hash et casserait tous les `prevHash` suivants. La v2 ne le fait donc jamais silencieusement. La règle est appliquée **bloc par bloc**, avec un marqueur lisible :

| Marqueur du bloc | Règle de recalcul | Affichage |
|---|---|---|
| `hashVersion: 2` | JSON canonique v2 (clés triées, compact, `hashVersion` inclus) | « JSON canonique v2 » |
| `hashVersion: 1` ou champ absent | ancienne règle v1 (ordre de champs fixe, sans `hashVersion`) | « hérité v1 » |
| toute autre valeur | refus | erreur « format de hachage inconnu » |

- **Chaînes mixtes autorisées** : une chaîne v1 peut recevoir de nouveaux blocs v2 (et des votes v2) ; chaque bloc est vérifié selon sa propre règle. C'est le cas après import d'une sauvegarde v1.
- **Export** : le format courant est `version: 2`, avec `exportedAt`, le profil et les blocs. Les blocs hérités v1 sont exportés tels quels (sans `hashVersion`), leur hash d'origine conservé.
- **Import** : les sauvegardes `version: 1` et `version: 2` sont acceptées. Une sauvegarde v1 est promue en `version: 2` en mémoire, mais ses blocs gardent leurs champs et leur hash v1. Une sauvegarde `version: 1` qui déclare un `hashVersion` est refusée (fichier incohérent), et un `hashVersion` inconnu est refusé.
- **Signalement partout** : carte du flux (« hérité v1 »), détail de la contribution (ancienne règle expliquée), écran Intégrité (nombre de blocs v2 et de blocs hérités), export Markdown (« hérité v1 (conservé tel quel) ») et résultat de vérification d'un fichier importé.
- **Ce qu'on ne peut pas faire** : recalculer un bloc v1 en canonique sans modifier son hash. La migration vers le canonique se fait uniquement par les nouveaux blocs ; les anciens restent vérifiables avec leur règle d'origine. Aucune chaîne existante n'est cassée ou convertie en silence.

### 3. Écran de vérification d'intégrité

L'onglet **Intégrité** recalcule toute la chaîne (hashes et liens `prevHash`) et affiche un verdict explicite :

- **Chaîne valide** : nombre de blocs vérifiés, détail entrées/votes, répartition des formats (v2 / hérités v1), dernier hash, date de la dernière vérification.
- **Chaîne invalide** : **première entrée corrompue** indiquée avec son numéro de bloc, son type (contribution ou vote), la raison et un code d'anomalie (hash, lien précédent, numéro, structure, etc.). Les blocs suivants ne sont pas déclarés valides par-dessus l'erreur.
- Le verdict est aussi visible dans la pastille de l'en-tête (« Chaîne valide » / « Chaîne invalide ») et par le bouton « Vérifier maintenant ».

**Vérifier un fichier JSON avant de l'accepter** : dans Intégrité, la zone d'import de sauvegarde contrôle le fichier JSON choisi avant toute modification.

1. Le fichier est analysé, sa chaîne est entièrement recalculée et un résultat détaillé s'affiche (valide ou invalide, nombre de blocs, dont blocs hérités v1, date d'export, première entrée corrompue le cas échéant).
2. Si le fichier est **valide**, le bouton « Importer cette sauvegarde vérifiée » apparaît ; rien n'est remplacé avant votre clic.
3. Si le fichier est **invalide**, le bouton reste masqué, les données locales ne sont pas touchées et aucune chaîne cassée n'est importée.

L'import direct ordinaire (bouton Importer de la sauvegarde) vérifie lui aussi la chaîne complète, refuse un fichier invalide et demande confirmation avant de remplacer les données locales.

### 4. Export Markdown

- **Carnet complet** : bouton « Exporter le carnet (.md) » dans Intégrité → fichier `knowledgechain-carnet-<horodatage>.md` téléchargé. En-tête avec date d'export, profil local, comptes (contributions vérifiées / en attente / en révision), nombre de blocs chaînés et dernier hash de la chaîne ; puis les contributions par **ordre chronologique** (numéro croissant). Chaque entrée contient : titre, statut (Vérifié, En attente X/3, En révision et remplacement par #N), date française et ISO, domaine, tags, déclaration de connaissances, révision de #N, motif du rejet s'il y a lieu, format du hash, hash SHA-256 complet, ligne `Bloc : #N · prevHash`, puis le contenu.
- **Une seule entrée** : dans Détails d'une contribution, action « Markdown » → fichier `knowledgechain-contribution-<N>-<horodatage>.md`.
- **Aperçu / copie** : bouton « Afficher / copier le Markdown » (aperçu et copie dans le presse-papiers, avec repli si la copie automatique est indisponible).
- Le Markdown est lisible et imprimable, mais **il n'est pas signé** : il ne remplace pas l'export JSON pour vérifier la chaîne dans l'application.

## Utilisation

- **Contribuer** : titre (120 caractères max), domaine, contenu (30 000 max), jusqu'à 12 tags de 30 caractères, case « expert » optionnelle. Chaque contribution est un bloc v2.
- **Flux** : recherche (titre, contenu, tags), filtres par domaine, tag et statut, détail d'une contribution, Valider, Rejeter avec motif, Réviser, Rectifier.
- **Intégrité** : vérification complète, vérification d'un fichier JSON avant import, export Markdown du carnet, aperçu/copie Markdown, export/import JSON, effacement, et mode d'emploi du vérificateur externe `verifier.html` à fournir à côté.
- **Exporter / Importer (JSON)** : l'export contient le format `knowledgechain`, la version 3, la date d'export, le profil local et tous les blocs avec leurs hashes (`knowledgechain-export-<horodatage>.json`). L'import accepte v1, v2 et v3, vérifie toute la chaîne avant de remplacer les données locales.
- **Vérifier hors application** : ouvrir `verifier.html` (dans le même dossier ou ailleurs), choisir l'export JSON ou coller son contenu, puis « Vérifier la chaîne ».
- **Effacer** : supprime les blocs et le profil de ce navigateur, sans toucher aux fichiers JSON ou Markdown déjà exportés.

## Chaînage et limites

Chaque contribution et chaque vote sont des blocs séparés avec un numéro croissant (`seq`), le hash du bloc précédent (`prevHash`) et un hash SHA-256 calculé sur la forme canonique JSON du bloc (v2) ou sur l'ancienne forme fixe (blocs hérités v1). Le premier bloc pointe vers 64 zéros.

- **Garanti** : toute modification d'un bloc enregistré sans recalcul des blocs suivants est détectée et signalée, avec la première entrée fautive. Toute modification d'un champ d'un bloc v2 sans recalcul de son hash canonique est détectée.
- **Non garanti** : aucune signature ni identité vérifiée (le profil est un identifiant aléatoire) ; une **réécriture complète** de toute la chaîne avec recalcul de tous les hashes, ou la suppression des derniers blocs, n'est pas détectable sans ancrage externe. Le Markdown exporté ne prouve pas l'intégrité à lui seul.
- Il n'y a ni service worker ni PWA installable : le fichier fonctionne sans connexion parce qu'il est ouvert localement, pas via un cache hors-ligne.

## Vérifié / non vérifié (v3)

Testé automatiquement en Chromium de bureau (mode sans tête, `file://`, 360×740 et 320×640) : noyau (canonicalisation, chaînage, rectification, règles de vote, recherche/filtres, exports JSON et Markdown), parcours d'interface (ajout, 3 validations → Vérifié, rejet → En révision, rectification, recherche, filtres et compteurs, persistance après rechargement, import v1 → chaîne mixte), vérificateur externe sur exports v3/v1/mixte valides et altérés, zéro requête réseau, zéro erreur JS, pas de débordement horizontal.

**Reste à confirmer sur le TECNO (Android 11, Chrome)** : ouverture réelle en `file://`, disponibilité de Web Crypto, téléchargements des exports JSON/Markdown, sélecteur de fichier pour l'import et le vérificateur, copie dans le presse-papiers, rendu visuel et confort tactile réels.

## Licence

Aucun fichier LICENSE n'est joint : la licence du projet KnowledgeChain n'est pas encore décidée.

## Crédits et licences

### disclosure-ledger — licence MIT

Idées reprises pour la v2 (et conservées en v3) : le **JSON canonique avant hachage** (sérialisation déterministe) et la vérification d'intégrité de type registre. Aucun code source de disclosure-ledger n'a été copié textuellement dans `knowledgechain.html` ; l'implémentation (canonicalisation, chaînage, interface) a été écrite pour KnowledgeChain. Le crédit figure aussi dans un commentaire en tête de `knowledgechain.html`.

Source : [HanawaBanana/disclosure-ledger](https://github.com/HanawaBanana/disclosure-ledger), licence MIT.

```text
MIT License

Copyright (c) 2026 Disclosure Ledger contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### memoroid — aucune licence déclarée

Le dépôt [SBogorad/memoroid](https://github.com/SBogorad/memoroid) ne contient pas de licence. **Aucun code n'en a été repris.** Seuls des principes généraux d'interface ont inspiré la v2 : repli de téléchargement sur mobile, recherche et logique de sommaire. Ils ont été réimplémentés de façon autonome, sans copier de structure de code.

## Vérifications effectuées

Toutes les vérifications ci-dessous portent sur la version 2 buildée (`knowledgechain.html` avec le shim de prévisualisation Today, sans ressource externe).

- **Noyau (Node, 44 vérifications réussies, 0 échec)** : canonicalisation déterministe (ordre des clés, tableaux, compacts, valeurs non finies rejetées), stabilité du hash face à l'ordre des clés, chaînage `prevHash`/`seq`, détection d'altération (contenu, vote, hash, lien, numéro, `hashVersion` invalide), compatibilité v1 (import legacy, chaîne mixte, ajout v2 après blocs v1, altération legacy et v2), refus de `version: 3` et de `version: 1` avec `hashVersion`, aller-retour export/import v2, export Markdown (en-tête, ordre chronologique, statuts, tags vides, motif de rejet, révision de #N, hash + `prevHash`, format v2/hérité, export d'une seule entrée, déterminisme, date `exportedAt`).
- **Interface (Chromium 156 headless piloté en CDP, 137 vérifications réussies, 0 échec)** : viewport mobile **360×740** puis **320×640**. Parcours complet : création d'une entrée par le formulaire, 3 validations → Vérifié, création d'une 2e entrée, rejet avec motif → En révision, révision → nouvelle entrée → 3 validations → Vérifié, compteurs et chaîlage recalculés. Écran Intégrité : verdict « Chaîne valide » avec 10 blocs (3 entrées, 7 votes), formats détaillés, bouton Vérifier; corruption réelle du stockage local (contenu d'une entrée puis vote) → « Chaîne invalide », première entrée corrompue (#1 contribution, puis #3 vote), raison et code affichés. Export Markdown du carnet (fichier `.md` réellement téléchargé, ordre, statuts, hashes, contenus) et d'une seule entrée depuis Détails ; aperçu et copie (toast « Markdown copié »). Export JSON v2 puis import : fichier altéré refusé avant remplacement, sauvegarde v1 vérifiée puis importée (6 blocs hérités v1, chaîne valide, signalée « hérité v1 »), persistance après rechargement, import direct d'un export v2 valide, réinitialisation complète. **Zéro requête réseau externe** (seul le fichier HTML local est chargé), **zéro erreur JavaScript** ou exception, **aucun débordement horizontal** aux deux largeurs et boutons/onglets de taille tactile suffisante. Les seuils mesurés étaient : aucun débordement horizontal, onglets dans l'écran et boutons/onglets d'au moins 36 px de hauteur. Des captures 360×740 et 320×640 ont été enregistrées pour le contrôle de mise en page (mesures DOM, sans revue visuelle humaine sur appareil).
- **Fichier** : HTML complet (doctype et `</html>`), un seul `<script>` inline, aucun `http(s)://`, aucun `<script src>`, `<link href>`, `fetch`, `XMLHttpRequest`, `WebSocket`, `<img>` ni `@import`.
- **Pas encore testé sur le TECNO LC7 lui-même (Android 11)** : ouverture depuis Téléchargements dans Chrome Android, disponibilité de Web Crypto et du stockage local en `file://`, téléchargement réel des fichiers `.md` et `.json` dans le dossier Téléchargements, sélecteur de fichier pour l'import, comportement du presse-papiers en repli, rendu visuel effectif sur l'écran du téléphone. À confirmer sur l'appareil.
