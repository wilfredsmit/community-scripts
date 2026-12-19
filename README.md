# community-scripts

Scripts voor Proxmox VE, gebouwd op de engine van [community-scripts](https://github.com/community-scripts/core).
Dit is geen officiële community-scripts-repository.

| Script | Wat het installeert |
|---|---|
| `platenkast` | [Platenkast](https://github.com/wilfredsmit/platenkast): je CD's, LP's en MP3's met gegevens van Discogs |

## Platenkast installeren

Draai dit als root in de shell van de Proxmox-host:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/wilfredsmit/community-scripts/main/ct/platenkast.sh)"
```

Het script meldt eerst *UNOFFICIAL SOURCE*, omdat het niet uit de officiële repository komt. Kies *Continue*;
*Cancel* staat standaard geselecteerd.

Daarna maakt het een LXC aan en bouwt het de nieuwste release van Platenkast. Dat bouwen duurt enkele minuten.
De juiste Rust-versie wordt daarvoor opgehaald bij rust-lang.org.
Na afloop staat de app op `http://<ip-adres>:8080`. Open die meteen: de eerste bezoeker kiest het wachtwoord.

Standaardinstellingen van de container:

| Instelling | Waarde |
|---|---|
| Besturingssysteem | Debian 13 |
| CPU | 2 cores |
| Geheugen | 2048 MB |
| Schijf | 8 GB |
| Type | unprivileged |

### Discogs-token

Voor zoeken en toevoegen is een token nodig: discogs.com → Settings → Developers → *Generate new token*.
Zet het na de installatie in de container in `/etc/platenkast.env`:

```
DISCOGS_TOKEN=jouw_token
```

en herstart de service:

```bash
systemctl restart platenkast
```

Je kunt het token ook direct bij de installatie meegeven. Het komt dan wel in je shellgeschiedenis te staan:

```bash
var_discogs_token=jouw_token bash -c "$(curl -fsSL https://raw.githubusercontent.com/wilfredsmit/community-scripts/main/ct/platenkast.sh)"
```

## Platenkast updaten

Draai in de container:

```bash
update
```

Dit installeert de nieuwste release van Platenkast, als die er is. Je instellingen en collectie blijven staan.
Start de nieuwe versie niet goed, dan komt de vorige vanzelf terug. Zelf terug naar de vorige versie:

```bash
/opt/platenkast/deploy/terug.sh
```

## Platenkast verwijderen

Verwijder de container in Proxmox, of alleen de app:

```bash
/opt/platenkast/deploy/uninstall.sh
```

Je collectie en instellingen blijven dan staan. Alles over beheer staat in de
[documentatie van Platenkast](https://github.com/wilfredsmit/platenkast/blob/main/docs/INSTALL.md).

## Bestanden in de container

| Pad | Inhoud |
|---|---|
| `/etc/platenkast.env` | Discogs-token en luisteradres |
| `/var/lib/platenkast` | database, hoezen en back-ups |
| `/usr/local/lib/platenkast` | de vorige versie |
| `/opt/platenkast` | broncode, wordt bij elke update vervangen |

## Indeling van deze repository

- `ct/`: draait op de Proxmox-host, maakt de container aan en regelt updates
- `install/`: draait in de container en installeert de app

## Licentie

GPL-3.0, zie [LICENSE](LICENSE).
