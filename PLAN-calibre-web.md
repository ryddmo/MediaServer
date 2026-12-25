# Plan: Calibre-Web på NAS:en (inte byggt än)

Status: **förslag, väntar på två beslut** (se sist). Inget är ändrat i
`docker-compose.yml` eller på NAS:en ännu. Syfte: låta Onyx Boox Go 7 ladda ner
e-böcker från NAS:en via OPDS. Togs fram med `nas-arkitekt` 2026-12-25.

## Ändringen

En ny tjänst i `docker-compose.yml`, byggd på samma sätt som Prowlarr, Sonarr och
de andra:

```yaml
  calibre-web:
    image: lscr.io/linuxserver/calibre-web:latest
    container_name: calibre-web
    networks:
      - media
    labels:
      - com.centurylinklabs.watchtower.enable=true
    ports:
      - "8083:8083"
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - /volume2/docker/appdata/calibre-web:/config
      - /volume1/Media/Books:/books
    restart: unless-stopped
```

(Om vi väljer Calibre-Web Automated byts image och volymer, se beslut 1.)

- **Böckerna ligger i `/volume1/Media/Books`**, bredvid Movies och TV, med samma ägare
  och rättigheter (`ryddmo:admin`, `g+w`, se gotcha #6 i `SETUP.md`). Varken Jellyfin
  eller Plex läser in mappen om den inte läggs till som bibliotek.
- **Bara på hemnätverket**: `http://192.168.86.51:8083`, ingen port öppnas mot
  internet. Samma upplägg som resten av stacken.
- **Watchtower** uppdaterar den automatiskt tack vare etiketten, med notis i
  `ugreen-docker-updates`.
- **VPN-skyddet för qBittorrent påverkas inte.** Tjänsten har inget med
  gluetun/qBittorrent att göra, och de containrarna behöver inte startas om. Bara den
  nya startas: `docker compose up -d calibre-web`.

## Så laddar Boox:en ner böcker

- **Via OPDS**: `http://192.168.86.51:8083/opds`, inloggning med ett
  Calibre-Web-konto. Det är inte bekräftat att Boox egen bokbutik eller bibliotek stöder
  egna OPDS-adresser, så det måste testas på plattan. Om det inte fungerar: installera
  **KOReader**, som har bra OPDS-stöd och fungerar fint på e-bläck.
- **Via webbläsaren**: öppna Calibre-Web i Boox webbläsare och tryck på Ladda ner. Det
  fungerar alltid.
- **Bara hemma**: utanför hemnätverket fungerar det inte förrän fjärråtkomst via
  Tailscale finns (öppen punkt i `SETUP.md`).

## Säkerhet

- Calibre-Web startar med `admin` / `admin123`. Byt lösenordet direkt vid första
  inloggningen. Stefan gör det själv i webbläsaren, så att lösenordet aldrig hamnar i en
  chatt (beslut #5 i `nas-arkitekt`).
- Skapa ett vanligt konto som Boox:en använder för OPDS, utan admin-rättigheter.

## Hur böcker kommer in

Manuell uppladdning i webbgränssnittet, eller filer i mappen. **Inte Readarr**: projektet
lades ner 2025, och just DRM-fria e-böcker är svårt att automatisera på ett lagligt sätt.
Bra gratiskällor: Projekt Runeberg och Standard Ebooks.

## Verifiering (hela vägen, inte bara att containern startar)

1. Containern kör och startar inte om sig själv om och om igen
   (`docker inspect calibre-web --format '{{.RestartCount}}'`).
2. Inloggningen fungerar och admin-lösenordet är bytt.
3. Ladda upp en EPUB, till exempel Gösta Berlings saga från Projekt Runeberg.
4. Kontrollera med `curl` och OPDS-kontot att `/opds` listar boken.
5. Ladda ner boken på Boox:en via OPDS och öppna den i NeoReader.

## Efteråt

- Lägg till Calibre-Web i tjänstetabellen i `SETUP.md` och i ett eget avsnitt för
  tjänsten, och ta bort den här filen.
- Lägg till `calibre-web` i containerlistan i `.claude/skills/nas-underhall/SKILL.md`, så
  att hälsokontrollen tar med den.
- Uppdatera minnet om stacken.

## Beslut som återstår

1. **Vanliga Calibre-Web eller Calibre-Web Automated?**
   - *Calibre-Web Automated (rekommenderas)*: skapar biblioteket automatiskt och har en
     mapp där filer som läggs i importeras och konverteras av sig själva. Passar bäst
     när man börjar från noll. Nackdel: ett community-projekt, inte en linuxserver-image
     som resten av stacken.
   - *Vanliga Calibre-Web*: kräver ett befintligt Calibre-bibliotek (`metadata.db`).
     Enklast om det finns ett Calibre-bibliotek på datorn att kopiera dit, annars måste
     en tom databas skapas en gång.
2. **Finns det redan e-böcker någonstans** (till exempel ett Calibre-bibliotek på Macen),
   och är `/volume1/Media/Books` rätt plats för dem?

Nästa steg när besluten är tagna: skriv in ändringen i `docker-compose.yml`, och gör
sedan driftsättningen på NAS:en steg för steg (SSH till `ugreen` behöver godkännas i
1Password).
