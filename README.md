# Hi, I'm Patrick

English · [Français](#bonjour-je-suis-patrick)

I build accessible Linux desktop tools that work well with screen readers.
I use screen readers every day myself, with speech and braille: NVDA at work,
Orca on NixOS at home.
Much of the code is written with AI assistance; the design, the day-to-day
testing and the maintenance are my own.

## Projects

### Linux desktop

**[ScanOCR](https://github.com/pcressant/scan-ocr)** — an accessible GTK4 application
that scans a page through SANE, recognizes its text with Tesseract, and lets you
read and correct it with Orca.
[Latest release](https://github.com/pcressant/scan-ocr/releases/latest)

**[OCRScreen](https://github.com/pcressant/ocrscreen)** — local screen OCR and
pointer interaction on Wayland, for Orca users who meet inaccessible
applications.

**[ImprimChèques](https://github.com/pcressant/imprimcheques)** — fill in and
print French cheques with a GTK 4 application that works with screen readers.

**[Street Preview](https://github.com/pcressant/virtual-street-preview)** —
explore streets with the keyboard and a screen reader (NVDA, JAWS or Orca)
before a trip, using OpenStreetMap data.

### Remote desktop

**[NVDA RDP Linux](https://github.com/pcressant/nvda-rdp-linux)** *(experimental)* —
lets a blind Linux user work in a Windows remote desktop with the remote NVDA
screen reader, hearing its speech and reading its braille locally through
Speech Dispatcher and BRLTTY. The Linux counterpart of the RDAccess client.

### Retro computing

**[pc486](https://github.com/pcressant/pc486)** — a French MS-DOS 6.22 and
Windows for Workgroups 3.11 PC usable without a screen, in 86Box or QEMU, with
two screen readers I built for it: Épaudos for DOS and Épaulard for Windows,
both with speech and braille.

**[Apolo-emu](https://github.com/pcressant/apolo-emu)** — emulates the Dolphin
Apollo II hardware speech synthesizer on a serial port, so that 1990s DOS,
Windows and OS/2 screen readers such as Sonolect, Épaulard and IBM Screen
Reader/2 speak inside QEMU.

## Maintenance and packaging

- **[Synthé3-ng](https://github.com/pcressant/synthe3-ng)** — bug fixes and up-to-date packaging of [Synthé3](https://github.com/acceslibreinfo/synthe3), the French "Michel" voice by Michel Morel, maintained by Shérab, as a Speech Dispatcher module for Orca and an NVDA add-on.
- **[BeSTspeech for Speech Dispatcher](https://github.com/pcressant/bestspeech-speechd)** — packaging and fixes to use the Keynote Gold voices through [openbst](https://github.com/Mudb0y/openbst) by Mudb0y, in French and English.

## Upstream accessibility work

Fixes and proposals I have contributed to the projects that blind Linux users
depend on.

### Merged

- **GTK** — [columnview: Make sortable headers accessible with Orca](https://gitlab.gnome.org/GNOME/gtk/-/merge_requests/10378)
- **FreeRDP** — [rdaccess: add NVDA speech and braille relay channel](https://github.com/FreeRDP/FreeRDP/pull/14363)
- **Ghostty** (accessibility branch) — [caret: fix word movement and shift selection](https://github.com/alex19EP/ghostty/pull/1)
- **nixpkgs** — [qemu: add optional BrlAPI support](https://github.com/NixOS/nixpkgs/pull/541371)
- **nixpkgs** — [vscode: add libpulseaudio so accessibility signal sounds work](https://github.com/NixOS/nixpkgs/pull/572687)

### In review and proposals

- **GNOME System Monitor** — [proctable: port to GtkColumnView](https://gitlab.gnome.org/GNOME/gnome-system-monitor/-/merge_requests/237), building on the GTK fix above
- **GNOME Remote Desktop** — [RDP: expose dynamic virtual channels to session programs](https://gitlab.gnome.org/GNOME/gnome-remote-desktop/-/work_items/394), a standard way for tools such as NVDA RDP Linux to open an RDP channel
- **nixpkgs** — [BRLTTY: missing Polkit support prevents Orca from using BrlAPI](https://github.com/NixOS/nixpkgs/issues/540757)
- **Mistral Vibe** — [accessible mode for the CLI, usable with screen readers and braille displays](https://github.com/mistralai/mistral-vibe/issues/1831)

### Reported and fixed

- **GTK** — [regression in GNOME 50 accessibility for GTK4/libadwaita apps (flat review, review cursor)](https://gitlab.gnome.org/GNOME/gtk/-/work_items/8182)
- **Orca** — [Say All stops at controls that expand on focus](https://gitlab.gnome.org/GNOME/orca/-/work_items/772)
- **BRLTTY** — [segmentation fault with ALVA Satellite 544 in 6.9](https://github.com/brltty/brltty/issues/524)
- **NVDA** — [code in ChatGPT code blocks missing from browse mode](https://github.com/nvaccess/nvda/issues/20711)
- **nixpkgs** — Orca without [BrlAPI bindings](https://github.com/NixOS/nixpkgs/issues/511798) (no braille) and without [gi.overrides.Atspi](https://github.com/NixOS/nixpkgs/issues/540352) (wrong navigation in editable text); [VS Code / VSCodium accessibility sounds](https://github.com/NixOS/nixpkgs/issues/540782)

## Contact

- Email: [patrick.cressant@gmail.com](mailto:patrick.cressant@gmail.com)
- GNOME GitLab: [pcressant](https://gitlab.gnome.org/pcressant)

Maintainers: I am happy to test anything that improves accessibility, in any
project: branches, pre-releases or proposals, with Orca, NVDA and a braille
display. Get in touch, and I will report back.

---

# Bonjour, je suis Patrick

[English](#hi-im-patrick) · Français

Je développe des outils accessibles pour le bureau Linux, pensés pour bien
fonctionner avec les lecteurs d'écran. J'utilise moi-même des lecteurs d'écran
tous les jours, en parole et en braille : NVDA au travail, Orca sous NixOS à la
maison.
Une grande partie du code est écrite avec l'aide de l'IA ; la conception, les
tests au quotidien et la maintenance sont de moi.

## Projets

### Bureau Linux

**[ScanOCR](https://github.com/pcressant/scan-ocr)** — une application GTK4
accessible qui numérise une page avec SANE, en reconnaît le texte avec
Tesseract, et permet de le lire et de le corriger avec Orca.
[Dernière version](https://github.com/pcressant/scan-ocr/releases/latest)

**[OCRScreen](https://github.com/pcressant/ocrscreen)** — OCR local de l'écran
et interaction avec le pointeur sous Wayland, pour les utilisateurs d'Orca face
à des applications inaccessibles.

**[ImprimChèques](https://github.com/pcressant/imprimcheques)** — remplir et
imprimer des chèques français avec une application GTK 4 utilisable avec un
lecteur d'écran.

**[Street Preview](https://github.com/pcressant/virtual-street-preview)** —
explorer les rues au clavier avec un lecteur d'écran (NVDA, JAWS ou Orca) avant
un trajet, à partir des données d'OpenStreetMap.

### Bureau à distance

**[NVDA RDP Linux](https://github.com/pcressant/nvda-rdp-linux)** *(expérimental)* —
permet à une personne aveugle sous Linux de travailler sur un bureau à distance
Windows avec le lecteur d'écran NVDA distant, en entendant sa parole et en
lisant son braille en local, par Speech Dispatcher et BRLTTY. L'équivalent Linux
du client RDAccess.

### Informatique rétro

**[pc486](https://github.com/pcressant/pc486)** — un PC sous MS-DOS 6.22 et
Windows pour Workgroups 3.11 en français, utilisable sans écran, dans 86Box ou
QEMU, avec deux lecteurs d'écran que j'ai créés pour lui : Épaudos pour DOS et
Épaulard pour Windows, tous deux avec parole et braille.

**[Apolo-emu](https://github.com/pcressant/apolo-emu)** — émule le synthétiseur
vocal matériel Dolphin Apollo II sur un port série, pour faire parler dans QEMU
les lecteurs d'écran DOS, Windows et OS/2 des années 1990, comme Sonolect,
Épaulard ou IBM Screen Reader/2.

## Maintenance et empaquetage

- **[Synthé3-ng](https://github.com/pcressant/synthe3-ng)** — corrections de bogues et empaquetage à jour de [Synthé3](https://github.com/acceslibreinfo/synthe3), la voix française « Michel » de Michel Morel, maintenue par Shérab, en module Speech Dispatcher pour Orca et en extension NVDA.
- **[BeSTspeech pour Speech Dispatcher](https://github.com/pcressant/bestspeech-speechd)** — empaquetage et corrections pour utiliser les voix du Keynote Gold grâce à [openbst](https://github.com/Mudb0y/openbst) de Mudb0y, en français et en anglais.

## Contributions à l'accessibilité en amont

Corrections et propositions que j'ai apportées aux projets dont dépendent les
utilisateurs aveugles de Linux.

### Intégrées

- **GTK** — [columnview : rendre les en-têtes triables accessibles avec Orca](https://gitlab.gnome.org/GNOME/gtk/-/merge_requests/10378)
- **FreeRDP** — [rdaccess : canal de relais de la parole et du braille de NVDA](https://github.com/FreeRDP/FreeRDP/pull/14363)
- **Ghostty** (branche accessibilité) — [curseur : correction du déplacement par mot et de la sélection avec Maj](https://github.com/alex19EP/ghostty/pull/1)
- **nixpkgs** — [qemu : prise en charge optionnelle de BrlAPI](https://github.com/NixOS/nixpkgs/pull/541371)
- **nixpkgs** — [vscode : ajout de libpulseaudio pour les sons d'accessibilité](https://github.com/NixOS/nixpkgs/pull/572687)

### En revue et propositions

- **GNOME System Monitor** — [proctable : passage à GtkColumnView](https://gitlab.gnome.org/GNOME/gnome-system-monitor/-/merge_requests/237), dans le prolongement de la correction GTK ci-dessus
- **GNOME Remote Desktop** — [RDP : ouvrir les canaux virtuels dynamiques aux programmes de la session](https://gitlab.gnome.org/GNOME/gnome-remote-desktop/-/work_items/394), un moyen standard pour que des outils comme NVDA RDP Linux ouvrent un canal RDP
- **nixpkgs** — [BRLTTY : sans Polkit, Orca ne peut pas utiliser BrlAPI](https://github.com/NixOS/nixpkgs/issues/540757)
- **Mistral Vibe** — [mode accessible pour la CLI, utilisable avec lecteur d'écran et plage braille](https://github.com/mistralai/mistral-vibe/issues/1831)

### Signalés et corrigés

- **GTK** — [régression de l'accessibilité des applications GTK4/libadwaita dans GNOME 50 (revue à plat, curseur de revue)](https://gitlab.gnome.org/GNOME/gtk/-/work_items/8182)
- **Orca** — [la lecture continue s'arrête sur les contrôles qui se déploient au focus](https://gitlab.gnome.org/GNOME/orca/-/work_items/772)
- **BRLTTY** — [plantage avec l'ALVA Satellite 544 en 6.9](https://github.com/brltty/brltty/issues/524)
- **NVDA** — [le code des blocs de code de ChatGPT absent du mode navigation](https://github.com/nvaccess/nvda/issues/20711)
- **nixpkgs** — Orca sans [bindings BrlAPI](https://github.com/NixOS/nixpkgs/issues/511798) (pas de braille) et sans [gi.overrides.Atspi](https://github.com/NixOS/nixpkgs/issues/540352) (navigation faussée dans le texte éditable) ; [sons d'accessibilité de VS Code / VSCodium](https://github.com/NixOS/nixpkgs/issues/540782)

## Contact

- Courriel : [patrick.cressant@gmail.com](mailto:patrick.cressant@gmail.com)
- GNOME GitLab : [pcressant](https://gitlab.gnome.org/pcressant)

Mainteneurs : je teste volontiers tout ce qui améliore l'accessibilité, dans
n'importe quel projet : branches, préversions ou propositions, avec Orca, NVDA
et une plage braille. Contactez-moi, et je vous fais un retour.
