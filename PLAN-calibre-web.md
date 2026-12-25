# Plan: e-böcker och manga på NAS:en (Calibre-Web och/eller Kavita, inte byggt än)

Status: **förslag, väntar på beslut** (se sist). Inget är ändrat i
`docker-compose.yml` eller på NAS:en ännu. Syfte: låta Onyx Boox Go 7 ladda ner
e-böcker från NAS:en via OPDS, och på sikt även läsa manga. Calibre-Web-delen togs fram
med `nas-arkitekt` 2026-12-25. Kavita lades till samma dag, när det blev klart att manga
också ska fungera. Se avsnittet om Kavita längre ner. Det kan ändra hela valet.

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
- Lägg till `kavita` och/eller `calibre-web` i containerlistan i `.claude/skills/nas-underhall/SKILL.md`, så
  att hälsokontrollen tar med den.
- Uppdatera minnet om stacken.

## Kavita (för manga, och kanske för böckerna också)

Calibre-Web är byggt för e-böcker och hanterar manga dåligt: serier, volymer och kapitel
blir en platt lista med "böcker". **Kavita** är byggt för serier, alltså manga, serier och
tecknade serier, men läser också EPUB och PDF. **Kavita ensamt kan därför täcka både
böckerna och mangan**, och då behövs Calibre-Web inte alls. Det är huvudfrågan i beslut 0
nedan.

### Tjänsten

```yaml
  kavita:
    image: lscr.io/linuxserver/kavita:latest
    container_name: kavita
    networks:
      - media
    labels:
      - com.centurylinklabs.watchtower.enable=true
    ports:
      - "5000:5000"
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - /volume2/docker/appdata/kavita:/config
      - /volume1/Media/Manga:/data/manga
      - /volume1/Media/Books:/data/books
    restart: unless-stopped
```

- Linuxserver-image, alltså samma familj som resten av stacken. Samma upplägg också:
  `media`-nätverket, bara hemnätverket (`http://192.168.86.51:5000`), Watchtower-etikett,
  PUID/PGID `1000`/`10`.
- Port 5000 krockar inte med någon befintlig tjänst.
- Inte kopplat till gluetun eller qBittorrent. Bara `docker compose up -d kavita` behövs.

### Mappstruktur för manga (Kavita är petig med den)

Kavita läser in en serie per mapp. Volym- och kapitelnummer måste finnas i filnamnet:

```
/volume1/Media/Manga/
└── One Piece/
    ├── One Piece Vol. 01.cbz
    ├── One Piece Vol. 02.cbz
    └── One Piece Ch. 1001.cbz
```

- Formaten är `.cbz`, `.cbr`, `.cb7`, `.zip`, `.rar`, `.epub` och `.pdf`. CBZ är säkrast.
- I Kavita skapar man ett bibliotek av typen **Manga** för `/data/manga` och ett av typen
  **Book** för `/data/books`.
- Läsriktningen höger-till-vänster ställs in i Kavitas läsinställningar.

### Säkerhet

- **Ingen standardinloggning.** Det första kontot som skapas i webbgränssnittet blir
  admin. Gör det direkt efter första start, så att ingen annan på nätverket hinner före.
- **OPDS-adressen innehåller en personlig API-nyckel**
  (`http://192.168.86.51:5000/api/opds/<nyckel>`). Den gäller som ett lösenord. Stefan
  kopierar den själv från sin användarprofil i Kavita till plattan, och den ska aldrig
  klistras in i en chatt (beslut #5 i `nas-arkitekt`).
- Skapa ett vanligt konto för Boox:en, utan admin-rättigheter, och använd det kontots
  OPDS-adress.

### Läsa manga på Boox Go 7

Go 7 har en svartvit skärm på 7 tum. Det passar manga bra eftersom den mesta mangan är
svartvit, men uppslag över två sidor blir små. Tre sätt att läsa:

- **Mihon** (efterföljaren till Tachiyomi): har ett tillägg för Kavita. Det ger bäst
  serievy och synkar läsläget med Kavita. Mihon finns inte i Google Play och installeras
  från projektets egen sida eller F-Droid.
- **KOReader via OPDS**: laddar ner CBZ-filer och läser dem offline. Den fungerar bra på
  e-bläck.
- **Kavitas egen läsare i webbläsaren**: inget att installera, men den är segare på
  e-bläck och kräver att plattan är på hemnätverket.

### Hur mangan kommer in

Filerna läggs manuellt i mappstrukturen ovan. Inget i Arr-stacken hämtar manga (Sonarr
gör det inte), och det ingår inte i den här planen.

### Verifiering

1. Containern kör och startar inte om sig själv om och om igen.
2. Admin-kontot är skapat, och ett vanligt konto för Boox:en finns.
3. Lägg en test-CBZ i `/volume1/Media/Manga/<Serie>/` och se att Kavita hittar den
   som en serie med rätt volym.
4. Lägg en EPUB i `/volume1/Media/Books/` och se att den dyker upp i Book-biblioteket.
5. Läs mangan på Boox:en (Mihon eller KOReader), och ladda ner EPUB:en via OPDS och öppna
   den i NeoReader.

## Beslut som återstår

0. **Bara Kavita, eller Kavita plus Calibre-Web?**
   - *Bara Kavita (rekommenderas)*: en tjänst för både böcker och manga, ingen
     standardinloggning, och en linuxserver-image. Nackdelen är att Kavita är sämre än
     Calibre på att redigera metadata för böcker och inte konverterar mellan format. Det
     spelar liten roll för EPUB på Boox:en.
   - *Båda*: Calibre-Web för böckerna (bättre metadata, konvertering, ett riktigt
     Calibre-bibliotek) och Kavita för mangan. Två tjänster att underhålla. Välj det om du
     redan har ett Calibre-bibliotek du bryr dig om.

   Väljs bara Kavita gäller beslut 1 nedan inte, och avsnitten om Calibre-Web ovan kan
   strykas.

1. **Vanliga Calibre-Web eller Calibre-Web Automated?** (bara om Calibre-Web är med)
   - *Calibre-Web Automated (rekommenderas)*: skapar biblioteket automatiskt och har en
     mapp där filer som läggs i importeras och konverteras av sig själva. Passar bäst
     när man börjar från noll. Nackdel: ett community-projekt, inte en linuxserver-image
     som resten av stacken.
   - *Vanliga Calibre-Web*: kräver ett befintligt Calibre-bibliotek (`metadata.db`).
     Enklast om det finns ett Calibre-bibliotek på datorn att kopiera dit, annars måste
     en tom databas skapas en gång.
2. **Finns det redan e-böcker någonstans** (till exempel ett Calibre-bibliotek på Macen),
   och är `/volume1/Media/Books` rätt plats för dem? Samma fråga gäller manga och
   `/volume1/Media/Manga`.

Nästa steg när besluten är tagna: skriv in ändringen i `docker-compose.yml`, och gör
sedan driftsättningen på NAS:en steg för steg (SSH till `ugreen` behöver godkännas i
1Password).
