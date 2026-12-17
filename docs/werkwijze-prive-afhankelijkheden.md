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
7. **`mise.lock` in git.** Elke repo die een privé-release gebruikt, commit `mise.lock` naast `mise.toml`. Zie "mise.lock".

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
- Hij controleert dat de tag gelijk is aan de versie van de repo: bij een Typst-package `version` in `typst.toml`, bij template.firda-css de bovenste versie in `CHANGELOG.md`. Klopt dat niet, dan stopt hij met een fout.
- Hij accepteert tags met en zonder `v`: template.firda-typst gebruikt `v0.3.2`, template.firda-css gebruikt `0.1.0` en straks `0.2.0`. De versie in de assetnaam en in de package-map heeft nooit een `v`.
- Hij bouwt het asset, maakt er een `.sha256`-bestand naast en hangt beide aan de release.

Eisen aan de workflow:

- **Actions vastgezet op een commit-SHA**, met de versie als commentaar, bijvoorbeeld `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`. Geen `@v7` of `@main`.
- **Minimale `permissions`.** Bovenaan `permissions: contents: read`. Alleen de job die het asset uploadt krijgt `permissions: contents: write`, en die job draait alleen bij `release` en `workflow_dispatch`.
- **`.sha256`-bestand** naast het asset, bijvoorbeeld `firda-template-typst-0.3.2.tar.gz.sha256`, zodat een consumer het gedownloade asset kan controleren.
- **Controle tag == versie**, zoals hierboven.

Dit geldt voor template.firda-typst, template.firda-css en curriculum.projectdocumentatie. Tags en releases maakt Sven.

Voor Typst-packages heeft het asset deze indeling:

```text
<naam>-typst-<versie>.tar.gz
  <naam>-typst-<versie>/
    local/
      <packagenaam>/
        <versie>/
          typst.toml
          lib.typ
          ...
```

mise haalt de bovenste map er zelf af, zodat de installatiemap begint met `local/`. Typst zoekt een lokaal package in `<package-path>/local/<naam>/<versie>/`. De versie in de mapnaam moet gelijk zijn aan `version` in `typst.toml`, anders geeft Typst `package manifest contains mismatched version`.

Voor template.firda-css bevat het asset de CSS, het logo, de fonts (woff2) en de licenties.

Assetnamen:

| Repo | Asset | `.sha256`-bestand | `asset_pattern` in `mise.toml` |
| --- | --- | --- | --- |
| template.firda-typst | `firda-template-typst-<versie>.tar.gz` | `firda-template-typst-<versie>.tar.gz.sha256` | `firda-template-typst-*.tar.gz` |
| template.firda-css | `firda-template-css-<versie>.tar.gz` | `firda-template-css-<versie>.tar.gz.sha256` | `firda-template-css-*.tar.gz` |
| curriculum.projectdocumentatie | `projectdocumentatie-typst-<versie>.tar.gz` | `projectdocumentatie-typst-<versie>.tar.gz.sha256` | `projectdocumentatie-typst-*.tar.gz` |

Deze assets bestaan nog niet. Release v0.3.2 van template.firda-typst heeft nu alleen `firda-template-0.3.2.tar.gz`, met de package-bestanden in de hoofdmap. Release 0.1.0 van template.firda-css heeft geen asset. De voorbeelden hieronder werken pas als Sven de releases met de nieuwe assets heeft gepubliceerd.

## Hook en vendor/

Na `mise install` draait de postinstall-hook `rust-script scripts/vendor-releases.rs`. Het script leest uit `[tools]` welke `github:Firda-Sneek/...`-releases vastgezet zijn, vraagt met `mise where` waar ze staan en kopieert ze:

- een Typst-package naar `vendor/typst/local/<naam>/<versie>/`;
- iets anders, zoals template.firda-css, naar `vendor/<naam zonder prefix>/`, dus `vendor/firda-css/`.

Of een release een Typst-package is, bepaalt het script aan `asset_pattern`: bevat die `-typst-`, dan is het een Typst-package. Zonder `asset_pattern` kijkt het of de installatiemap `local/` heeft. Gebruik daarom altijd de `asset_pattern` uit de tabel hierboven.

Wat het script doet:

- Het leest beide vormen in `[tools]`: `"github:Firda-Sneek/..." = ...` en de tabelvorm `[tools."github:Firda-Sneek/..."]`.
- Het ruimt eerst op: `vendor/typst` en de map van elke niet-Typst-release worden leeggemaakt voordat het kopieert. Ook `vendor/firda-css` verdwijnt als template.firda-css niet meer in `mise.toml` staat. Andere mappen in `vendor/` blijven staan.
- Het stopt met exitcode 1 en een foutmelding als een vastgezette release niet geïnstalleerd is (`mise where` faalt, of geeft een andere versie), als een Typst-asset geen `local/` heeft, als een afhankelijkheid geen versie heeft, of bij een onbekend argument.
- Met `--check` kopieert het niets. Het vergelijkt de inhoud van `vendor/` met de vastgezette releases en stopt met exitcode 1 als er iets verschilt, ontbreekt of verouderd is.

