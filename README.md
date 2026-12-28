<p align="center">
  <img src="images/banniere-febe.jpg" alt="FeBe - Hardware & software for makers" width="100%">
</p>

<h1 align="center">FeBe - logiciels libres pour makers</h1>

<p align="center">
  <b>CNC, laser, impression 3D, électronique : des outils libres et gratuits, pensés pour l'atelier.</b><br>
  <i>CNC, laser, 3D printing, electronics: free and open-source tools, built for the workshop.</i>
</p>

<p align="center">
  <a href="https://fe-be.fr"><img src="https://img.shields.io/badge/site-fe--be.fr-blue" alt="fe-be.fr"></a>
  <a href="https://www.patreon.com/c/FeBeSoft"><img src="https://img.shields.io/badge/Patreon-soutenir-orange?logo=patreon" alt="Patreon"></a>
  <a href="https://www.facebook.com/FeBeSoft"><img src="https://img.shields.io/badge/Facebook-Fe--Be-1877F2?logo=facebook" alt="Facebook"></a>
</p>

## Projets / Projects

| | Projet | Description | Statut |
|:---:|---|---|---|
| <a href="https://github.com/FeBeSoft/c2d_to_nc"><img src="https://raw.githubusercontent.com/FeBeSoft/c2d_to_nc/main/assets/c2d_to_nc-256.png" width="64" alt="c2d_to_nc"></a> | **[c2d_to_nc](https://github.com/FeBeSoft/c2d_to_nc)** | Projet Carbide Create (.c2d) vers G-code Grbl : glisser, vérifier, exporter.<br><i>.c2d to Grbl G-code: drag, check, export.</i> | ✅ [Version 1.0.0 du 25/12](https://github.com/FeBeSoft/c2d_to_nc/releases/tag/v1.0.0) |
| <a href="https://github.com/FeBeSoft/makercraft"><img src="https://raw.githubusercontent.com/FeBeSoft/makercraft/main/images/icone.png" width="64" alt="MakerCraft"></a> | **[MakerCraft](https://github.com/FeBeSoft/makercraft)** | Du dessin à la pièce usinée : dessin, parcours, simulation et pilotage des petites fraiseuses, dans un seul logiciel. Nouveau : des pièces de plusieurs projets sur une plaque, les mêmes étapes pour tous les parcours, simulation 3D plus nette, vraie table de la 3018.<br><i>From drawing to machined part: drawing, toolpaths, simulation and control of small CNC mills, in one program. New: parts from several projects on one sheet, the same steps for every toolpath, sharper 3D simulation, real 3018 table.</i> | 🧪 [Bêta 0.4.1 du 25/12](https://github.com/FeBeSoft/makercraft/releases/tag/v0.4.1-beta.20261225) |
| <a href="https://github.com/FeBeSoft/charly-interface"><img src="https://raw.githubusercontent.com/FeBeSoft/charly-interface/main/img/interface-charly.png" width="64" alt="Interface Charly"></a> | **[Interface Charly](https://github.com/FeBeSoft/charly-interface)** | Programme à part qui permet à MakerCraft d'ouvrir les fichiers Charly Robot et d'écouter leur liaison série. Le pilotage viendra plus tard. Gratuiciel.<br><i>Separate program that lets MakerCraft open Charly Robot files and listen to their serial link. Machine control will come later. Freeware.</i> | 🧪 [Bêta 0.2.0 - expérimental](https://github.com/FeBeSoft/charly-interface/releases) |
| <a href="https://github.com/FeBeSoft/graveocraft"><img src="https://raw.githubusercontent.com/FeBeSoft/graveocraft/main/images/icone.png" width="64" alt="GravéoCraft"></a> | **[GravéoCraft](https://github.com/FeBeSoft/graveocraft)** | Redonne vie au programmateur universel TOP853 sous Windows 11 : lire, programmer et vérifier EPROM, EEPROM, mémoires Flash, AT89C2051 et deux GAL, tester des SRAM. Nouveau : comparer et assembler des ROM, écrire et simuler les équations d'une GAL avec LogiGAL. 118 références, dont 17 essayées sur de vraies puces. Exe signé. Autres programmateurs prévus (T48, PICkit 2 et 3), modèle maison à l'étude.<br><i>Brings the TOP853 universal programmer back to life on Windows 11: read, program and verify EPROMs, EEPROMs, Flash memories, the AT89C2051 and two GALs, test SRAMs. New: compare and combine ROMs, write and simulate GAL equations with LogiGAL. 118 part numbers, 17 of them tested on real chips. Signed executable. Other programmers are planned (T48, PICkit 2 and 3), a home-made one is being studied.</i> | 🧪 [Bêta 0.2.0 du 28/12](https://github.com/FeBeSoft/graveocraft/releases/tag/v0.2.0-beta.20261228) |
| <a href="https://github.com/FeBeSoft/iseljog"><img src="https://raw.githubusercontent.com/FeBeSoft/iseljog/main/images/icone.png" width="64" alt="Isel Jog"></a> | **[Isel Jog](https://github.com/FeBeSoft/iseljog)** | Pilotage manuel des fraiseuses Isel à contrôleur IMC4 (CPM 2018-TS en cours de test), avec l'enregistrement de tous les échanges série. Câble 3 fils seulement.<br><i>Manual jog for Isel mills with an IMC4 controller, with full serial traffic capture. 3-wire cable only.</i> | 🧪 [Bêta 0.1.1 - version test](https://github.com/FeBeSoft/iseljog/releases/tag/v0.1.1-beta.20261215) |
| <a href="https://github.com/FeBeSoft/uidecraft"><img src="https://raw.githubusercontent.com/FeBeSoft/uidecraft/main/images/icone.png" width="64" alt="UIdeCraft"></a> | **[UIdeCraft](https://github.com/FeBeSoft/uidecraft)** | Concepteur d'interfaces egui façon Delphi : on dessine la fenêtre, le logiciel écrit le code Rust.<br><i>Delphi-style form designer for egui: draw the window, get the Rust code.</i> | 🧪 [Alpha 0.1.0 du 25/12](https://github.com/FeBeSoft/uidecraft/releases/tag/v0.1.0-alpha.20261225) |

## Technologies

<p>
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/egui-blue" alt="egui">
  <img src="https://img.shields.io/badge/Tauri-24C8DB?logo=tauri&logoColor=white" alt="Tauri">
  <img src="https://img.shields.io/badge/Delphi-EE1F35" alt="Delphi">
  <img src="https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
</p>

## Philosophie / Philosophy

Tous les logiciels FeBe sont **libres (GPL-3.0) et gratuits**, et le resteront. Seule exception : l'Interface Charly, gratuite mais distribuée sans ses sources. Le soutien sur Patreon sert uniquement à aider le développement.

*All FeBe software is free and open source (GPL-3.0), and will stay that way. The only exception is the Charly Interface, free of charge but distributed without its source code. Patreon support only helps development.*

## Contact

- Général : contact@fe-be.fr
- Site : [fe-be.fr](https://fe-be.fr)
