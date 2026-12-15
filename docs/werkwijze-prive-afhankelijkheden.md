# Privé-repo's die van andere privé-repo's afhangen

Sommige repo's in Firda-Sneek gebruiken bestanden uit een andere privé-repo, bijvoorbeeld de Typst-template `template.firda-typst` of de CSS-template `template.firda-css`. Dit document beschrijft hoe je die afhankelijkheid vastlegt en ophaalt.

Sven koos op 15 december 2026: **"Ja doe mise met releases. De release versie moet altijd gebruikt worden."** Om 9:40–9:42 koos hij ook de release-workflow en de postinstall-hook met rust-script.

## De afspraak

1. **Altijd een releaseversie.** Een afhankelijkheid komt uit een GitHub-release van de andere repo, vastgezet op een versie. Nooit een lokale clone, een junction of symlink, of een branch zoals `main` of `master`.
2. **mise haalt de release op.** De afhankelijkheid staat als tool in `mise.toml`, met de `github:`-backend en een exacte versie. `mise install` downloadt en pakt het release-asset uit.
3. **Een postinstall-hook kopieert de bestanden naar `vendor/`.** Een klein rust-script, in elke repo hetzelfde, kopieert de release-bestanden uit de installatiemap van mise naar `vendor/`. `vendor/` staat niet in git.
4. **mise wijst de tools naar `vendor/`.** In `[env]` staan alleen paden, zodat Typst, asciidoctor of een buildscript de bestanden vindt.
5. **Geen junctions of symlinks** naar een package-map op je pc, zoals `%APPDATA%\typst\packages\local`. Die braken bij de hernoeming van `firda-template` naar `template.firda-typst` (tool.projectopdrachtgenerator #6).
6. **Exacte versie.** Zet de versie volledig neer, zoals `0.3.2`. Niet `latest`, geen prefix zoals `0.3` en geen bereik. Een prefix of `latest` schuift mee met nieuwe releases, en dan gebruik je niet meer de releaseversie die je hebt vastgezet.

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

## Release-workflow in de template-repo's

Een GitHub Actions-workflow in de template-repo maakt het release-asset:

- Hij draait bij `release: published`, dus als Sven een release publiceert.
- Hij draait ook met `workflow_dispatch` en een tag als invoer, zodat een bestaande release, zoals v0.3.2 van template.firda-typst, het asset alsnog krijgt.
- Bij een Typst-package controleert hij dat de tag (zonder `v`) gelijk is aan `version` in `typst.toml`. Klopt dat niet, dan stopt hij met een fout.
- Hij bouwt het asset en hangt het aan de release.

Dit geldt voor template.firda-typst, template.firda-css en curriculum.projectdocumentatie. Tags en releases maakt Sven.

Voor Typst-packages heeft het asset deze indeling:

```text
<repo>-typst-<versie>.tar.gz
  <repo>-typst-<versie>/
    local/
      <packagenaam>/
        <versie>/
          typst.toml
          lib.typ
          ...
```

mise haalt de bovenste map er zelf af, zodat de installatiemap begint met `local/`. Typst zoekt een lokaal package in `<package-path>/local/<naam>/<versie>/`. De versie in de mapnaam moet gelijk zijn aan `version` in `typst.toml`, anders geeft Typst `package manifest contains mismatched version`.

Voor template.firda-css bevat het asset de CSS, het logo, de fonts (woff2) en de licenties.

Deze assets bestaan nog niet. Release v0.3.2 van template.firda-typst heeft nu alleen `firda-template-0.3.2.tar.gz`, met de package-bestanden in de hoofdmap. Release 0.1.0 van template.firda-css heeft geen asset. De voorbeelden hieronder werken pas als Sven de releases met de nieuwe assets heeft gepubliceerd.

## Hook en vendor/

Na `mise install` draait de postinstall-hook `rust-script scripts/vendor-releases.rs`. Het script leest uit `[tools]` welke `github:Firda-Sneek/...`-releases vastgezet zijn, vraagt met `mise where` waar ze staan en kopieert ze:

- een Typst-package (de installatiemap bevat `local/`) naar `vendor/typst/local/<naam>/<versie>/`;
- iets anders, zoals template.firda-css, naar `vendor/<naam zonder prefix>/`, dus `vendor/firda-css/`.

Het script is klein en in elke repo hetzelfde. `rust-script` staat als mise-tool in `mise.toml`. Zet `/vendor/` in `.gitignore`.

De hook draait bij `mise install`, ook als alle tools al geïnstalleerd zijn. `mise install` heeft geen `mise activate` nodig. Als de hook faalt, geeft mise alleen een waarschuwing.

## Voorbeeld: Typst-template

```toml
[tools]
typst = "0.15.1"
"github:fornwall/rust-script" = "0.36.0"
"github:Firda-Sneek/template.firda-typst" = { version = "0.3.2", asset_pattern = "firda-template-typst-*.tar.gz" }
# Alleen als de repo ook projectdocumentatie gebruikt:
# "github:Firda-Sneek/curriculum.projectdocumentatie" = { version = "0.1.0", asset_pattern = "projectdocumentatie-typst-*.tar.gz" }

[hooks]
postinstall = "rust-script scripts/vendor-releases.rs"

[env]
TYPST_PACKAGE_PATH = "{{config_root}}/vendor/typst"
```

`TYPST_PACKAGE_PATH` wijst naar `vendor/typst`. `@preview`-packages blijven uit de cache komen. Een repo met twee packages (firda-template en projectdocumentatie) werkt ook, omdat de hook beide in dezelfde `vendor/typst/local/` zet.

Getest op Linux met mise 2026.12.7 en Typst 0.15.1, met nagebootste assets in deze indeling: de hook kopieerde firda-template, projectdocumentatie en firda-css naar `vendor/`, en een document dat beide Typst-packages importeert compileerde. De echte assets zijn nog niet uitgebracht. macOS en Windows zijn niet getest.

## Voorbeeld: CSS-template

```toml
[tools]
"github:fornwall/rust-script" = "0.36.0"
"github:Firda-Sneek/template.firda-css" = { version = "0.1.0", asset_pattern = "firda-css-*.tar.gz" }

[hooks]
postinstall = "rust-script scripts/vendor-releases.rs"
```

De hook zet de release in `vendor/firda-css/`. Een site of build verwijst naar die map, of kopieert de bestanden naar de build-map. Een vaste kopie in git is niet meer nodig.

Sites met eigen CSS die van template.firda-css is afgeleid, zoals software-developer en tool.opendag-quiz, gebruiken de release-CSS als basis en houden hun eigen aanvullingen.

## Een versie bijwerken

1. Kijk welke release van de afhankelijkheid je wilt gebruiken.
2. Pas de versie in `mise.toml` aan, met een exacte versie.
3. Draai `mise install`. De hook werkt `vendor/` bij.
4. Pas zo nodig de imports aan, bijvoorbeeld `@local/firda-template:0.3.2`.

## Eisen aan releases

- Elke versie die een andere repo gebruikt, heeft een release met een asset, gemaakt door de release-workflow.
- Het asset bevat de fonts die nodig zijn (Work Sans, Libertinus Serif; beide SIL OFL). Larken wordt nooit meegeleverd.
- Voor Typst-packages heeft het asset de indeling `local/<naam>/<versie>/`.
- Tags en releases maakt Sven.
