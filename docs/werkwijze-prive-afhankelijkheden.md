# Privé-repo's die van andere privé-repo's afhangen

Sommige repo's in Firda-Sneek gebruiken bestanden uit een andere privé-repo, bijvoorbeeld de Typst-template `template.firda-typst` of de CSS-template `template.firda-css`. Dit document beschrijft hoe je die afhankelijkheid vastlegt en ophaalt.

Sven koos op 15 december 2026: **"Ja doe mise met releases. De release versie moet altijd gebruikt worden."**

## De afspraak

1. **Altijd een releaseversie.** Een afhankelijkheid komt uit een GitHub-release van de andere repo, vastgezet op een versie. Nooit een lokale clone, een junction of symlink, of een branch zoals `main` of `master`.
2. **mise haalt de release op.** De afhankelijkheid staat als tool in `mise.toml`, met de `github:`-backend en een exacte versie. `mise install` downloadt en pakt het release-asset uit.
3. **mise wijst de tools naar de bestanden.** In `[env]` staan alleen paden, zodat Typst, asciidoctor of een buildscript de bestanden vindt.
4. **Geen junctions of symlinks** naar een package-map op je pc, zoals `%APPDATA%\typst\packages\local`. Die braken bij de hernoeming van `firda-template` naar `template.firda-typst` (tool.projectopdrachtgenerator #6).
5. **Exacte versie.** Zet de versie volledig neer, zoals `0.3.2`. Niet `latest`, geen prefix zoals `0.3` en geen bereik. Een prefix of `latest` schuift mee met nieuwe releases, en dan gebruik je niet meer de releaseversie die je hebt vastgezet.

## Eenmalig per pc

1. Installeer `gh` en mise.
2. Log in met `gh auth login`, met een account dat de privé-repo's van Firda-Sneek mag lezen.
3. Controleer met `mise token github` dat mise een token ziet.

mise leest de login van `gh` zelf uit `hosts.yml`. Op macOS en Windows bewaart `gh auth login` het token meestal in de sleutelhanger (macOS Keychain, Windows Credential Manager). Dan ziet mise het niet en toont `mise token github` `(none)`. Zet in dat geval in je globale mise-configuratie:

```toml
# ~/.config/mise/config.toml (macOS, Linux)
[settings.github]
credential_command = "gh auth token"
```

Op Windows gebruikt mise standaard `cmd`. Gebruik daar dezelfde regel. Deze instelling kan alleen globaal, niet in een repo. Zet nooit een token in een repo of in een `mise.toml`.

## Voorbeeld: Typst-template

```toml
[tools]
typst = "0.15.1"
"github:Firda-Sneek/template.firda-typst" = { version = "0.3.2", asset_pattern = "firda-template-typst-*.tar.gz" }
```

Dit voorbeeld werkt pas als het nieuwe release-asset van template.firda-typst is uitgebracht. De naam `firda-template-typst-<versie>.tar.gz` en de indeling hieronder komen met template.firda-typst#4. Release v0.3.2 heeft nu alleen `firda-template-0.3.2.tar.gz`; met het patroon hierboven stopt `mise install` dan met `No matching asset found`.

Typst zoekt een lokaal package in `<package-path>/local/<naam>/<versie>/`. `TYPST_PACKAGE_PATH` (of `--package-path`) wijst naar die package-path. `@preview`-packages blijven uit de cache komen.

Daarom moet het release-asset van een Typst-package deze indeling hebben. Deze indeling `local/<naam>/<versie>/` komt met template.firda-typst#4 en bestaat nu nog niet. Het asset van v0.3.2 heeft de package-bestanden direct in de hoofdmap, dus tot het nieuwe asset er is, werkt het voorbeeld hierboven nog niet.

```text
<repo>-<versie>/
  local/
    <packagenaam>/
      <versie>/
        typst.toml
        lib.typ
        ...
```

mise haalt de bovenste map `<repo>-<versie>/` er zelf af, zodat de installatiemap begint met `local/`. De versie in de mapnaam moet gelijk zijn aan `version` in `typst.toml`, anders geeft Typst `package manifest contains mismatched version`.

Een repo die maar één Typst-package gebruikt, kan `TYPST_PACKAGE_PATH` naar de installatiemap van mise laten wijzen. Een repo die twee packages gebruikt (bijvoorbeeld firda-template én projectdocumentatie) heeft één gedeelde map nodig, omdat Typst maar één package-path leest. Hoe die gedeelde map zonder links en zonder extra script wordt gemaakt, is nog niet besloten.

## Voorbeeld: CSS-template

Een site heeft de CSS, fonts en het logo nodig als bestanden in de site zelf, want de browser laadt ze via een pad in de repo. mise zet de release in zijn eigen installatiemap. Hoe de bestanden van daar in de site komen zonder vaste kopie in git, is nog niet besloten. Dat volgt na template.firda-css#2 en het besluit van Sven. Release 0.1.0 van template.firda-css heeft nu nog geen asset.

## Een versie bijwerken

1. Kijk welke release van de afhankelijkheid je wilt gebruiken.
2. Pas de versie in `mise.toml` aan.
3. Draai `mise install`.
4. Pas zo nodig de imports aan, bijvoorbeeld `@local/firda-template:0.3.2`.

## Eisen aan releases

- Elke versie die een andere repo gebruikt, heeft een release met een asset.
- Het asset bevat de fonts die nodig zijn (Work Sans, Libertinus Serif; beide SIL OFL). Larken wordt nooit meegeleverd.
- Voor Typst-packages heeft het asset de indeling `local/<naam>/<versie>/`.
- Tags en releases maakt Sven.