### Eén bron voor het script

De canonieke versie staat in deze repo: [`scripts/vendor-releases.rs`](../scripts/vendor-releases.rs). Elke repo neemt dit bestand **ongewijzigd** over als `scripts/vendor-releases.rs`. `rust-script` staat als mise-tool in `mise.toml`. Zet `/vendor/` in `.gitignore`.

SHA-256 van de canonieke versie in deze PR:

```text
e4f36ee340da28338bcb7c3aaf1f9154c29ebd995dfbb220ffa5e5d91a9df72c  scripts/vendor-releases.rs
```

Controleer in CI, en lokaal als je twijfelt, dat de kopie gelijk is aan de canonieke versie:

```sh
echo "e4f36ee340da28338bcb7c3aaf1f9154c29ebd995dfbb220ffa5e5d91a9df72c  scripts/vendor-releases.rs" | sha256sum -c -
```

Of vergelijk met het bestand uit deze repo, op een vastgezette commit:

```sh
curl -fsSL https://raw.githubusercontent.com/Firda-Sneek/.github/<commit>/scripts/vendor-releases.rs | sha256sum
```

### Een mislukte hook valt niet op

De hook draait bij `mise install`, ook als alle tools al geïnstalleerd zijn. `mise install` heeft geen `mise activate` nodig. Als de hook faalt, geeft mise **alleen een waarschuwing**; `mise install` kan dan toch met exitcode 0 eindigen. Daarom draait CI na `mise install` altijd:

```sh
mise install
mise exec -- rust-script scripts/vendor-releases.rs --check
```

`mise exec --` zet de tools van de repo, dus ook `rust-script`, op `PATH`. Dat is nodig als mise niet geactiveerd is, zoals in CI. Faalt `--check`, dan faalt de CI-stap. Lokaal draai je hetzelfde commando als je twijfelt of `vendor/` klopt, bijvoorbeeld na een waarschuwing van mise.


## CI: toegang tot de privé-releases

Op je eigen pc gebruikt mise je login van `gh`. CI heeft geen `gh`-login. Daarom is er het organisatie-secret `FIRDA_RELEASES_TOKEN` (besluit van Sven, 15 december 2026, 10:12):

- een fine-grained token met resource owner **Firda-Sneek**;
- alleen **Contents: read-only**;
- alleen toegang tot de template-repo's (template.firda-typst en template.firda-css), later ook curriculum.projectdocumentatie.

Sven beheert dit secret.

mise leest een GitHub-token uit meerdere bronnen en gebruikt de eerste die een token heeft. Voor github.com is de volgorde volgens de mise-documentatie (2026.12): `MISE_GITHUB_TOKEN`, dan `GITHUB_API_TOKEN`, dan `GITHUB_TOKEN`, en daarna onder andere `gh`. Geef het secret daarom door als **`MISE_GITHUB_TOKEN`**. Dan wint het van de standaard `GITHUB_TOKEN` van de workflow, die alleen bij de eigen repo kan. Getest op de box met mise 2026.12.7 en `mise token github`: met beide variabelen gezet koos mise `MISE_GITHUB_TOKEN`.

Voorbeeld van een CI-workflow in een consumer-repo:

```yaml
name: Vendor

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  vendor:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: jdx/mise-action@409a78585f16b1cb5a75497118d8054c35839b01 # v5.6.2
        with:
          install: false

      - name: Kopie van het script is de canonieke versie
        run: echo "e4f36ee340da28338bcb7c3aaf1f9154c29ebd995dfbb220ffa5e5d91a9df72c  scripts/vendor-releases.rs" | sha256sum -c -

      - name: Releases installeren en vendor/ controleren
        env:
          MISE_GITHUB_TOKEN: ${{ secrets.FIRDA_RELEASES_TOKEN }}
        run: |
          mise lock --check
          mise install --locked
          mise exec -- rust-script scripts/vendor-releases.rs --check
```

- De actions staan vast op een commit-SHA, en de workflow heeft alleen `contents: read`.
- `install: false` zorgt dat `jdx/mise-action` mise alleen installeert. Het installeren gebeurt daarna in de stap die het token krijgt.
- Het token staat alleen als `env` van die ene stap, uit het secret. Het staat **nooit** in de repo, in `mise.toml` of in `[env]`. Print het niet, en gebruik `mise token github` alleen om te zien welke bron mise kiest.
- Bij een pull request uit een fork geeft GitHub geen secrets mee. Zo'n run kan de privé-releases niet ophalen.
- `mise lock --check` en `mise install --locked`: zie hieronder.

## mise.lock

