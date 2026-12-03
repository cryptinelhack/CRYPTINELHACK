# 📑 Répertoire Exhaustif des Fonctionnalités — Cryptinelhack

Ce document recense **l'intégralité des fonctionnalités et technologies** implémentées dans l'application logicielle **Cryptinelhack** (Noyau Rust Tauri v2 + Interface React / TypeScript / Tailwind CSS).

---

## 🗂️ Sommaire

1. [Poste & Système (Monitoring & Mini Hub Bureau)](#1-poste--système-monitoring--mini-hub-bureau)
2. [Outils Furtifs & Fenêtres (PopClip, Frappe Furtive & Fenêtres Fantômes)](#2-outils-furtifs--fenêtres-popclip-frappe-furtive--fenêtres-fantômes)
3. [Organisation & Fichiers (Drop Cube & Explorateur Double-Panneau)](#3-organisation--fichiers-drop-cube--explorateur-double-panneau)
4. [Automatisation Visuelle (Studio Graphique, Flux, Déclencheurs & 75 Templates)](#4-automatisation-visuelle-studio-graphique-flux-déclencheurs--75-templates)
5. [Contrôle Mobile & Stream Deck Virtuel](#5-contrôle-mobile--stream-deck-virtuel)
6. [Suite Pro & Sécurité (Workspaces, Macros, Coffre AES-256 & Temps d'Écran)](#6-suite-pro--sécurité-workspaces-macros-coffre-aes-256--temps-décran)
7. [Spotlight & Command Palette Globale (Raycast-like)](#7-spotlight--command-palette-globale-raycast-like)
8. [Catalogue Complet des 40+ Actions Modulaires Disponibles](#8-catalogue-complet-des-40-actions-modulaires-disponibles)
9. [Catalogue Complet des 18 Déclencheurs Natifs (Triggers)](#9-catalogue-complet-des-18-déclencheurs-natifs-triggers)
10. [Sécurité, Verrouillage, Licences & Mises à Jour](#10-sécurité-verrouillage-licences--mises-à-jour)

---

## 1. Poste & Système (Monitoring & Mini Hub Bureau)

### 📊 Monitoring Système Pro (`dashboard`)
- **Télémétrie en temps réel noyau Rust** via `sysinfo`, Windows PDH et NVIDIA NVML.
- **CPU** : Utilisation globale et par cœur, fréquence, nombre de threads.
- **Mémoire RAM & Swap** : Utilisation en %, mémoire vive consommée et disponible, fichier d'échange.
- **GPU (Cartes graphiques dédiées & intégrées)** :
  - Détection NVIDIA native NVML ou repli PDH Windows.
  - VRAM allouée / totale, pourcentage d'utilisation, température GPU en direct.
- **Réseau** : Débits montants (Upload) et descendants (Download) en temps réel.
- **Disques & Partitions** : Espace libre / total, lecture/écriture.
- **Graphiques Sparklines (Fenêtre glissante 60 ticks)** : Historique fluide CPU, RAM et GPU.
- **Gestionnaire de Processus Intégré** :
  - Recherche instantanée par nom ou PID.
  - Tri rapide par consommation RAM ou CPU.
  - Terminaison de processus (`kill_process`) avec boîte de confirmation native in-app.
- **Temps d'écran intégré** : Panneau d'analyse de productivité par logiciel.

### 🎛️ Mini Hub Bureau Always-on-Top (`minihub`)
- **Barre flottante Always-on-Top** discrète sur le bureau Windows (`toggle_hud`).
- **Ancrage magnétique & Déplacement libre** : Déplacement à la souris avec magnétisme aux 4 coins et bords d'écran (`snap_hud_widget_position`).
- **Mode Fantôme / Click-Through** : La barre devient totalement transparente aux clics souris (idéal en jeu ou en visionnage vidéo sans être gêné).
- **Profils d'affichage personnalisés** :
  - Profils intégrés : *Travail*, *Dev*, *Gaming*, *Personnalisé*.
  - Création, sauvegarde et suppression de profils d'agencement.
- **Widgets et Modules intégrés en direct** :
  - **Jauges Télémétrie** : CPU, RAM, GPU.
  - **Ping Réseau en direct** (`get_hud_ping`) vers les serveurs DNS rapides.
  - **Horloge & Météo locale dynamique** (`get_hud_weather`).
  - **Contrôleur Média Universel (Now Playing)** : Affiche le titre et l'artiste en lecture (Spotify, navigateur, lecteur Windows) avec boutons Play/Pause/Suivant (`get_hud_now_playing`).
  - **Réglage du Volume et de la Luminosité** de l'écran en direct (`set_hud_volume`, `set_hud_brightness`).
  - **Mixeur Audio par Application** : Réglage du volume sonore indépendant pour chaque logiciel ouvert (`list_hud_app_audio`, `set_hud_app_audio`).
  - **Batterie des Périphériques Bluetooth** connectés (casques, manettes, souris) (`get_hud_bt_batteries`).
  - **Minuteur & Chronomètre de bureau** (`start_timer`, `list_active_timers`, `cancel_timer`).
  - **Lanceur d'actions rapides** : Déclenchement de flux ou d'apps en un clic depuis le HUD.

---

## 2. Outils Furtifs & Fenêtres (PopClip, Frappe Furtive & Fenêtres Fantômes)

### ✂️ PopClip Windows & Outils Furtifs (`popclip`)
- **Pilule d'actions contextuelles** apparaissant immédiatement à la sélection de texte à la souris.
- **Copie Furtive (`Espace + Flèche Gauche`)** : Capture furtive de la sélection sans polluer le presse-papier Windows.
- **Coller par Frappe Clavier Simulée (`Espace + Flèche Droite`)** : Simule la frappe humaine touche par touche via Win32 `SendInput` (déjoue les surveillances de presse-papier, examens en ligne ou contrôles stricts).
- **Entourage de Symboles & Préfixes personnalisés** :
  - Mode **Entourer la sélection** : guillemets `""`, parenthèses `()`, crochets `[]`, accolades `{}`, backticks `` ` ``, ou symboles customisés.
  - Mode **Début de chaque ligne** : applique un préfixe (ex: `//`, `#`, `> `) au début de chaque ligne sélectionnée.
- **Actions de Transformation de Texte** :
  - MAJUSCULES, minuscules, Casse de Titre (Title Case), camelCase, snake_case.
- **Traduction Instantanée** (`translate_popclip_text`) multi-langues.
- **Recherches Rapides en 1 clic** : Google, DuckDuckGo, YouTube, GitHub, StackOverflow, Dictionnaire/Définitions.
- **Formattage Markdown** : Gras `**`, Italique `*`, Barré `~~`, Bloc de code ```` ``` ````, Lien `[texte](url)`.
- **Détection Automatique de Contenu** : URLs, Adresses emails, Chemins de fichiers, Couleurs Hex, Nombres.

### 👻 Fenêtres Fantômes & Opacité Liquide (`ghost_window`)
- **Réglage Précis de l'Opacité** (10% à 100%) globale ou ciblée par fenêtre / exécutable.
- **Effet Verre Dépoli Liquide (DWM Backdrop Blur / Acrylic)** : Flou translucide d'arrière-plan natif Windows sans masquer totalement le contenu situé derrière.
- **Mode Fantôme / Click-Through Intégral** : La fenêtre devient transparente aux clics souris (on interagit directement avec ce qui se trouve en dessous).
- **Épinglage au Premier Plan (Always-on-Top)** dynamique.
- **Raccourci Clavier Global (`Ctrl + Shift + G`)** : Bascule instantanée de la fenêtre active sous le curseur en mode fantôme.
- **Gestionnaire et Liste des Fenêtres Ouvertes** : Filtrage, recherche, réglage individuel.
- **Persistance par Application** : Enregistrement automatique de la configuration visuelle (opacité + flou) pour qu'elle s'applique automatiquement à chaque réouverture du logiciel.

---

## 3. Organisation & Fichiers (Drop Cube & Explorateur Double-Panneau)

### 🧊 Drop Cube & Partage Invité Local (`dropcube`)
- **Zone de dépôt flottante (Drop Tray style Dropover)** pour regrouper temporairement des fichiers provenant de sources variées.
- **Activation par Secousse (Mouse Shake Activation)** : Secouer la souris tout en glissant un fichier fait apparaître le Drop Cube sous le curseur (`set_dropzone_shake_enabled`).
- **Étagères Multiples (Shelves)** : Organisation en plusieurs plateaux distincts (ex: *Photos*, *Documents clients*, *Projet X*).
- **Ancrage 4 Bords** : Rétractation automatique sur les bords de l'écran.
- **Partage Invité Local (Guest Share sans ZIP)** :
  - Serveur web local intégré créant un lien LAN et un **QR Code**.
  - Permet à un smartphone ou un autre ordinateur sur le même réseau de télécharger les fichiers en 1 scan sans connexion Internet ni passerelle Cloud.
- **Outil de Capture d'Écran & Snipping Intégré** (`start_dropzone_snipping`, `capture_dropzone_screenshot`).
- **Actions Instantanées par Lot** : Compression ZIP, copie des chemins complets, envoi par email, intégration au menu *Envoyer vers* de Windows.

### 📂 Explorateur & Analyseur de Disque (`explorer`)
- **Vue Double Panneau (Dual-Pane)** : Deux explorateurs côte à côte pour copier/déplacer rapidement par simple glisser-déposer ou raccourci.
- **Analyseur d'Espace Disque & Gros Fichiers** (`explorer_analyze_space`) : Cartographie visuelle et arborescence des dossiers les plus lourds saturant le stockage.
- **Détecteur de Fichiers Doublons SHA-256** (`explorer_find_duplicates`) : Comparaison par empreinte cryptographique réelle pour repérer les doublons exacts.
- **Recherche Multi-Disques Ultra-Rapide** (`explorer_fast_search`).
- **Module de Renommage par Lot Puissant** : Remplacement de texte, Regex, ajout de préfixes/suffixes, numérotation séquentielle automatique avec prévisualisation en temps réel avant exécution.
- **Gestion Complète des Archives `.zip`** : Compression multi-fichiers et extraction native.
- **Calculateur de Hash SHA-256 en 1 clic** avec bouton de vérification d'intégrité.
- **Actions Contextuelles Système** : Ouvrir dans PowerShell/CMD, Ouvrir avec, Copier le chemin absolu, Épingler aux favoris, Fenêtre de Propriétés native Windows 11.

---

## 4. Automatisation Visuelle (Studio Graphique, Flux, Déclencheurs & 75 Templates)

### 🎨 Studio Graphique par Nœuds (`canvas` / React Flow)
- **Éditeur de flux visuel** basé sur React Flow avec glisser-déposer de nœuds.
- **Types de Nœuds** : Nœuds Déclencheurs (Trigger), Nœuds d'Actions, Nœuds de Conditions Si/Sinon (`condition_branch`).
- **Routage Conditionnel Avancé** : Sorties conditionnelles multiples (`true` / `false` / `else`) pour créer des arbres logiques complexes.
- **Passage Dynamique de Variables** : Injection des sorties d'un nœud dans les paramètres des nœuds suivants.
- **Surveillance d'Exécution en Direct** : Animation des liaisons (edges), mise en surbrillance verte/rouge des nœuds réussis ou échoués, affichage des logs de sortie par nœud.
- **Validation & Sécurité** : Pop-ups natives d'avertissement en cas de modifications non enregistrées, détection d'erreurs de boucle.
- **Export / Import JSON** de flux complets.

### 📦 Bibliothèque de Flux & Exécuteur (`workflows`)
- Liste centralisée de vos automatisations avec statut d'activation, bouton de déclenchement manuel immédiat, duplication en un clic et édition.
- Historique d'exécution récent et console de logs.

### ⚡ 75 Templates Prêts à l'Emploi (`templates`)
- **30 Templates Git & DevOps** : Commits automatiques réguliers, synchronisation push/pull multi-dépôts, sauvegardes de bases de données, nettoyage de conteneurs Docker, alertes de build.
- **25 Templates Cybersécurité & Pro** : Chiffrement périodique de répertoires confidentiels, broyage sécurisé de fichiers temporaires, mode panique d'urgence, audit SSL de noms de domaine, scanner d'hôtes LAN.
- **20 Templates Quotidien, Médias & Gaming** : Organisation automatique des Téléchargements, conversion de fichiers via FFmpeg, contrôle de scènes OBS Studio, optimisation du PC au lancement d'un jeu, annonceur vocal text-to-speech.

---

## 5. Contrôle Mobile & Stream Deck Virtuel (`remote`)

- **Serveur Mobile Intégré (HTTP & WebSocket local)** + Option Bluetooth (`start_remote_server`, `start_bluetooth_remote`).
- **Appairage Instantané Sécurisé par QR Code** : Scan avec n'importe quel smartphone sur le réseau Wi-Fi local sans installation obligatoire.
- **Stream Deck Virtuel Tactile** :
  - Grille de touches personnalisables (icônes, libellés, couleurs, colonnes).
  - Déclenchement de flux, de macros, d'actions système ou de lancements d'applications d'une simple pression sur le téléphone.
- **Aperçu Vidéo en Direct de l'Écran du PC (Live Screen Mirror)** : Flux vidéo basse latence transmis sur le smartphone (`capture_live_screen_preview`).
- **Presse-Papiers Synchronisé Bidirectionnel** : Copier un texte sur le PC le rend immédiatement disponible sur le téléphone et inversement (`push_pc_clipboard_sync`).
- **Bloc-Notes Distant Synchronisé** : Prise de notes partagée en temps réel entre le mobile et le PC.
- **Lanceur d'Applications PC depuis le Smartphone**.
- **Distribution APK Android Officielle** : Dossier APK local et partage direct AirDrop/LAN intégrés.

---

## 6. Suite Pro & Sécurité (Workspaces, Macros, Coffre AES-256 & Temps d'Écran)

### 🪟 Gestionnaire de Workspaces de Fenêtres
- **Capture en direct de l'agencement du bureau** : Mémorise les positions, tailles, écrans et états (normal/maximisé) de toutes les fenêtres ouvertes (`capture_live_desktop_workspace`).
- **Restauration en 1 clic** : Réorganise instantanément toutes vos applications (ex: Workspace *Trading 3 écrans*, Workspace *Développement*, Workspace *Montage Vidéo*) (`restore_workspace`).

### ⏺️ Enregistreur & Lecteur de Macros Visuelles
- **Enregistrement en direct des actions utilisateur** : Capture les frappes clavier, raccourcis, mouvements de souris et clics avec leur timing exact (`start_macro_recording`).
- **Relecture automatisée** : Répétition à l'identique avec contrôle de vitesse (`play_macro`).

### 🔐 Coffre-Fort de Secrets Chiffré AES-256
- **Stockage de clés API, mots de passe et identifiants** chiffré localement avec AES-256-GCM.
- **Révélation sécurisée temporaire** et copie instantanée vers le presse-papier sans affichage en clair.
- **Catégorisation et recherche rapide**.

### ⏱️ Temps d'Écran & Statistiques d'Activité
- **Télémétrie locale d'utilisation** : Comptabilisation automatique du temps passé par application et par catégorie (Développement, Bureautique, Jeux, Multimédia).
- **Confidentialité totale** : Zéro transmission vers un serveur distant, historique stocké localement avec bouton de purge complète (`clear_activity_history`).

---

## 7. Spotlight & Command Palette Globale (Raycast-like)

- **Ouverture Globale Instantanée** par raccourci clavier (`Ctrl + K` par défaut, modifiable).
- **Recherche de Fichiers Indexée Ultra-Rapide** (`search_indexed_files`) : Recherche sur tous vos disques durs en quelques millisecondes.
- **Historique du Presse-Papiers Avancé** :
  - Historique complet des textes copiés.
  - Recherche, réutilisation en un clic, et épinglage de favoris persistants.
- **Gestionnaire de Snippets (Text Expander)** : Remplacement de mots-clés courts par des textes longs, signatures ou bouts de code.
- **Pipette de Couleur d'Écran (Screen Color Picker)** : Capture instantanée de la couleur HEX/RGB de n'importe quel pixel de l'écran (`pick_screen_color`).
- **OCR Windows Instantané (Reconnaissance de Texte)** : Extraction immédiate de texte depuis une image ou une zone d'écran via l'API WinRT OCR native (`run_windows_ocr`).
- **Commandes Rapides Système** :
  - Vider la corbeille, verrouiller la session, capturer l'écran, basculer le Mini Hub, ouvrir les logs, changer de thème.

---

## 8. Catalogue Complet des 40+ Actions Modulaires Disponibles

Toutes ces actions sont utilisables dans le **Studio Graphique**, les **Flux**, le **Stream Deck Mobile** et le **Spotlight** :

1. **Fichiers & Dossiers Avancés** :
   - `file_transfer` : Copier, déplacer ou renommer des fichiers/dossiers.
   - `create_folder` : Création récursive de répertoires.
   - `zip_archive` : Compression ZIP ou décompression d'archives.
   - `folder_clean` : Nettoyage automatique des fichiers plus vieux que X jours.
   - `remove_duplicates` : Suppression automatique des doublons par hachage.
   - `bulk_file_sort` : Tri automatique de fichiers par extension, date ou taille.
2. **Fenêtres, Apps & UI** :
   - `launch_app` : Lancement d'exécutables avec arguments.
   - `window_manager` : Maximiser, minimiser, fermer ou centrer une fenêtre.
   - `screenshot` : Capture d'écran complète ou zone sélectionnée.
   - `macro_input` : Simulation de frappe clavier ou de séquences de touches.
   - `input_dialog` : Boîte de dialogue demandant une saisie à l'utilisateur.
3. **Cybersécurité & Coffre** :
   - `file_encrypt` : Chiffrement / Déchiffrement AES-256 de fichiers.
   - `secure_shred` : Broyage sécurisé multi-passes (norme DoD 5220.22-M).
   - `password_gen` : Générateur de mots de passe cryptographiques ultra-forts.
   - `file_hash_verify` : Calcul et comparaison d'intégrité SHA-256 / MD5.
   - `privacy_panic` : Mode panique immédiat (ferme ou masque les fenêtres, coupe le son et verrouille).
4. **DevOps & SysAdmin** :
   - `ssh_exec` : Exécution de commandes à distance via SSH.
   - `docker_control` : Démarrer, arrêter, redémarrer des conteneurs Docker.
   - `port_killer` : Tue immédiatement le processus qui bloque un port TCP donné.
   - `db_backup` : Sauvegarde automatique de bases MySQL / PostgreSQL / SQLite.
5. **Réseau, Audit & Anti-Intrusion** :
   - `lan_scanner` : Scan de la plage d'adresses IP locale pour lister les appareils connectés.
   - `firewall_guard` : Création et gestion de règles du Pare-feu Windows.
   - `dns_switch` : Bascule instantanée de serveurs DNS (Cloudflare, Google, AdGuard, Quad9).
   - `exif_scrubber` : Suppression intégrale des métadonnées privées (GPS, appareil) des images.
   - `ssl_domain_audit` : Vérification de la validité et expiration d'un certificat SSL.
6. **Streaming, Créateurs & Médias** :
   - `obs_control` : Changement de scènes, début/fin d'enregistrement ou de streaming OBS.
   - `ffmpeg_studio` : Encodage, découpe, extraction audio et conversion vidéo.
   - `wallpaper_studio` : Changement automatique du fond d'écran Windows.
   - `voice_announcer` : Synthèse vocale Text-to-Speech (TTS) via la voix Windows.
7. **Gaming & Optimisation PC** :
   - `game_booster` : Priorisation CPU haute performance et libération de RAM StandbyList.
   - `temp_cleaner` : Nettoyage des dossiers temporaires Windows (%TEMP%, cache).
   - `power_plan` : Bascule entre les modes d'alimentation Windows (Économie, Équilibré, Performances Ultimes).
   - `startup_guard` : Analyse et gestion des programmes démarrant avec Windows.
8. **Business & Productivité** :
   - `sync_mirror` : Synchronisation miroir unidirectionnelle ou bidirectionnelle entre dossiers.
   - `project_scaffolder` : Création d'arborescence complète de nouveaux projets de code.
   - `time_tracker` : Enregistrement de sessions de travail chronométrées.
   - `invoice_report_pdf` : Génération de rapports et factures PDF.
9. **Maison Connectée & LAN** :
   - `wake_on_lan` : Réveil d'ordinateurs et serveurs distants par paquet magique WOL.
   - `smart_home_lan` : Envoi de commandes HTTP à des appareils domotiques (Home Assistant, Tasmota, Philips Hue).
10. **Web, API & Messagerie** :
    - `http_request` : Requêtes REST complètes (GET, POST, PUT, DELETE avec en-têtes et JSON).
    - `messenger_notify` : Notifications Discord Webhook, Telegram Bot ou Slack.
    - `send_email` : Envoi d'emails automatiques via serveur SMTP sécurisé.
    - `health_check` : Surveillance de la disponibilité (Ping/HTTP) de sites web ou APIs.
    - `download_file` : Téléchargement de fichiers distants avec reprise.
    - `web_scrape` : Extraction de données HTML par sélecteurs CSS.
11. **Documents & Bureautique** :
    - `image_processor` : Redimensionnement, conversion JPG/PNG/WebP, filigranes.
    - `pdf_tools` : Fusion de plusieurs PDF, extraction de pages, division.
    - `csv_append_query` : Lecture, filtrage et ajout de lignes dans des fichiers CSV.
    - `qr_generator` : Génération automatique d'images de QR Codes.
12. **Contrôle Windows Pro & Périphériques** :
    - `audio_device_switch` : Bascule instantanée du périphérique de sortie audio (Casque / Enceintes / Bluetooth).
    - `windows_service` : Démarrage, arrêt et redémarrage de services système Windows.
    - `display_control` : Extinction des écrans, verrouillage, mise en veille.
    - `open_urls` : Ouverture simultanée d'une liste d'URLs dans le navigateur par défaut.
    - `sftp_upload` : Transfert de fichiers sécurisé vers des serveurs SFTP distants.
13. **Git Complet** :
    - `git_operation` : Status, Add, Commit, Push, Pull, Checkout de branches, Stash, Tags.
14. **Workspaces & Macros** :
    - `restore_workspace` : Restaure un profil de disposition de fenêtres.
    - `play_macro` : Exécute une macro de clics et frappes enregistrée.

---

## 9. Catalogue Complet des 18 Déclencheurs Natifs (Triggers)

Tous ces déclencheurs fonctionnent de manière autonome en tâche de fond dans le runtime Rust :

1. **Planification par Intervalle** (`schedule_interval`) : Toutes les X secondes, minutes ou heures.
2. **Planification Quotidienne** (`schedule_daily`) : À heure fixe (HH:MM) les jours de la semaine choisis.
3. **Expression Cron** (`schedule_cron`) : Syntaxe Cron 5 ou 6 champs pour planifications complexes.
4. **Déclenchement Unique** (`schedule_once`) : Date et heure précises (One-shot).
5. **Surveillance de Dossier (File Watcher)** (`file_watcher`) : Détection immédiate d'ajout, modification ou suppression de fichiers avec filtre d'extensions et mode récursif.
6. **Raccourci Clavier Global** (`global_shortcut`) : Déclenchement par combinaison de touches depuis n'importe quelle application Windows.
7. **Inactivité Système (Idle)** (`system_idle`) : Déclenché lorsque l'utilisateur n'a touché ni à la souris ni au clavier pendant X secondes.
8. **Modification du Presse-Papiers** (`clipboard_change`) : Déclenché dès qu'un texte correspondant à un mot-clé ou format est copié.
9. **Surveillance de Processus** (`process_watcher`) : Déclenché au lancement ou à la fermeture d'un logiciel spécifique (ex: ouverture de Photoshop ou de Steam).
10. **Démarrage de l'Application** (`app_startup`) : Exécution automatique au lancement de Cryptinelhack (avec délai paramétrable).
11. **Seuil Matériel (CPU / RAM / Disque)** (`system_monitor`) : Déclenché si le processeur ou la RAM dépasse X % ou si l'espace disque passe sous un seuil critique.
12. **Niveau & État de Batterie** (`battery_level`) : Déclenché quand la batterie passe sous un seuil (ex: < 20%) ou lors du passage sur secteur/batterie.
13. **Détection Plein Écran / Jeu** (`window_fullscreen`) : Déclenché à l'entrée ou la sortie du mode plein écran (jeux vidéo, films).
14. **Périphérique USB** (`usb_device`) : Déclenché lors du branchement ou débranchement d'une clé USB ou périphérique externe.
15. **Serveur Webhook HTTP Entrant** (`webhook`) : Écoute sur un port TCP local dédié pour recevoir des déclenchements HTTP POST/GET externes (avec token secret optionnel).
16. **Surveillance de Port Réseau (Port Monitor)** (`port_monitor`) : Déclenché à l'ouverture ou la fermeture d'un port TCP local ou distant.
17. **Surveillance de Fichiers de Logs (Log Watcher)** (`log_watcher`) : Déclenché dès qu'un mot-clé d'erreur ou d'événement apparaît dans un fichier log en direct.
18. **Nouveau Commit Git** (`git_commit`) : Déclenché dès qu'un nouveau commit est enregistré dans un dépôt local spécifié.

---

## 10. Sécurité, Verrouillage, Licences & Mises à Jour

- **Verrouillage de l'Application (App Lock)** :
  - Protection de l'application par mot de passe sécurisé (`set_app_lock_password`).
  - Verrouillage automatique programmable après X minutes d'inactivité (`set_app_lock_auto_minutes`).
  - Verrouillage immédiat manuel (`lock_app_now`).
- **Démarrage Automatique avec Windows** :
  - Enregistrement dans le registre Windows `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` avec vérification de conformité (`set_autostart_enabled`).
- **Sauvegarde & Restauration Intégrale de Profil** :
  - Exportation / Importation d'un fichier JSON unique contenant tous les flux, déclencheurs, touches Stream Deck, favoris et paramètres.
- **Système de Licence Client & Console d'Administration** :
  - Authentification console admin sécurisée (`unlock_admin_console`).
  - Activation de licence client en ligne (`activate_client_license`) et soumission de requêtes de licence Cloud Firestore.
  - Génération, vérification et révocation de clés de licence machines (`generate_client_license_key`).
- **Mises à Jour Automatiques OTA (Over-The-Air)** :
  - Vérification des nouvelles versions hébergées (`check_app_updates`).
  - Téléchargement et installation automatisée des binaires de mise à jour avec vérification d'empreinte SHA-256 (`download_and_install_app_update`).
