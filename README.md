# 📑 Répertoire Exhaustif des Fonctionnalités — Cryptinel Studio (`v0.5.4`)

Ce document recense **l'intégralité des fonctionnalités et technologies** implémentées dans l'application logicielle **Cryptinel Studio** *(anciennement Cryptinelhack)* (Noyau Rust Tauri v2 + Interface React / TypeScript / Tailwind CSS).

---

## 🗂️ Sommaire

1. [Poste & Système (Monitoring, Mini Hub, Multi-Écrans DDC/CI, Caféine, Nettoyeur Pro, Port Killer, Lanceur & Window Snap)](#1-poste--système-monitoring-mini-hub-multi-écrans-ddcci-caféine-nettoyeur-pro-port-killer-lanceur--window-snap)
2. [Outils Furtifs, IA, Curseur & Fenêtres (PopClip IA, Notes Rapides, Frappe Furtive, Fenêtres Fantômes & Cursor Studio)](#2-outils-furtifs-ia-curseur--fenêtres-popclip-ia-notes-rapides-frappe-furtive-fenêtres-fantômes--cursor-studio)
3. [Organisation, Fichiers, Studio PDF Pro (46 Outils) & Studio Média Hors-Ligne (Drop Cube, Notes, Explorateur, Studio PDF & Studio Média)](#3-organisation-fichiers-studio-pdf-pro-46-outils--studio-média-hors-ligne-drop-cube-notes-explorateur-studio-pdf--studio-média)
4. [Automatisation Visuelle (Studio Graphique, Flux, Déclencheurs, Logs & 200 Templates)](#4-automatisation-visuelle-studio-graphique-flux-déclencheurs-logs--200-templates)
5. [Contrôle Mobile, Gaming HUD, Stream Deck, Manette Xbox & Compagnon Android v2.7](#5-contrôle-mobile-gaming-hud-stream-deck-manette-xbox--compagnon-android-v27)
6. [Audio & Multimédia PC ↔ Mobile (Mixeur WASAPI, Audio PC → Phone, Micro Sans Fil & Soundboard)](#6-audio--multimédia-pc--mobile-mixeur-wasapi-audio-pc--phone-micro-sans-fil--soundboard)
7. [Réseau, P2P & Sécurité Avancée (Connexion Multi-PC & Appels WebRTC, Trafic par App, 2FA TOTP, Deep Work, Scanner Wi-Fi & Pare-feu Apps)](#7-réseau-p2p--sécurité-avancée-connexion-multi-pc--appels-webrtc-trafic-par-app-2fa-totp-deep-work-scanner-wi-fi--pare-feu-apps)
8. [Suite Pro, DevTools, Client SQL & Administration (Raccourcis Texte & Formulaires, Boîte Dev/Bases/Morse & API, Client SQL Live, Hosts/Env, Workspaces, Macros, Coffres AES-256, Sentinelle, Win+L, IA, Git Local & Raccourcis)](#8-suite-pro-devtools-client-sql--administration-raccourcis-texte--formulaires-boîte-devbasesmorse--api-client-sql-live-hostsenv-workspaces-macros-coffres-aes-256-sentinelle-winl-ia-git-local--raccourcis)
9. [Spotlight, Onglet Réglages Dédié & Actions IA (Raycast-like)](#9-spotlight-onglet-réglages-dédié--actions-ia-raycast-like)
10. [Catalogue Complet des 97+ Actions Modulaires Disponibles](#10-catalogue-complet-des-97-actions-modulaires-disponibles)
11. [Catalogue Complet des 24 Déclencheurs Natifs (Triggers)](#11-catalogue-complet-des-24-déclencheurs-natifs-triggers)
12. [Design Pro, Sécurité, Verrouillage, Licences & Mises à Jour Silencieuses](#12-design-pro-sécurité-verrouillage-licences--mises-à-jour-silencieuses)

---

## 1. Poste & Système (Monitoring, Mini Hub, Multi-Écrans DDC/CI, Caféine, Nettoyeur Pro, Port Killer, Lanceur & Window Snap)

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
  - Profils intégrés : *Travail & Dev*, *Notch Mac*, *Gaming Overlay*, *Minimal Zen*, *Streaming & Réunion*.
  - Création, sauvegarde et suppression de profils d'agencement.
- **Notch Mac Autonome (sans Drop Cube)** :
  - Forme dédiée `Notch Mac` (profil natif 1 clic + bouton `+ Ajouter un Notch Mac`) ancrée au bord supérieur centré (`y = 0`), totalement indépendante de Drop Cube.
  - Affichage compact personnalisable en mode replié (*Horloge*, *Date*, *CPU / RAM*, *Musique Live*, *Météo*, *Batterie*, *Focus / Caféine*, *1er module* ou *Texte personnalisé*).
  - Largeur (`120–480 px`) et hauteur (`14–52 px`) réglables + présets (*Fin*, *MacBook*, *Large*), ouverture automatique au survol ou au clic pour déployer tous les modules Mini Hub, repli automatique à la sortie du curseur, suivi en direct des sessions **Deep Work** & **Mode Caféine**, et bouton d'épinglage (`Pin`).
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

### 🖥️ Contrôle Matériel Multi-Écrans, Mode Caféine & Nettoyeur Pro (`hardware_power`)
- **Multi-Écrans DDC/CI Natif (style Monitorian)** :
  - Détection rapide de tous les écrans connectés (interne & externes HDMI/DisplayPort) et interrogation DDC/CI à la demande sans ralentir le PC.
  - Réglage indépendant de la **luminosité** et du **contraste matériels** de chaque moniteur, bascule instantanée de la **fréquence de rafraîchissement (`60 / 120 / 144 / 240 Hz`)**, et **filtre lumière bleue** planifié (température de couleur Kelvin).
- **Mode Caféine — Anti-Veille Intelligent (style Awake)** :
  - Empêche la mise en veille de l'écran et du PC (`SetThreadExecutionState`) pendant une durée choisie (X minutes), en continu, ou **automatiquement tant qu'une application cible ou un téléchargement tourne**, avec suivi live dans le **Notch Mac**.
- **Optimiseur & Nettoyeur Pro (style Autoruns + BleachBit)** :
  - Gestion visuelle des programmes au démarrage Windows et des services système (activation/désactivation rapide).
  - Analyse à la demande et nettoyage ciblé des caches lourds (**Windows TEMP**, **navigateurs**, **`node_modules`**, **`target` Rust**, **Docker**) avec estimation précise de l'espace récupérable.

### 🔌 Port Killer — Moniteur de Ports Locaux (`ports`)
- **Inspection en temps réel des ports TCP/UDP ouverts** (`list_local_ports`) : ports dev (3000, 5173, 8080…), bases de données, serveurs locaux.
- **Identification automatique** : service associé, catégorie, PID, nom et chemin de l'exécutable, ligne de commande et mémoire RAM utilisée.
- **Terminaison en 1 clic** par numéro de port (`kill_port_number`) ou par PID (`kill_port_pid`) avec protection intégrée des processus critiques Windows.

### 🚀 Lanceur d'Applications Universel (`launcher`)
- **Catalogue complet des applications installées** sous Windows (`list_installed_apps`) avec recherche instantanée et lancement direct (`launch_app_direct`).
- **Favoris Épinglés personnalisables** (couleurs, icônes) et **liste des fenêtres en cours d'exécution** (`get_running_apps`, `toggle_window_by_hwnd`).
- **Configuration Remote Mobile & Visuelle** : contrôle de la visibilité des applications sur téléphone (`save_remote_apps_visibility`) et réglages d'opacité précis (**5 % à 100 %**, paliers rapides `5 % / 20 % / 50 % / 75 % / 100 %`) + flou Liquide Glace persistants par logiciel.

### 🧲 Ancrage Rapide de Fenêtres — Window Snap (`window_snap`)
- **Disposition instantanée de la fenêtre active** (`snap_active_window`) : Moitié Gauche, Moitié Droite, Moitié Haut, Moitié Bas, 4 Quarts d'écran, Centrer, Maximiser, Minimiser et bascule Épinglage au premier plan (`toggle_always_on_top`).

---

## 2. Outils Furtifs, IA, Curseur & Fenêtres (PopClip IA, Notes Rapides, Frappe Furtive, Fenêtres Fantômes & Cursor Studio)

### ✂️ PopClip Windows, Notes Rapides, 2FA & Actions IA (`popclip`, `ai_actions`)
- **Pilule d'actions contextuelles** apparaissant immédiatement à la sélection de texte à la souris.
- **Actions IA en 1 Clic (`run_ai_text_action`)** :
  - **Corriger l'orthographe**, **Résumer**, **Reformuler (Pro)** et **Expliquer ce code** sur n'importe quel texte sélectionné dans Windows.
  - **Bulle de réponse en ligne** intégrée à PopClip avec copie rapide ou remplacement direct du texte par frappe simulée.
  - Compatible **Ollama 100 % hors-ligne**, **Google Gemini API** et **OpenAI API**.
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
- **Notes Rapides sans Perte de Focus (`Espace + Haut` par défaut, personnalisable dans Raccourcis Globaux)** :
  - Ouverture instantanée **partout sous Windows** (même en dehors d'une zone de texte) dans le **coin inférieur droit** de l'écran actif, avec `WS_EX_NOACTIVATE` permanent (**zéro perte de focus** de la fenêtre courante).
  - Interface sombre monochrome épurée (sans jaune ni dégradé), bascule **Vue complète / Téléprompteur**, onglets rapides de notes et fermeture instantanée par `Espace + Haut` ou `Échap`.
  - **Déplacement libre sans perte de focus** par simple glisser-déposer de l'en-tête (`start_popclip_drag_no_activate`).
  - **Opacité réglable jusqu'à `10 %`** (curseur en direct `10 % → 100 %` + bouton paliers rapides `95 % → 60 % → 30 % → 10 %`) appliquée à toute la fenêtre.
  - **Sélection native de texte à l'intérieur sans perte de focus** : sélectionnez un extrait à la souris pour déclencher automatiquement *Copier sélection* (copie silencieuse Rust), *Injecter sélection* (frappe furtive dans la fenêtre active) ou copie immédiate par **clic droit**.
- **Codes 2FA (TOTP · Coffre AES-256) intégrés dans PopClip** :
  - Affichage en direct des codes 6 chiffres avec compte à rebours 30 s, copie ou injection par frappe clavier en 1 clic.
- **Ordre d'Affichage Personnalisable par Glisser-Déposer (`action_order`)** :
  - Réorganisation visuelle par glisser-déposer (Pointer Events natifs) ou flèches rapides de tous les boutons actifs dans la bulle flottante PopClip, avec synchronisation temps réel (`popclip:config-updated`) et bouton de réinitialisation.
- **Fenêtre Gemini Furtive intégrée (`gemini_stealth`)** : panneau flottant discret dédié à l'assistance rapide.

### 👻 Fenêtres Fantômes, Saisie 0 Perte de Focus & Opacité Liquide (`ghost_window`)
- **Réglage Précis de l'Opacité de `5 %` à `100 %`** (pas fin de `1 %`) globale ou ciblée par fenêtre / exécutable.
- **Saisie Fantôme avec 0 Perte de Focus (`allow_typing`)** :
  - Conserve `WS_EX_NOACTIVATE` actif en permanence : l'application d'arrière-plan ne perd **jamais** le focus Windows (`GetForegroundWindow` inchangé, aucun `window.onblur`).
  - Cliquer dans une fenêtre fantôme (ex. **Gemini dans Chrome/Edge à 5–20 % d'opacité**) arme le **pont clavier furtif** (`WH_MOUSE_LL` + `WH_KEYBOARD_LL` + `PostMessageW`) permettant d'écrire directement dedans sans fuite de touches vers l'app derrière (support AZERTY/QWERTY, Maj, CapsLock, AltGr, accents `^`/`¨`, `Entrée`, `Maj+Entrée`, `Ctrl+V`).
  - Appuyer sur `Échap` ou cliquer en dehors désarme immédiatement la saisie et rend le clavier à la fenêtre principale.
  - Bascule individuelle par fenêtre entre **Saisie Fantôme** et **Lecture seule** (`set_ghost_window_interactive`).
- **Effet Verre Dépoli Liquide (DWM Backdrop Blur / Acrylic)** : Flou translucide d'arrière-plan natif Windows sans masquer totalement le contenu situé derrière.
- **Épinglage au Premier Plan (Always-on-Top)** dynamique.
- **Raccourci Clavier Global Bidirectionnel (`Alt + F` par défaut, personnalisable)** : Appuyez sur `Alt + F` pour passer la fenêtre active en mode fantôme, puis appuyez de nouveau sur `Alt + F` pour retirer proprement le mode fantôme (détection automatique de la fenêtre fantôme active, survolée ou en saisie, avec anti-rebond 250 ms). Libération asynchrone non bloquante (`spawn_blocking`) garantissant zéro gel d'interface.
- **Variation d'Opacité en Direct (`Alt + +` / `Alt + -`)** : Après avoir passé une fenêtre en Mode Fantôme, appuyez sur `Alt + +` ou `Alt + -` (clavier principal AZERTY/QWERTY ou pavé numérique, pas réglable `±2 % / ±5 % / ±10 %`) pour augmenter ou diminuer son opacité en temps réel (`5 % → 100 %`) sans perdre le focus (`adjust_ghost_opacity`).
- **Raccourcis Clavier d'Applications avec Sélecteur Visuel à Logos Natifs (`app_shortcuts`, `trigger_ghost_app_shortcut`)** :
  - **Grille visuelle recherchable des applications installées et ouvertes avec leurs vrais logos Windows natifs** (filtres *Toutes* / *Ouvertes*) : cliquez simplement sur le logo d'une application sans jamais taper de `.exe` ni de chemin manuel (options avancées repliables pour les arguments/URL).
  - Affichage des vrais logos d'applications sur tous les raccourcis enregistrés et sur les cartes de fenêtres ouvertes/fantômes.
  - Associez n'importe quelle touche globale (ex. `Alt+1`, `Alt+G`, `Space+Down`) pour ouvrir, afficher ou masquer l'application en Fenêtre Fantôme par-dessus votre écran actif avec **0 perte de focus**, synchronisé avec le *Centre des Raccourcis Globaux*.
- **Gestionnaire et Liste des Fenêtres Ouvertes** : Filtrage, recherche, réglage individuel en direct.
- **Persistance par Application** : Enregistrement automatique de la configuration visuelle (opacité 5–100 % + flou) pour qu'elle s'applique automatiquement à chaque réouverture du logiciel.

### 🖱️ Cursor Studio & Pointeur Fantôme (`cursor_studio`)
- **Double Moteur Natif (Overlay 60 FPS + Vrais Packs `.cur` Windows)** :
  - **3 Modes activables** : **Hybride** (pack `.cur` système Windows + couche overlay d'effets), **Overlay Animé 60 FPS** (fenêtre transparente aux clics `UpdateLayeredWindow` avec `WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_NOACTIVATE` sans jamais voler le focus) et **Pack Windows `.cur` Natif** (`LoadImageW` + `SetSystemCursor` pour Flèche, Main et Texte I-Beam).
  - **Exportation des packs `.cur`** en 1 clic vers `cursor_packs` (`arrow.cur`, `hand.cur`, `ibeam.cur` générés en PNG-in-CUR avec hotspot exact).
- **Galerie de 6 Curseurs Vectoriels Cryptinel & Mode Vidéo / Tuto** :
  - **`Prisme Custom` (`custom_prism`)** (silhouette delta biseautée à double facette type Custom Cursor), `Flèche Obsidian Rouge`, `Visée Cyber Bleu`, `Anneau Halo Vidéo / Tuto`, `Pointeur Laser` et `Anneau Minimaliste` + bouton **Preset Vidéo / Tuto**.
  - **Réglages complets en direct** : thème de base **Blanc / Noir / Couleur (Auto)**, palettes d'accentuation (dont Blanc `#ffffff` et Noir `#09090b`), **Taille réelle (`24–128 px`)** appliquée aux `.cur` et à l'overlay, **Degré d'inclinaison / rotation (`-180°` à `+180°`)** avec centrage automatique du hotspot, et **Opacité (`20–100 %`)**.
- **Effets & Animations Indépendants** :
  - Activation/désactivation individuelle : **Pointeur Vectoriel Overlay**, **Ondes de Clic Animées** (Gauche Rouge / Droit Bleu / Milieu Ambre avec nettoyage final anti-gel), **Halo Lumineux**, **Traînée Comète**, **Pack `.cur` Réel** et **Masquer le curseur Windows** (sécurisé uniquement en mode Overlay avec pointeur actif).
  - **Interrupteur global des animations (`animations_enabled`)** + bouton *Couper toutes les anims* pour obtenir un curseur 100 % fixe sans onde ni traînée, et **Banc d'essai interactif** intégré.
- **Mode Pointeur Fantôme (Anti-Perte de Focus)** :
  - Détection automatique de survol d'une Fenêtre Fantôme (`is_ghost_root_hwnd`) avec **cerclage bleu électrique** et **relais direct de la molette souris** (`WM_MOUSEWHEEL` via `PostMessageW`) sans jamais activer la fenêtre survolée.
- **Sécurité & Restauration Instantanée Garanties** :
  - **Raccourci d'urgence global permanent (`Ctrl + Alt + Échap`)** + bouton UI **Restaurer curseur Windows** exécutant `SystemParametersInfoW(SPI_SETCURSORS)`.
  - Restauration automatique du curseur système et réinitialisation de l'état/masquage à chaque démarrage et sur toute fermeture complète ou brutale (`Quitter complètement`, `RunEvent::Exit`, `SetConsoleCtrlHandler`, `atexit`, `panic`, `WM_ENDSESSION`).

---

## 3. Organisation, Fichiers, Studio PDF Pro (46 Outils) & Studio Média Hors-Ligne (Drop Cube, Notes, Explorateur, Studio PDF & Studio Média)

### 🧊 Drop Cube, Notes & Partage Invité Local (`dropcube`)
- **Zone de dépôt flottante (Drop Tray style Dropover / Notch Mac)** avec interface épurée Obsidienne & Rouge Signature pour regrouper temporairement des fichiers provenant de sources variées.
- **Activation Stricte par Secousse sur Glisser-Déposer de Fichiers/Dossiers (`set_dropzone_shake_enabled`)** : Détection native Win32 (`SysDragImage` actif issu de l'Explorateur Windows, du Bureau, des boîtes Ouvrir/Enregistrer `#32770` ou de gestionnaires de fichiers) avec clic gauche maintenu — ne s'active **jamais** par erreur lors d'une sélection de texte, d'un rectangle de sélection ou d'un simple mouvement de souris.
- **Notes & Téléprompteur Discret (0 Perte de Focus)** : Création, édition, sélection et suppression de notes affichables au repos dans le Notch Mac ou dans le lecteur téléprompteur intégré sans jamais retirer le focus à l'application active.
- **Étagères Multiples (Shelves)** : Organisation en plusieurs plateaux distincts (ex: *Photos*, *Documents clients*, *Projet X*) avec réouverture des plateaux récemment fermés.
- **Exclusions Visuelles d'Applications** : Grille avec logos natifs Windows pour exclure des logiciels de la détection par secousse en 1 clic.
- **Partage Invité Local (Guest Share sans ZIP & Boîte de Collecte)** :
  - Serveur web local intégré créant un lien LAN et un **QR Code**, avec mode **Partage**, **Collecte** (boîte de dépôt) ou **Bidirectionnel**, code d'accès optionnel, expiration automatique et suivi en direct des téléchargements/dépôts.
- **Outil de Capture d'Écran & Snipping Intégré** (`start_dropzone_snipping`, `capture_dropzone_screenshot`).
- **Actions Instantanées par Lot** : Compression ZIP, traitement d'images, OCR, workflows personnalisés, partage natif Windows 11 et intégration au menu *Envoyer vers* de Windows.

### 📂 Explorateur & Analyseur de Disque (`explorer`)
- **Vue Double Panneau (Dual-Pane)** : Deux explorateurs côte à côte pour copier/déplacer rapidement par simple glisser-déposer ou raccourci.
- **Analyseur d'Espace Disque & Gros Fichiers** (`explorer_analyze_space`) : Cartographie visuelle et arborescence des dossiers les plus lourds saturant le stockage.
- **Détecteur de Fichiers Doublons SHA-256** (`explorer_find_duplicates`) : Comparaison par empreinte cryptographique réelle pour repérer les doublons exacts.
- **Recherche Multi-Disques Ultra-Rapide** (`explorer_fast_search`).
- **Module de Renommage par Lot Puissant** : Remplacement de texte, Regex, ajout de préfixes/suffixes, numérotation séquentielle automatique avec prévisualisation en temps réel avant exécution.
- **Gestion Complète des Archives `.zip`** : Compression multi-fichiers et extraction native.
- **Calculateur de Hash SHA-256 en 1 clic** avec bouton de vérification d'intégrité.
- **Suppression Sécurisée à Double Confirmation & Repli Définitif** : boîte de confirmation modale avant tout envoi vers la Corbeille Windows (`FOFX_RECYCLEONDELETE` dans Explorateur & Analyseur d'espace) avec proposition de **suppression définitive** confirmée si un élément volumineux est refusé par la Corbeille.
- **Actions Contextuelles Système** : Ouvrir dans PowerShell/CMD, Ouvrir avec, Copier le chemin absolu, Épingler aux favoris, Fenêtre de Propriétés native Windows 11.

### 📄 Studio PDF Pro — Suite Complète de 46 Outils Natifs 100 % Locaux (`pdf_studio`)
- **Organiser & Prépresse (11 outils)** :
  - **Fusionner des PDF**, **Diviser un PDF** (plages, page par page, tous les N), **Organiser les pages** (miniatures WinRT avec glisser-déposer, rotation et duplication), **Supprimer des pages**, **Faire pivoter**, **Rogner visuellement** et **Créer une copie propre**.
  - **Imposition / Impression en livret (Booklet)** : mise en page 2-up recto-verso prête à plier avec marge de reliure (`gutter_mm`) et format A4/A3/Letter.
  - **Assembler N-up** : placer **2, 4, 6 ou 9 pages** sur une même feuille avec orientation, marges et cadres fins.
  - **Redimensionner / Mettre à l'échelle les pages** : uniformisation vectorielle (A4, A3, A5, Letter, Legal ou dimensions personnalisées en mm) avec cadrage (`Ajuster`, `Remplir`, `Étirer`).
  - **Gérer les pièces jointes PDF (`/EmbeddedFiles`)** : lister, extraire, embarquer (ex. Factur-X XML, annexes) et supprimer des fichiers intégrés.
- **Optimiser, Réparer & Scanner (3 outils)** :
  - **Compresser un PDF** (Léger, Équilibré, Maximum), **Réparer un PDF endommagé** (reconstruction XRef/objets) et **Scanner en PDF** (scanner Windows WIA, webcam ou photos + filtres).
- **Convertir VERS PDF (5 outils)** :
  - **JPG / PNG / WebP → PDF**, **Word (DOCX/DOC/RTF) → PDF**, **PowerPoint (PPTX/PPT) → PDF**, **Excel (XLSX/XLS/CSV) → PDF** et **HTML / URL → PDF**.
- **Convertir DEPUIS PDF (6 outils)** :
  - **PDF → JPG** (100–300 DPI + export ZIP), **PDF → Word (`.docx` avec OCR auto)**, **PDF → PowerPoint (`.pptx`)**, **PDF → Excel (`.xlsx`)**, **PDF → PDF/A (ISO 19005 1b / 2b)** et **PDF → Markdown (`.md`)**.
- **Formulaires, Édition, Annotations & Sécurité Avancée (13 outils)** :
  - **Formulaires PDF (AcroForm / détection XFA)** : détecter et remplir les champs existants ou créer par clic de nouvelles zones texte, cases à cocher et menus déroulants, avec option d'aplatissement.
  - **Aplatir un PDF (Flatten)** : fusion définitive des formulaires, commentaires, annotations et filigranes (mode vectoriel rapide ou raster haute résolution 150–300 DPI).
  - **Commentaires, notes autocollantes & tampons** : bulles de notes, barré/souligné et tampons prêts à l'emploi (*APPROUVÉ*, *CONFIDENTIEL*, *BROUILLON*, *URGENT*, *PAYÉ*, *ARCHIVÉ*) avec date automatique.
  - **Modifier un PDF** (texte, surlignage, cadres, images & métadonnées), **Numéros de pages** (6 positions) et **Filigrane** (texte incliné/mosaïque ou image/logo).
  - **Chiffrement AES-256 (ISO 32000-2 · PDF 2.0) & RC4-128** avec contrôle des permissions et option de **verrouillage / chiffrement des métadonnées**, + **Déverrouillage** sans perte (RC4 & AES-256).
  - **Signature électronique visuelle** (dessin, texte, image + horodatage SHA-256) **et Signature numérique certifiée (`.pfx` / `.p12`)** en **PKCS#7 SHA-256** (`adbe.pkcs7.detached`) avec générateur 1-clic de certificat `.pfx` auto-signé et vérificateur d'intégrité `ByteRange`.
  - **Inspecteur & Nettoyeur complet (Sanitize)** : audit forensique (niveau de risque, métadonnées Info/XMP, scripts JavaScript, actions auto, URLs externes, formulaires/XFA, annotations, pièces jointes, couches cachées OCG) et purge sélective avant partage public.
  - **Censure irréversible avec prévisualisation & audit anti-copie (`pdf_verify_redaction`)** : prévisualisation translucide des zones à détruire, masquage automatique des mots-clés/e-mails/téléphones/IBAN, aplatissement irréversible et vérification post-export confirmant l'absence de texte copiable résiduel.
  - **Comparer deux PDF** : diff texte ligne par ligne coloré + taux de similarité.
- **Ergonomie, OCR, IA, Profils 1-clic & CLI (8 outils)** :
  - **Aperçu rapide « Avant / Après »** : comparateur visuel interactif (curseur de glissement ou côte à côte, page par page, delta de taille) accessible directement après chaque opération.
  - **OCR hors-ligne Windows** (PDF consultable), **Résumer / Q&R avec l'IA**, **Traduire un PDF** (PDF, DOCX, MD), **Extraire des données & images** (+ JSON structuré IA), **Tableaux PDF → CSV / JSON / XLSX / MD**.
  - **Traitement par lot multi-PDF**, **Flux multi-étapes & Dossiers surveillés (Watch-Folder)**, et **Profils prédéfinis 1-clic + moteur en ligne de commande headless (`--pdf-cli`)** avec générateur de scripts PowerShell.

### 🎬 Studio Média Hors-Ligne — Vidéo, Audio & Images par Lot (`media_studio`)
- **Traitement Vidéo Natif (FFmpeg local)** :
  - **Compression MP4 / H.264** optimisée (présets de qualité / taille cible), extraction **Vidéo → MP3**, et conversion **Vidéo → GIF animé** fluide.
  - Détection automatique de FFmpeg sur le PC + **installation guidée 1-clic via `winget`** (`install_ffmpeg_winget`).
- **Conversion & Nettoyage d'Images en Lot 100 % Natif Rust** :
  - Conversion multi-fichiers entre **HEIC, WebP, PNG, JPG, BMP, GIF et ICO** avec contrôle qualité, redimensionnement et **suppression automatique des métadonnées EXIF** privées (GPS, appareil).
- **Intégration Directe Drop Cube** : import instantané des fichiers déposés dans les plateaux Drop Cube vers la file de traitement média.

---

## 4. Automatisation Visuelle (Studio Graphique, Flux, Déclencheurs, Logs & 200 Templates)

### 🎨 Studio Graphique par Nœuds (`canvas` / React Flow)
- **Éditeur de flux visuel** basé sur React Flow avec glisser-déposer de nœuds et **palette de recherche insensible aux accents** couvrant l'ensemble des modules Cryptinel Studio (dont les **46 outils du Studio PDF**, la Boîte Dev & API, le Multi-Écrans DDC/CI, Caféine, Nettoyeur Pro, Trafic Réseau, 2FA TOTP et Deep Work).
- **Types de Nœuds** : Nœuds Déclencheurs (Trigger), Nœuds d'Actions, Nœuds de Conditions Si/Sinon (`condition_branch`).
- **Routage Conditionnel Avancé** : Sorties conditionnelles multiples (`true` / `false` / `else`) pour créer des arbres logiques complexes.
- **Passage Dynamique de Variables** : Injection des sorties d'un nœud dans les paramètres des nœuds suivants.
- **Surveillance d'Exécution en Direct** : Animation des liaisons (edges), mise en surbrillance verte/rouge des nœuds réussis ou échoués, affichage des logs de sortie par nœud.
- **Validation & Sécurité** : Pop-ups natives d'avertissement en cas de modifications non enregistrées, détection d'erreurs de boucle.
- **Export / Import JSON** de flux complets.

### 📦 Bibliothèque de Flux, Historique & Logs Temps Réel (`workflows`, `history`)
- Liste centralisée de vos automatisations avec statut d'activation, bouton de déclenchement manuel immédiat, duplication en un clic et édition.
- **Journal d'Exécution complet (`history`)** : historique chronologique détaillé avec statuts, durées et résultats par étape (`get_history`).
- **Barre Latérale de Logs en Direct** (`ExecutionLogsSidebar`) : suivi temps réel des exécutions, filtres et sortie détaillée sans quitter l'écran courant.

### ⚡ 200 Templates Prêts à l'Emploi (`templates`)
- **32 Templates Studio PDF Pro** : Watch-Folder OCR + Compression + PDF/A-2b, Assainisseur Sanitize, Censure RGPD + AES-256, Signature `.PFX` + Vérification, Office → PDF + Filigrane, Scan WIA → OCR → Résumé IA, Extracteur Tableaux Excel/CSV, Traduction IA PDF (FR/EN), Prépresse Livret & Planches 4-up / 9-up, Factur-X PDF/A-3b, Formulaires AcroForm + Flatten/Raster, Diff 2 Contrats IA, Redressement scans (Pivoter/Rogner/OCR), Déverrouillage, Lot Batch et Pare-feu PDF JS Si/Sinon.
- **24 Templates DevTools, Client API & Hosts/Env** : UUID v4, Décodeur JWT auto presse-papiers, JSON Pretty/Minify, SHA-256/SHA-512/HMAC, Base64/URL/Hex, Extraction Regex (e-mails, URLs, IPv4), QR Code SVG, Déploiement CI/CD Collection API, Webhook auto sur commit Git, Sonde JSON périodique, Profils Hosts Dev/Prod/AdBlock et Audit/Ajout PATH/Env.
- **24 Templates Multi-Écrans DDC/CI, Mode Caféine & Nettoyeur Pro** : Lumière bleue 21h / 23h30 / réveil 08h, Mode Lecture 4200 K, Calibration Photo 6500 K, Double-écran 144/60 Hz, Auto-calibration au branchement, Mode nomade & Batterie critique < 20 %, Esport 240 Hz, Cinéma nocturne, Conférence Caféine infini, Caféine Auto/2h/Fin, Nettoyage hebdo caches sûrs, Caches navigateurs, `%TEMP%`, Purge Dev (`node_modules`/`target`), Secours disque plein + Docker Prune et Cure démarrage Windows.
- **23 Templates Trafic Réseau, 2FA TOTP & Deep Work** : Pomodoro 25 min, Révision 45 min, Routine matinale 50 min, Sprint 90 min, Mode Examen 2h, Pause/Reprise & Statut vocal Deep Work, Récompense fin Deep Work, Codes 2FA GitHub/Google/AWS/Discord/Inventaire AES-256, Sentinelle pic upload (> 2 Mo/s) & Chrome (> 5 Mo/s), Caféine auto gros téléchargement (> 1 Mo/s), Blocage/Quarantaine/Déblocage Pare-feu et Audit réseau quotidien.
- **22 Templates IA, Sentinelle, Coffre Fichiers, Fantôme, Audio & Extras** : Riposte Intrusion Sentinelle + Discord, Départ/Retour bureau & Inactivité 10 min, Boîte noire auto-chiffrement Coffre AES-256, Chaîne OCR→Sanitize→Coffre AES-256, IA Corriger/Résumer/Reformuler Pro/Expliquer Code/Traduire FR↔EN/Composer E-mail, Overlays Fenêtre Fantôme Étude & Bloc-Notes, Mixeur Audio Gaming & Réunion, Soundboard Discord & Stop urgence, Moniteur/Check Wi-Fi et Briefing audio PDF IA.
- **75 Templates Historiques (Git, DevOps, Web/API, Cybersécurité, Médias & Gaming)** : 30 Templates Git & Push, 25 Templates Pro (Web/API/Alertes, Docs/Images, Windows Pro/Cloud) et 20 Templates Core (Cybersécurité, Gaming, Streaming, Domotique).

---

## 5. Contrôle Mobile, Gaming HUD, Stream Deck, Manette Xbox & Compagnon Android v2.7 (`remote`)

### 📱 Connexion Wi-Fi LAN, Bluetooth Pur RFCOMM & Télécommande Complète
- **Double transport natif** : Serveur HTTP/LAN local (`start_remote_server`) **et** serveur **Bluetooth Pur RFCOMM natif Windows (`AF_BTH` + SDP)** sans Wi-Fi ni partage de connexion (`start_bluetooth_remote`).
- **Appairage Instantané Sécurisé par QR Code & Rotation Automatique de Token** : un nouveau token d'accès et un nouveau nonce sont générés automatiquement à chaque lancement du serveur (Wi-Fi ou Bluetooth) et au démarrage de l'application, avec mot de passe distant optionnel et bouton de régénération manuelle.
- **Mode Plein Écran Global** : bascule plein écran dès l'ouverture pour utiliser confortablement la souris, le clavier, les apps, l'écran et la manette.
- **Tableau de Bord Gaming / Monitoring Live (Second Afficheur Dédié)** :
  - Mode paysage grand format à poser sous l'écran PC affichant en temps réel **CPU, GPU, Température, RAM, Ping et Heure**.
  - Boutons directs Gaming & Stream : **Mute Micro**, **Audio Téléphone seul**, **Game Booster**, **Capture d'écran** et **Scène OBS**.
- **Pavé Tactile Multi-Touch, Clavier & Gestes 3 Doigts Windows** :
  - Souris fluide, clic gauche/droit, défilement, clavier distant complet et **gestes tactiles à 3 doigts Windows** (vue des tâches, changement de bureaux virtuels, réduction des fenêtres…).
  - **Synthèse Vocale PC (TTS)** déclenchée depuis le téléphone (`/api/tts`).
- **Stream Deck Virtuel Tactile** :
  - Grille de touches personnalisables (icônes, libellés, couleurs, colonnes).
  - Déclenchement de flux, de macros, de workspaces, de profils Mini-HUD, d'actions système ou d'applications en 1 tap.
- **Pilote Sécurité & Outils Pro depuis le Téléphone** :
  - **Session Windows (`Win+L`)** : verrouiller le PC ou le **déverrouiller par empreinte digitale** à distance (`/api/pc-lock/*`).
  - **Mode Sentinelle Anti-Intrusion** : armer/désarmer la sentinelle, consulter les alertes avec **capture d'écran instantanée** et verrouiller le PC en 1 tap (`/api/sentinel/*`).
  - **Coffre de Fichiers Chiffrés AES-256** : déverrouillage biométrique à distance ou verrouillage immédiat (`/api/file-vault/*`).
  - **Soundboard Instantané** : déclenchement en 1 tap des effets sonores et mèmes sur le PC (`/api/soundboard/*`).
- **Mode Canapé / Cinéma Plein Écran (SMTC)** : contrôleur média dédié (pochettes, titre, barre de progression, Play/Pause/Suivant, volume et luminosité).
- **Aperçu Vidéo en Direct de l'Écran du PC (Live Screen Mirror)** : flux basse latence multi-écrans avec zoom et contrôle direct (`/api/screen/monitors`, `/api/screen/frame`).
- **Explorateur de Fichiers PC & Zone AirDrop Mobile ↔ PC** : navigation, recherche, téléchargement et envoi de fichiers entre le téléphone et le PC (`/api/files/*`, `/api/drop/*`).
- **Minuterie de Veille / Extinction PC & Pomodoro** pilotés depuis le téléphone (`/api/timers/sleep/*`, `/api/timers/pomodoro/*`).
- **Scan OCR par Caméra Téléphone → PC** : envoyer une photo depuis le téléphone pour extraire instantanément le texte via Windows OCR (`/api/ocr/upload`).
- **Presse-Papiers Synchronisé Bidirectionnel** & **Bloc-Notes Distant Synchronisé** en temps réel.
- **Verrouillage de Proximité Bluetooth** : verrouille automatiquement la session Windows après un délai configurable si le téléphone s'éloigne et perd la liaison Bluetooth.

### 🎮 Manette Xbox 360 Virtuelle (XInput / ViGEmBus) & Volant Gyroscopique
- **Vraie manette Xbox 360 virtuelle** via ViGEmBus (avec installation guidée du pilote `install_vigembus_driver`) et **mode de repli Clavier/Souris (ZQSD + Caméra)**.
- **Multijoueur Local 1 à 4 Joueurs (`J1`–`J4`)** : sélection de slot en direct, détection des places occupées par d'autres téléphones et code couleur par joueur.
- **Ergonomie Console Plein Écran Paysage** : sticks analogiques flottants ou fixes avec zone morte réglable et double-tap `L3`/`R3`, croix directionnelle 8 directions glissable, losange ABXY multi-touch tolérant, et vibrations haptiques (rumble Xbox).
- **Mode Volant Gyroscopique (Jeux de course)** : incliner le téléphone pour tourner le volant (Forza, GTA, F1, NFS…) avec centrage 1-clic (`⌖ Centrer`), angle max réglable (`35°`/`50°`/`70°`), palettes `◀ LB` / `RB ▶`, et **pédales analogiques progressives** `RT` (Gaz) / `LT` (Frein) selon la position du doigt.
- **5 Profils & Éditeur Visuel Personnalisable** : profils intégrés (`Standard`, `EA FC / FIFA`, `FPS / GTA`, `Combat`, `Course · Volant`), mode `✎ Éditer` pour déplacer par glisser-déposer et redimensionner chaque bouton ou stick sur l'écran (sauvegardé par profil), + **2 boutons Turbo / Combo personnalisables (`C1`, `C2`)** (ex. `LB+RB` en 1 tap ou Turbo `A`/`X`/`RT`).

### 🤖 Application Compagnon Android Native (`v2.7.0` · APK signé)
- **Connexion Hybride** : Bluetooth Pur RFCOMM (proxy local multiplexé) ou Wi-Fi LAN, distribution APK directe par dossier ou partage AirDrop/LAN intégrés.
- **Déverrouillage Biométrique Contextuel** natif (Empreinte digitale / Reconnaissance faciale via `BiometricHelper` + vérification matérielle) utilisé pour déverrouiller la **session Windows (`Win+L`)** et le **Coffre de Fichiers AES-256**.
- **Micro Sans Fil Natif (`PhoneMicStreamer`)** : capture audio directe Android `AudioRecord` (`16 kHz` PCM, permission `RECORD_AUDIO`) diffusée vers le PC en Wi-Fi ou Bluetooth.
- **Service Persistant en Arrière-Plan (`RemoteForegroundService`)** : garde la connexion active écran éteint, synchronise le presse-papiers PC ↔ Téléphone même hors de l'application, et affiche des boutons de contrôle rapide dans la barre de notification.
- **Tuile Quick Settings Android (`Copier → PC`)** (`ClipboardQuickTileService`) pour envoyer le presse-papiers du téléphone vers le PC en 1 tap depuis n'importe quelle application.
- **Détection de Secousse Matérielle (Shake-to-Action)** (`SensorToolsController`) via l'accéléromètre du téléphone.
- **Lecteur Audio Bluetooth Natif (`BluetoothAudioPlayer`)** sur `AudioTrack` Android décodant le flux IMA-ADPCM PC en basse latence.

---

## 6. Audio & Multimédia PC ↔ Mobile (`audio_mixer`, `phone_mic`, `soundboard`)

- **Vue Dédiée PC — Mixeur Audio WASAPI Natif** (`AudioMixerView`) :
  - Contrôle du **Volume Principal Windows** + bouton Muet instantané (`toggle_master_audio_mute`).
  - **Mixeur par Application en temps réel** : sliders de volume (`0–100%`) et boutons Couper/Muet indépendants pour chaque logiciel ouvert (Jeu, Discord, Chrome, Spotify…), synchronisés en direct entre le PC et le téléphone (`/api/audio/mixer`).
- **Écouter le Son du PC sur le Téléphone (Écouteurs sans fil)** :
  - **En Wi-Fi LAN** : capture WASAPI Loopback `48 kHz` stéréo (`pcm_s16le`) diffusée en direct vers le lecteur Web Audio mobile (`/api/audio/stream`) avec gain casque réglable (`0–150%`).
  - **En Bluetooth Pur RFCOMM** : encodage temps réel **IMA-ADPCM 4-bit (~12 Ko/s)** transmis sur un canal RFCOMM dédié et joué par `AudioTrack` natif dans l'APK Android `v2.7.0`.
- **Sélecteur de Sortie « Téléphone seul (PC muet) » vs « PC + Téléphone »** (`set_audio_output_mode`, `POST /api/audio/mode`) :
  - Disponible sur **PC et sur Téléphone**.
  - Exploite Windows **WASAPI Process Loopback** (`ActivateAudioInterfaceAsync`) pour capter le son avant la sortie haut-parleurs : les haut-parleurs du PC sont coupés automatiquement pendant l'écoute en mode *Téléphone seul*, puis rétablis automatiquement dès que l'écoute s'arrête ou repasse sur *PC + Téléphone*.
- **Téléphone = Micro Sans Fil pour le PC (`phone_mic`)** :
  - Permet de parler dans le téléphone comme microphone PC pour **Discord, OBS ou les jeux** sans micro branché.
  - Flux audio transmis depuis l'APK Android ou le navigateur mobile vers une sortie virtuelle Windows (**VB-Cable / Virtual Audio Cable** via WASAPI) avec gain réglable (`30–250 %`) et sélection du périphérique cible.
- **Soundboard Instantané — Effets Sonores & Mèmes (`soundboard`)** :
  - Grille de pads sonores déclenchables par **raccourci clavier PC** ou en **1 tap depuis le téléphone** (idéal pour Discord, gaming ou streams).
  - Inclut **6 effets sonores intégrés** (générés localement) + import libre de fichiers personnalisés **MP3 / WAV / OGG**, réglage du volume et arrêt immédiat.

---

## 7. Réseau, P2P & Sécurité Avancée (Connexion Multi-PC & Appels WebRTC, Trafic par App, 2FA TOTP, Deep Work, Scanner Wi-Fi & Pare-feu Apps) (`lan_mesh`, `security_net_focus`, `wifi`, `firewall`)

### 📡 Moniteur de Trafic Réseau par App, 2FA (TOTP) & Mode Deep Work (`security_net_focus`)
- **Moniteur de Trafic Réseau par Logiciel (style GlassWire)** :
  - Visualisation en direct des débits par application (**`Ko/s ↑↓`**), connexions TCP/UDP actives et adresses IP/domaines distants.
  - Bouton **Bloquer dans le Pare-feu Windows en 1 clic** directement depuis la ligne d'un processus suspect.
- **Authentificateur 2FA (TOTP) dans le Coffre AES-256 (style Authy / Bitwarden)** :
  - Stockage chiffré AES-256-GCM des clés secrètes TOTP avec génération en temps réel de codes **6 chiffres + compte à rebours 30 s** (`sec_list_totp_live`).
  - Accessible en 1 clic depuis l'onglet dédié, le **Coffre AES-256**, **Spotlight** et la bulle **PopClip** (copie ou saisie furtive).
- **Mode Deep Work / Bloqueur de Distractions** :
  - Sessions Pomodoro minutées couplées au blocage temporaire de sites web (via `hosts`) et d'applications distrayantes (YouTube, réseaux sociaux, jeux) avec restauration automatique en fin de session et **suivi temps réel dans le Notch Mac**.

### 🌐 Connexion Multi-PC (Local & Distant) — Chat, Appels Audio/Vidéo & Relais Cloud (`lan_mesh`)
- **Connexion Multi-PC Simultanée** : Connectez et discutez avec **plusieurs PC en même temps** (changement instantané d'interlocuteur sans jamais avoir à vous déconnecter d'un PC pour parler à un autre).
- **Découverte Automatique sur le Réseau Local** (UDP) + connexion manuelle par **IP directe** (`connect_p2p_by_ip`) ou par **Code Global P2P à 9 chiffres** (`connect_p2p_by_code`, `regenerate_p2p_global_code`).
- **Appels Audio & Vidéo WebRTC P2P (Fenêtre d'Appel Flottante façon WhatsApp)** :
  - Sonnerie synthétisée entrante avec fenêtre dédiée (*Décrocher Audio / Vidéo* ou *Refuser*), accessible même depuis un autre onglet de l'application.
  - Fenêtre d'appel active complète : minuteur de durée en direct, VU-mètres temps réel (votre micro & voix reçue), contrôles **Micro Muet**, **Couper le son**, **Couper la caméra**, **Réduire en barre flottante** pour continuer à chatter pendant l'appel, et bouton **Raccrocher**.
  - **Relais Audio Secours Automatique** : si l'UDP est bloqué par un pare-feu ou réseau strict, la voix bascule automatiquement en relais sécurisé sans couper l'appel, avec support optionnel d'un serveur **TURN** personnalisé.
- **Messages Vocaux style WhatsApp & Consentement Micro Natif** : Enregistrement et envoi direct de notes vocales avec lecteur audio intégré, sans invite navigateur localhost parasite.
- **Transfert Multi-Fichiers, Dossiers Complets & Accusés de Réception** : Envoi de lots de fichiers et de dossiers entiers, chat persistant avec **accusés de réception (envoyé / remis / lu)** (`send_p2p_chat_message`, `send_p2p_chat_file`, `delete_p2p_chat_message`).
- **Relais Cloud Firebase Automatique (zéro ouverture de port)** : priorité au LAN direct lorsqu'accessible (avec détection même box/NAT Loopback), puis **bascule transparente sur Relais Cloud** dès que deux PC sont séparés par des box, réseaux 4G/5G, CGNAT ou pare-feu — supportant demandes de connexion, chat, appels, presse-papiers, contrôle souris/clavier, transfert de fichiers et streaming d'écran.
- **Permissions Granulaires par Pair** : contrôle indépendant pour le Presse-papiers partagé, le Transfert de fichiers direct (AirDrop PC↔PC), le Streaming d'écran en direct, le Contrôle Souris/Clavier à distance (désactivé par défaut, soumis à approbation explicite) et l'Exécution d'actions distantes.
- **Révocation d'Urgence** (`emergency_revoke_all_p2p`) coupant instantanément toutes les connexions Multi-PC actives.

### 📡 Scanner Wi-Fi & Détection d'Appareils (`wifi`)
- **Diagnostic Wi-Fi complet** (`get_wifi_network_info`) : SSID, BSSID, qualité du signal (%), RSSI (dBm), canal, bande (2.4 / 5 / 6 GHz), type radio, chiffrement, débits Rx/Tx, IP locale et passerelle.
- **Scan des Appareils Connectés sur le Réseau** (`scan_wifi_connected_devices`) avec attribution d'alias personnalisés (`set_wifi_device_alias`).
- **Identification Interactive d'Appareil** par QR Code / lien dédié et envoi de notification ping (`prepare_wifi_device_identification`, `send_wifi_device_ping_notification`).

### 🛡️ Pare-feu d'Applications Windows Natif (`firewall`)
- **Blocage / Déblocage Internet par Logiciel** via les règles COM natives du Pare-feu Windows (`add_or_update_firewall_rule`, `toggle_firewall_rule`).
- **Contrôle de Direction** par règle : **Entrant**, **Sortant** ou **Les deux** (`set_firewall_rule_direction`).
- **Détection des Applications Actives**, blocage récursif de tous les exécutables d'un dossier entier (`block_folder_executables`), protection des processus critiques Windows, déblocage global 1 clic (`unblock_all_firewall_rules`) et élévation administrateur intégrée (`relaunch_firewall_as_admin`).

---

## 8. Suite Pro, DevTools, Client SQL & Administration (Raccourcis Texte & Formulaires, Boîte Dev/Bases/Morse & API, Client SQL Live, Hosts/Env, Workspaces, Macros, Coffres AES-256, Sentinelle, Win+L, IA, Git Local & Raccourcis)

### ⚡ Raccourcis Texte Globaux & Variables Instantanées (`pro_suite → Raccourcis Texte`)
- **Stockage de Valeurs & Remplacement Universel Partout sous Windows** (`snippets.rs` + hook clavier global non bloquant) :
  - Associez n'importe quelle valeur récurrente (email, téléphone, adresse, IBAN, lien, signature, bloc de code…) à un mot-clé court comme `\email`, `\tel`, `\iban` ou `;sig`.
  - Tapez ce mot-clé dans **n'importe quel champ texte Windows** (Chrome, Edge, formulaires web, Discord, WhatsApp, Word, VS Code, Bloc-notes…) pour le remplacer automatiquement par sa valeur enregistrée.
- **Compatibilité Universelle Tous Claviers** :
  - Détection dynamique de la disposition clavier active du **champ focalisé** via `GetGUIThreadInfo` + `GetKeyboardLayout` + `ToUnicodeEx` (drapeau non destructif `0x0000_0004` préservant les touches mortes `^`, `¨`, `` ` ``, `~`).
  - Fonctionne nativement sur **AZERTY (FR/BE), QWERTY (US/UK), QWERTZ (DE/CH), BÉPO, Dvorak, Colemak, pavé numérique et dispositions internationales** ainsi que dans les apps UWP/WinUI 3 et terminaux.
- **Contrôle Total de la Vitesse & de la Méthode d'Insertion (`TextExpanderConfig`)** :
  - **2 modes de déclenchement** : **Instantané** (dès la dernière lettre tapée, avec gestion intelligente des préfixes imbriqués comme `\mail` / `\mailpro`) ou **Après Espace / Tab**.
  - **5 préréglages 1 clic** (`Turbo 0 ms`, `Rapide 4 ms`, `Fluide 12 ms`, `Naturel 25 ms`, `Lent 55 ms`) + **2 curseurs précis en millisecondes** (vitesse de saisie `0–100 ms / caractère` et délai d'effacement `0–40 ms / Backspace`).
  - **3 méthodes d'insertion** : **Auto** (frappe Unicode courte / collage long), **Frappe simulée** (Unicode `KEYEVENTF_UNICODE` caractère par caractère respectant la cadence choisie, compatible champs bloquant `Ctrl+V`) ou **Collage instantané** (`Ctrl+V` avec sauvegarde et restauration automatique du presse-papiers).
- **Productivité & Confort Intégrés** :
  - **Modèles rapides 1 clic** (`\email`, `\tel`, `\adresse`, `\iban`, `\linkedin`, `\sig`, `\date`), boutons de préfixes (`\`, `;`, `/`, `!`) et **variables dynamiques** (`{{date}}`, `{{heure}}`, `{{datetime}}`, `{{clipboard}}`, `{{uuid}}`).
  - **Formulaires Dynamiques à la Volée sans Perte de Focus (`snippet_form`)** : mini-bulle `WS_EX_NOACTIVATE` alimentée directement par hook clavier (zéro vol de focus sur l'éditeur actif, déduplication stricte sans double frappe, opacité par défaut + curseur d'opacité en direct) pour remplir champs courts, multilignes ou secrets du Coffre AES-256 avant insertion.
  - **Zone de test en direct** intégrée dans l'onglet (alors que les champs d'édition restent protégés contre l'auto-remplacement), filtres par catégorie, compteur d'utilisations en direct, masquage par icône œil pour les valeurs sensibles et ignore automatiquement les chemins Windows (`C:\...`).

### 🧰 Boîte à Outils Développeur, Suite Bases/Binaire, Code Morse, Client HTTP/API & Éditeur Hosts/Env (`devtools_pro`)
- **DevTools 100 % Hors-Ligne (style DevToys)** :
  - Formateur / validateur / diff **JSON, YAML, XML et SQL**.
  - **Testeur Regex en direct** (groupes, surlignage, flags), **Décodeur JWT** (header/payload/expiration), encodeur/décodeur **Base64 / URL / Hex**.
  - **Suite Bases & Binaire Pro (`BaseSuitePanel`)** :
    - Conversions exactes **bases 2 à 36** (entiers BigInt & fractions), **IEEE 754** détaillé (32/64 bits, sous-normaux, NaN/Inf), **Complément à 2** (8/16/32/64 bits + drapeaux CPU `CF/OF/ZF/SF/PF`), opérations bit à bit (`AND`, `OR`, `XOR`, décalages/rotations), **bases négatives (-2)**, **code Gray**, **BCD** et **virgule fixe Q-format**.
    - **Trace ALU pas à pas** (multiplication Shift-Add, division Restoring), **Layout Mémoire de `struct` C** (alignement naturel vs `__attribute__((packed))` & endianness), **Champs de bits** (RGB565), **CRC-8 / CRC-16 / CRC-32 / RFC 1071**, **Sous-réseaux IPv4/IPv6 CIDR & VLSM**, encodages texte (**UTF-16/UTF-32/Base64/`%XX`**), comparateur **Diff côte à côte**, générateur de **code C/C++/Rust/Python/SQL** et historique local.
  - **Code Morse International (ITU-R M.1677)** : encodage/décodage Texte ↔ Morse en direct, lecture audio synthétisée (vitesse WPM & fréquence réglables) et export audio **`.wav`**.
  - Générateur **UUID v4**, calculateur **Hash (MD5, SHA-1, SHA-256, SHA-512)** et générateur **QR Code SVG** natif.
  - **Convertisseur Timestamp Unix**, **Convertisseur de Couleurs** (`HEX / RGB / HSL` + calcul de ratio de **contraste WCAG AA/AAA**) et **Constructeur / Validateur Cron** avec aperçu des prochaines exécutions.
- **Client HTTP / Webhook Intégré (style Mini Postman)** :
  - Envoi de requêtes `GET / POST / PUT / PATCH / DELETE`, gestion des en-têtes et corps JSON, sauvegarde de **collections réutilisables** et inspection formatée des réponses, codes HTTP et latences.
- **Éditeur `hosts` & Variables d'Environnement Windows** :
  - Gestion visuelle propre du **`PATH`** et des variables d'environnement utilisateur/système Windows.
  - Éditeur du fichier `C:\Windows\System32\drivers\etc\hosts` avec **profils activables en 1 clic** (*Dev local*, *Blocage pubs / distractions*, profils personnalisés).

### 🗄️ Explorateur & Client SQL Live Multi-SGBD (`pro_suite → Client SQL`)
- **Connexions Natives Multi-Moteurs (`sql_client.rs`)** : prise en charge complète de **SQLite** (`.db` / `.sqlite`, création de nouvelle base & base de démonstration 1-clic), **PostgreSQL** et **MySQL / MariaDB** avec profils enregistrés et test de connexion instantané.
- **Navigation & Édition Directe** : liste des tables, inspection des colonnes/clés primaires (`describe_table`), pagination des données (`browse_table`), **édition de cellule, insertion et suppression de lignes en direct**.
- **Éditeur SQL & Exports** : exécution de requêtes SQL arbitraires avec temps de réponse et nombre de lignes, puis export en 1 clic des résultats vers **CSV, JSON ou Excel**.

### 🪟 Gestionnaire de Workspaces de Fenêtres
- **Capture en direct de l'agencement du bureau** : Mémorise les positions, tailles, écrans et états (normal/maximisé) de toutes les fenêtres ouvertes (`capture_live_desktop_workspace`).
- **Restauration en 1 clic** : Réorganise instantanément toutes vos applications (ex: Workspace *Trading 3 écrans*, Workspace *Développement*, Workspace *Montage Vidéo*) (`restore_workspace`).

### ⏺️ Enregistreur & Lecteur de Macros Visuelles
- **Enregistrement en direct des actions utilisateur** : Capture les frappes clavier, raccourcis, mouvements de souris et clics avec leur timing exact (`start_macro_recording`).
- **Relecture automatisée** : Répétition à l'identique avec contrôle de vitesse (`play_macro`).

### 🔐 Coffre-Fort de Secrets Chiffré AES-256 & Générateur de Mots de Passe (`secrets_vault`)
- **Générateur de Mots de Passe Cryptographique CSPRNG (`window.crypto.getRandomValues`)** :
  - **2 Modes** : **Aléatoire** (`8–64` caractères avec presets rapides, Majuscules/Minuscules/Chiffres/Symboles et exclusion des ambigus `0O1lI`) et **Phrase secrète** (`4–8` mots séparés avec chiffre optionnel) + indicateur d'entropie en bits en temps réel.
  - **Sauvegarde directe en 1 clic** dans le Coffre AES-256-GCM (Service/Site + Identifiant/Email) pour réutiliser, révéler ou copier chaque mot de passe à tout moment.
- **Stockage de clés API, mots de passe et identifiants** chiffré localement avec AES-256-GCM.
- **Révélation sécurisée temporaire**, copie rapide directe et copie de tag `{{secret.xxx}}`.
- **Filtres (*Tous* / *Mots de passe* / *API & Autres*) et recherche rapide**.

### 🗄️ Coffre de Fichiers Chiffrés AES-256-GCM Verrouillable à la Demande (`file_vault`)
- **Chiffrement local AES-256-GCM** de fichiers et dossiers sensibles avec ajout, extraction, ouverture sécurisée et effacement propre des fichiers temporaires au verrouillage.
- **Déverrouillage par Mot de Passe ou Empreinte Téléphone** : synchronisation temps réel (`file-vault:status`) permettant d'ouvrir le coffre instantanément depuis l'application mobile (Wi-Fi ou Bluetooth).
- **Reverrouillage Automatique à l'Inactivité** configurable (minutes) + verrouillage manuel instantané PC / téléphone.

### 🚨 Mode Sentinelle / Anti-Intrusion PC (`sentinel`)
- **Surveillance du poste en votre absence** : armement depuis le PC ou le téléphone avant de quitter le bureau.
- **Détection immédiate d'activité** (mouvement souris, frappe clavier ou tentative d'accès) avec **capture d'écran JPEG automatique**, journal d'alertes horodaté et **alerte temps réel sur le téléphone** accompagnée d'un bouton **Verrouiller le PC**.

### 🔓 Verrouillage & Déverrouillage Windows (`Win+L`) par Empreinte Téléphone (`pc_unlock`, `CryptinelhackCredProvider.dll`)
- **Module natif Windows Credential Provider V2 x64 (C++)** enregistré auprès de `LogonUI.exe` : aucun filtre Windows n'est modifié (code PIN, mot de passe et Windows Hello restent toujours disponibles).
- **Sécurité de niveau OS** : identifiants chiffrés via **Windows DPAPI (`CRYPTPROTECT_LOCAL_MACHINE`)** dans un coffre système NTFS restreint (`SYSTEM`, `Administrateurs`, utilisateur enrôlé), vérification préalable par `LogonUserW`, et déverrouillage transmis via **Named Pipe authentifié par secret 256 bits**.
- **Gestion simplifiée en 1 clic** : installation, mise à jour à chaud et désinstallation élevées avec vérification d'empreinte **SHA-256** (*Module installé et à jour*).

### 🤖 Configuration IA Unifiée (`ai_actions`, `AiConfigPanel`)
- **Multi-fournisseurs** : **Ollama 100 % local hors-ligne**, **Google Gemini** et **OpenAI**, avec test de connexion en direct et partage transparent entre **PopClip** et **Spotlight**.

### ⏱️ Temps d'Écran & Statistiques d'Activité
- **Télémétrie locale d'utilisation** : Comptabilisation automatique du temps passé par application et par catégorie (Développement, Bureautique, Jeux, Multimédia), avec vues journalière et annuelle (`get_activity_day_stats`, `get_activity_year_stats`).
- **Confidentialité totale** : Zéro transmission vers un serveur distant, historique stocké localement avec bouton de purge complète (`clear_activity_history`).

### ⌨️ Centre Unifié des Raccourcis Globaux (`shortcuts`)
- **Vue centralisée** regroupant tous les raccourcis clavier globaux de Spotlight, PopClip (y compris **Notes Rapides `Space+Up`**), Fenêtre Fantôme, Drop Cube et des Déclencheurs.
- **Édition en direct** (support des accords `Espace + Touche` et combinaisons classiques), réinitialisation par défaut et **détection automatique des conflits** entre combinaisons de touches.

### 🎨 Tableau Blanc Infini Vectoriel, Mind Maps 1-Clic & Schémas SQL (ERD) (`pro_suite → Tableau & SQL`)
- **Canvas Infini Vectoriel 100 % Hors-Ligne** : dessin à main levée lissé (`P`), rectangles (`R`), cercles/ellipses (`O`), losanges (`D`), post-its 6 couleurs (`S`), texte (`T`), gomme (`E`), zoom molette, déplacement `Espace + Glisser`, grille & aimantation `20 px`, historique Annuler/Rétablir 60 niveaux et multi-sélection.
- **Flèches Aimantées Intelligentes (`A`)** : accrochage magnétique sur les 4 ports de chaque forme/post-it/nœud avec suivi automatique en temps réel, courbes de Bézier ou droites, pointes simples/doubles et étiquettes éditables.
- **Cartes Mentales (Mind Maps) en 1 Clic** : génération instantanée d'une arborescence équilibrée, boutons `+` rapides sur chaque nœud, raccourcis `Tab` (enfant) / `Entrée` (frère) et réorganisation automatique.
- **Concepteur Complet de Schémas de Bases de Données SQL (ERD)** :
  - Tables SQL visuelles (`B`) avec colonnes, types SQL pré-remplis/libres, contraintes **PK**, **FK**, **NN**, **UQ**, **AI**, **IDX**, **`DEFAULT`**, **`CHECK`**, commentaires et **index composites**.
  - Relations **Foreign Key colonne-à-colonne (`L`)** en notation **Crow's Foot** (`1:1`, `1:N`, `N:1`, `N:M`), actions **`ON DELETE`** / **`ON UPDATE`** et génération en 1 clic de **table de jonction** pour les relations `N:M`.
  - **Studio SQL DDL Multi-SGBD & Import SQL → Canvas** : génération exécutable pour **PostgreSQL**, **MySQL / MariaDB**, **Oracle**, **SQLite** et **SQL Server (T-SQL)** avec tri topologique, validateur de schéma en direct, import de scripts `.sql` vers ERD visuel et modèles 1 clic (*E-Commerce*, *SaaS Multi-Tenant*, *Blog / CMS N:M*).
- **Multi-Tableaux & Exports Instantanés** : sauvegarde locale automatique de plusieurs tableaux (`whiteboards.json`), import/export **JSON**, export natif **`.sql`**, **SVG** vectoriel et **PNG Haute Définition (2×)** avec option fond transparent.

### 🌿 Tracker Git Local, Automatisation & Sandbox Git (`git_tracker`)
- **Scan et suivi multi-dépôts Git locaux** (`scan_local_git_repos`, `get_local_git_stats`) : branche courante, commits, fichiers modifiés/non suivis, avance/retard sur remote.
- **Opérations & Diff intégrés** : inspection des diffs par fichier et par commit (`git_get_file_diff`, `git_get_commit_diff`), Commit, Push, Pull, Fetch, Checkout de branches et terminal Git intégré (`run_git_terminal_command`).
- **Automatisations Git par Dépôt** : auto-commit et auto-push périodiques avec journal d'exécution et reprise sur échec (`save_repo_automation_config`, `retry_failed_git_sync`).
- **Sandbox Git Interactive** (`get_git_sandbox_state`, `run_git_sandbox_command`, `reset_git_sandbox`) pour tester des commandes Git sans risque.

---

## 9. Spotlight, Onglet Réglages Dédié & Actions IA (Raycast-like) (`spotlight`)

- **Ouverture Globale Instantanée** par raccourci clavier (`Ctrl + K` par défaut, modifiable).
- **Onglet Réglages `Spotlight` Dédié (`SpotlightView`)** organisé en **5 sous-onglets** :
  - **Général & Apparence** : raccourci global, largeur/hauteur, opacité, position (`Centré` / `Haut-centre`), masquage automatique à la perte de focus, barre de catégories, pied de page, nombre max de résultats, collage auto du presse-papiers et moteur de recherche Web par défaut.
  - **Mode Barre Compacte (style macOS Spotlight)** (`compact_search_bar_only`) : affiche uniquement la barre de recherche au lancement et déploie dynamiquement les résultats dès que vous commencez à taper, sans décalage vertical.
  - **Modules (10 interrupteurs indépendants)** : activer/désactiver individuellement Applications, Fichiers indexés, Flux, Commandes système, Calculatrice, Presse-papiers, Snippets, Actions IA, Recherche Web et Fenêtres ouvertes.
  - **Index Fichiers**, **Snippets & Presse-papiers** et **Actions IA** configurables directement depuis cet onglet.
- **Actions IA & 2FA Intégrées** : corriger l'orthographe, résumer, reformuler pro ou expliquer un bloc de code directement depuis Spotlight (Ollama / Gemini / OpenAI), et consulter/copier en 1 clic vos **codes 2FA TOTP** du Coffre AES-256.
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

## 10. Catalogue Complet des 60+ Actions Modulaires Disponibles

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
15. **Studio PDF Pro — 8 Nœuds Couvrant les 46 Outils Natifs** (`pdf_studio_nodes`) :
    - `pdf_organize_ops` : Fusionner, diviser, supprimer pages, pivoter, rogner, copie propre, compresser, réparer et comparer deux PDF.
    - `pdf_convert_to_pdf` : Convertir JPG/PNG/WebP, Word/PowerPoint/Excel, HTML/URL ou Scan WIA vers PDF.
    - `pdf_convert_from_pdf` : Exporter un PDF vers JPG, Word (`.docx`), PowerPoint (`.pptx`), Excel (`.xlsx`), PDF/A (ISO 19005) ou Markdown (`.md`).
    - `pdf_edit_annotate` : Filigrane, numéros de pages, tampons/annotations, édition texte/métadonnées, remplissage de formulaires AcroForm et aplatissement (Flatten).
    - `pdf_prepress_attachments` : Imposition livret (Booklet), assemblage N-up (2/4/6/9), redimensionnement/mise à l'échelle vectorielle et gestion des pièces jointes `/EmbeddedFiles`.
    - `pdf_security_sign` : Chiffrement AES-256 / RC4, déverrouillage, signature visuelle ou numérique `.pfx`/`.p12` (PKCS#7), censure irréversible + vérification anti-copie et nettoyage forensique (Sanitize).
    - `pdf_ai_ocr_data` : OCR hors-ligne Windows, résumé/Q&R IA, traduction PDF, extraction texte/images/JSON structuré et export de tableaux (CSV/JSON/XLSX/MD).
    - `pdf_batch_workflow_preset` : Traitement par lot multi-PDF, exécution de profils 1-clic et workflows PDF multi-étapes.
16. **Suite Pro Cryptinelhack — DevTools, Matériel, Sécurité & Extras** (`cryptinel_suite`) :
    - `devtools_transform` : Formater/minifier/diff JSON/YAML/XML/SQL, Regex, décoder JWT, Base64/URL/Hex, UUID, Hash, QR Code, Timestamp, Couleurs/WCAG et Cron.
    - `devtools_api_saved` : Exécuter une requête sauvegardée de vos collections Client HTTP/Webhook.
    - `windows_hosts_profile` : Activer/désactiver un profil `hosts` Windows en 1 clic ou ajouter/retirer des entrées.
    - `windows_env_path` : Lire, définir ou supprimer une variable d'environnement ou entrée `PATH` Windows.
    - `monitor_ddc_control` : Régler luminosité/contraste DDC/CI, changer la fréquence (Hz) ou activer le filtre lumière bleue par écran.
    - `caffeine_awake` : Activer, prolonger ou arrêter le Mode Caféine (Anti-Veille) avec affichage dans le Notch Mac.
    - `pro_cleaner_startup` : Scanner/nettoyer les caches lourds (Windows, navigateurs, `node_modules`, `target` Rust, Docker) et piloter les programmes au démarrage.
    - `deep_work_session` : Démarrer/arrêter une session Deep Work / Pomodoro avec blocage des distractions.
    - `totp_2fa_code` : Générer et copier/injecter un code 2FA TOTP depuis le Coffre AES-256.
    - `net_traffic_firewall` : Inspecter les processus consommateurs de bande passante et bloquer/débloquer un logiciel dans le Pare-feu en 1 clic.
    - `ai_text_action` : Appliquer une action IA (Corriger, Résumer, Reformuler pro, Expliquer code, Prompt libre) sur le texte du flux.
    - `sentinel_file_vault` : Armer/désarmer le Mode Sentinelle ou verrouiller/consulter l'état du Coffre de Fichiers AES-256.
    - `ghost_window_audio` : Basculer une fenêtre en Fenêtre Fantôme (opacité 5–100 %) ou piloter le Mixeur Audio WASAPI par application.
    - `cryptinel_extras` : Déclencher un pad Soundboard, lancer un scan Wi-Fi LAN ou envoyer un fichier/texte vers Drop Cube.

---

## 11. Catalogue Complet des 24 Déclencheurs Natifs (Triggers)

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
19. **Trafic Réseau / App (`Ko/s`)** (`net_traffic`) : Déclenché lorsqu'un logiciel ciblé (ou le trafic global du PC) dépasse un seuil configurable en téléchargement, envoi ou cumulé.
20. **Changement Multi-Écrans** (`display_change`) : Déclenché au branchement/débranchement d'un moniteur externe ou lors d'un changement de résolution/fréquence (Hz).
21. **Nouveau PDF Déposé (Watch-Folder PDF)** (`pdf_folder`) : Déclenché dès qu'un nouveau fichier PDF, image ou document Office arrive dans un dossier surveillé pour enchaîner directement un flux Studio PDF.
22. **Événement Mode Deep Work** (`deep_work`) : Déclenché au démarrage, à l'arrêt ou à la fin réussie d'une session Deep Work / Pomodoro.
23. **Événement Mode Caféine (Awake)** (`caffeine_awake`) : Déclenché à l'activation, la désactivation ou l'expiration du Mode Caféine anti-veille.
24. **Alerte Mode Sentinelle (Intrusion)** (`sentinel_alert`) : Déclenché immédiatement lorsqu'une intrusion est détectée par le Mode Sentinelle afin d'automatiser une riposte (alerte Telegram/Discord, verrouillage, capture).

---

## 12. Design Pro, Sécurité, Verrouillage, Licences & Mises à Jour Silencieuses

- **Identité Visuelle Professionnelle (`v0.5.4`)** :
  - **Interface Bureau Cryptinel Studio** : Surfaces mates Obsidienne + **Rouge Signature Cryptinel Studio (`#e5484d`)**, zéro dégradé, zéro emoji, zéro vert néon, navigation latérale épurée (sans tags superflus sur les onglets, seul *Spotlight* conserve son raccourci clavier) et thèmes Windows 11 sobres (Sombre / Clair) disponibles dans `SettingsView`.
  - **Interface Remote Mobile (PWA)** : Thème dédié **Bleu Cobalt Pro (`#3b82f6` / `#2563eb`)** optimisé tactile et plein écran.
- **Verrouillage de l'Application (App Lock)** :
  - Protection de l'application par mot de passe sécurisé (`set_app_lock_password`).
  - Verrouillage automatique programmable après X minutes d'inactivité (`set_app_lock_auto_minutes`).
  - Verrouillage immédiat manuel (`lock_app_now`).
- **Apparence & Thèmes** : sélection de thèmes d'interface persistants (`SettingsView`).
- **Démarrage Automatique avec Windows** :
  - Enregistrement dans le registre Windows `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` avec vérification de conformité (`set_autostart_enabled`).
- **Sauvegarde & Restauration Intégrale de Profil** :
  - Exportation / Importation d'un fichier JSON unique contenant tous les flux, déclencheurs, touches Stream Deck, favoris et paramètres.
- **Système de Licence Client & Console d'Administration** :
  - Authentification console admin sécurisée (`unlock_admin_console`).
  - Activation de licence client en ligne (`activate_client_license`) et soumission de requêtes de licence Cloud Firestore.
  - Génération, vérification et révocation de clés de licence machines (`generate_client_license_key`).
- **Mises à Jour Silencieuses Style VS Code (OTA)** :
  - Vérification automatique au démarrage puis toutes les heures sur GitHub Releases (`cryptinelhack/CRYPTINELHACK`) et/ou canal Firebase (`check_app_updates`).
  - Sélection prioritaire de l'installateur silencieux (`-setup.exe`), téléchargement en streaming avec progression temps réel (`app-update-progress`) et vérification SHA-256 + signature binaire.
  - **Installation 100 % silencieuse sans assistant ni barre Windows** (`/S /UPDATE /R`) : fermeture propre de l'application, mise à jour directe en arrière-plan (conservation des réglages et raccourcis), nettoyage de `TEMP` et **redémarrage automatique** — accessible depuis la barre latérale, la bannière haute et les Paramètres.