`mise.lock` legt per tool de exacte versie vast, en voor de `github:`-backend per platform de download-URL en de SHA-256-checksum van het asset. Zo installeert iedereen, ook CI, precies hetzelfde asset, en valt het op als een asset achteraf vervangen wordt.

Volgens de mise-documentatie (2026.12) en getest op de box met mise 2026.12.7:

- **Aanzetten.** `[settings] lockfile = true` in `mise.toml` laat mise `mise.lock` aanmaken en bijwerken. Zonder die instelling werkt mise een bestaande `mise.lock` wel bij, maar maakt het geen nieuwe. `mise lock` maakt het bestand ook aan.
- **Platforms.** Een nieuwe `mise.lock` krijgt de gangbare platforms. Met `mise lock --platform linux-x64,linux-arm64,macos-arm64,macos-x64,windows-x64` leg je de platforms vast die gebruikt worden. Een privé-release-asset is voor alle platforms hetzelfde, dus de URL en checksum zijn per platform gelijk.
- **Checksums.** Voor `github:` legt mise per platform de URL en een `sha256:`-checksum vast.
- **Installeren.** `mise install --locked` installeert alleen wat in `mise.lock` staat en controleert de checksum. `mise lock --check` controleert zonder iets te downloaden of `mise.lock` bij `mise.toml` past.
- **Globale tools.** `mise install --locked` controleert standaard ook tools uit je globale mise-configuratie. Staan die niet in `mise.lock`, dan faalt het, ook als de repo zelf klopt. `MISE_LOCKED_SCOPES=project` beperkt de controle tot de repo. Die instelling kan alleen globaal of via de omgeving.

Getest met de publieke tool `github:BurntSushi/ripgrep` 15.1.0 en met de privé-repo `github:Firda-Sneek/template.firda-typst` 0.3.2 (het huidige asset `firda-template-0.3.2.tar.gz`, met de gh-login van de box):

| Situatie | Resultaat |
| --- | --- |
| `mise lock` met vijf platforms | `mise.lock` met per platform URL en `sha256:`-checksum |
| `mise install --locked` met kloppende `mise.lock` | exit 0 |
| checksum in `mise.lock` veranderd | `mise install --locked` en gewone `mise install` falen met "Checksum mismatch" (exit 1), ook bij de privé-repo |
| platform van deze pc ontbreekt in `mise.lock` | `mise install --locked` faalt (exit 1); gewone `mise install` vult het platform aan |
| versie in `mise.toml` gewijzigd | `mise install --locked` en `mise lock --check` falen (exit 1) |
| `asset_pattern` in `mise.toml` gewijzigd | `mise install --locked` en `mise lock --check` falen (exit 1) |
| `mise lock --check` met een veranderde checksum | exit 0: deze controle downloadt niets en ziet een andere checksum niet |

`mise.lock` bevat geen token.

Zo zet een consumer-repo `mise.lock` op:

```sh
# in mise.toml, onder [settings]:
# lockfile = true
mise lock --platform linux-x64,linux-arm64,macos-arm64,macos-x64,windows-x64
git add mise.toml mise.lock
```

Daarna commit je `mise.lock` samen met `mise.toml`. Werk je een versie bij, draai dan `mise lock` opnieuw en commit de nieuwe `mise.lock`.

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
"github:Firda-Sneek/template.firda-css" = { version = "0.2.0", asset_pattern = "firda-template-css-*.tar.gz" }

[hooks]
postinstall = "rust-script scripts/vendor-releases.rs"
```

De hook zet de release in `vendor/firda-css/`. Een site of build verwijst naar die map, of kopieert de bestanden naar de build-map. Een vaste kopie in git is niet meer nodig.

Sites met eigen CSS die van template.firda-css is afgeleid, zoals software-developer en tool.opendag-quiz, gebruiken de release-CSS als basis en houden hun eigen aanvullingen.

## Een versie bijwerken

1. Kijk welke release van de afhankelijkheid je wilt gebruiken.
2. Pas de versie in `mise.toml` aan, met een exacte versie.
3. Draai `mise install`. De hook werkt `vendor/` bij.
4. Draai `mise lock` en commit de nieuwe `mise.lock`.
5. Controleer met `mise exec -- rust-script scripts/vendor-releases.rs --check` dat `vendor/` klopt.
6. Pas zo nodig de imports aan, bijvoorbeeld `@local/firda-template:0.3.2`.

## Eisen aan releases

- Elke versie die een andere repo gebruikt, heeft een release met een asset, gemaakt door de release-workflow.
- Het asset bevat de fonts die nodig zijn (Work Sans, Libertinus Serif; beide SIL OFL). Larken wordt nooit meegeleverd.
- Voor Typst-packages heeft het asset de indeling `local/<naam>/<versie>/`.
- Naast het asset staat een `.sha256`-bestand.
- De release-workflow voldoet aan de eisen onder "Release-workflow in de template-repo's".
- Tags en releases maakt Sven.
