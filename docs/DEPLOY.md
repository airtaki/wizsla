# Üzemeltetés a Pi-n

A Wizsla egy Raspberry Pi-n fut PM2 alatt, a `main` ágról, a `/opt/wizsla`
könyvtárból. Ez a leírás az első telepítést, a frissítést és a napi
üzemeltetést írja le. A példákban a gép neve és a felhasználó is `pi`, a
címek és a domain példa értékek; a sajátjaidra írd át őket.

A helyi hálózaton „élesnek” számító alkalmazások a `/opt/<alkalmazás>` alatt
vannak (az FHS szerint ez a helye az önállóan telepített alkalmazásoknak). A
`/opt` a root tulajdonában marad, csak az alkalmazások mappái a felhasználóéi.

## Előfeltételek

- Node 24 (a `.nvmrc` szerint; a telepítő szkript ellenőrzi), nvm-mel:
  `nvm install 24 && nvm alias default 24`.
- `git`, `curl`, PM2 és `pm2-logrotate`.
- `build-essential`: a `better-sqlite3` ha nem talál előre fordított
  binárist, ezzel fordítja le magát.

### Node-verzió és PM2

Ha a PM2 háttérfolyamatát a `pm2-pi.service` a rendszer (régebbi) Node-jával
indítja, és ugyanez más alkalmazásokat is futtat, a Wizsla ettől függetlenül
azon a Node-on fut, amelyikkel a `deploy.sh` futott (nvm, 24): az
`ecosystem.config.cjs` ennek az útvonalát adja meg értelmezőként. A
`/health` válasz `node` mezője mutatja, min fut ténylegesen; ha eltér, a
szkript figyelmeztet. nvm-es Node-frissítés után a szkript magától átállítja
a Wizslát az új Node-ra.

## Első telepítés

```bash
sudo install -d -o pi -g pi /opt/wizsla
git clone https://github.com/airtaki/wizsla.git /opt/wizsla
cd /opt/wizsla
git checkout main
cp .env.example .env
nano .env        # NODE_ENV=production, PORT=3200, a többi maradhat
./scripts/deploy.sh
```

Ha a Pi vezetékesen és Wi-Fin is a hálózaton van, az izzók viszont csak a
Wi-Fi hálózatban (a példában `192.168.1.0/24`), az alapértelmezett
`255.255.255.255` broadcast a vezetékes kapcsolaton menne ki. Ilyenkor a
`.env`-ben a Wi-Fi hálózat broadcast címe szerepel:

```bash
WIZ_BROADCAST_ADDRESS=192.168.1.255
```

A szkript telepíti a függőségeket, létrehozza az adatbázist
(`/opt/wizsla/data/wizsla.db`), lefordítja a kódot, elindítja PM2 alatt
`wizsla` néven, és megvárja, amíg a `/health` válaszol.

Ezután az első admin kulcs:

```bash
cd /opt/wizsla && npm run cli -- apikey:create --name "Admin" --level admin
```

A kulcsot tedd el (jelszókezelőbe). A webapp a `http://pi:3200/` címen
érhető el (a `/app`-ra irányít), ezzel a kulccsal lehet belépni; a HTTPS
beállítása után (lásd lent) a `https://wizsla.example.com/app/` címen. A
Beállítások → Izzók oldalon a „Felderítés” felveszi az izzókat, utána
szobákba sorolhatók. Az API a Swagger UI-ban is kipróbálható:
`http://pi:3200/docs`.

A Pi újraindítása után is elindul, ha a PM2 rendszerszolgáltatásként fut
(`pm2 startup`); a szkript `pm2 save`-et futtat.

## HTTPS: `https://wizsla.example.com/app/`

Az iPhone-on a főképernyős webapphoz és a service workerhez HTTPS kell, és így
az API-kulcs sem utazik titkosítatlanul a Wi-Fin. Az nginx adja, a Wizsla
elé. A Wizsla csak otthonról érhető el, kívülről semmilyen úton.

- A `wizsla.example.com` a Pi Wi-Fi-címére (a példában `192.168.1.10`)
  mutat, a nyilvános DNS-ben és a helyi DNS-ben (pl. Pi-hole) is. Kívülről
  ez a cím semmit nem ér el.
- Az nginx csak ezen a címen szolgálja ki a Wizslát. Ha a router valamit
  továbbít a Pi-re az internetről, az a vezetékes címre (`192.168.0.10`)
  érkezik, így ide nem jut el. Második védővonalként csak az otthoni
  hálózatból (`192.168.0.0/23`) fogad kérést.
- A tanúsítvány Let's Encrypt, DNS-ellenőrzéssel. A 80-as port nem kell
  hozzá. Ha a DNS-szolgáltatónak van API-ja, a certbot DNS-pluginjával a
  megújítás automatikus; ha nincs, kézi (lent).
- A Pi-n futó többi nginx-oldalhoz nem kell nyúlni.

### DNS

- A DNS-szolgáltatónál: `wizsla.example.com` A-rekord → `192.168.1.10`.
- A helyi DNS-ben ugyanez helyi rekordként (Pi-hole: Local DNS → DNS
  Records), hogy internetkimaradáskor is feloldható legyen.

A Pi Wi-Fi-címének fixnek kell maradnia (DHCP-foglalás vagy statikus cím).

### Tanúsítvány

```bash
sudo certbot certonly --manual --preferred-challenges dns -d wizsla.example.com --deploy-hook 'systemctl reload nginx'
```

A certbot kiír egy TXT-rekordot (`_acme-challenge.wizsla.example.com` és egy
hosszú érték), és megvárja az Entert; ezzel nem kell sietni. Vedd fel a
rekordot a szolgáltatónál. Ha a felület a domaint magától hozzáfűzi a
névhez, a név csak `_acme-challenge.wizsla`. Entert csak akkor nyomj, ha a
domain összes névszerverén látszik az érték. Ellenőrzés egy másik
terminálban (`dnsutils` csomag):

```bash
for ns in $(dig +short NS example.com); do echo "$ns: $(dig +short TXT _acme-challenge.wizsla.example.com @$ns)"; done
```

Ha egy szerveren üres, várj, és futtasd újra: a szolgáltató felülete és a
másodlagos névszerverek késve frissülhetnek. Ha az Enter túl korán jön, a
Let's Encrypt `NXDOMAIN` hibát ad; ilyenkor a parancs újraindítható, és új
értéket kér ugyanarra a névre.

A kiadás után a TXT-rekord törölhető.

**Megújítás:** ugyanez a parancs; a certbot megkérdezi, megújítsa-e, és új
TXT-értéket ad. A tanúsítvány 90 napig érvényes (a Let's Encrypt ezt 2027-től
64, 2028-tól 45 napra rövidíti), és lejárat előtt nem küld e-mailt, ezért az
Uptime Kuma figyeli (lent). A certbot időzítője a lejárat közeledtével
magától is megpróbálja megújítani; kézi tanúsítványnál ez hibával végződik a
naplóban (`/var/log/letsencrypt/`), a többi tanúsítvány megújítását nem
zavarja.

### nginx

```bash
cd /opt/wizsla
sudo cp deploy/nginx/wizsla.conf /etc/nginx/sites-available/wizsla
sudo nano /etc/nginx/sites-available/wizsla   # a saját név, cím és hálózat
sudo ln -s /etc/nginx/sites-available/wizsla /etc/nginx/sites-enabled/wizsla
sudo nginx -t && sudo systemctl reload nginx
```

Másolat, nem link az `/opt`-ba: az nginx beállításai a root kezében
maradnak. Ha a Wizsla `PORT`-ja nem 3200, a fájlban is írd át.

### Ellenőrzés

- Telefonon, otthoni Wi-Fin: `https://wizsla.example.com/app/` → a Wizsla
  bejelentkezése.
- A Pi-n: `curl -s https://wizsla.example.com/health` → a Wizsla JSON-ja.
- Telefonon, mobilneten (Wi-Fi kikapcsolva): a `https://wizsla.example.com`
  nem tölt be.

### Uptime Kuma: a tanúsítvány lejárata

Új monitor:

- Típus: **HTTP(s)**, URL: `https://wizsla.example.com/health`
- **Certificate Expiry Notification** bekapcsolva

Alapból 21, 14 és 7 nappal a lejárat előtt szól (Beállítások →
Értesítések). Egyben azt is figyeli, hogy a Wizsla elérhető-e az nginx-en át.

### Utána: a Wizsla csak az nginx-en át

Ha a HTTPS működik, a Wizsla ne fogadjon közvetlen kapcsolatot a hálózatról.
A `.env`-ben:

```bash
HOST=127.0.0.1
```

majd `pm2 restart wizsla`. A `http://pi:3200` cím ezután a hálózatról nem
érhető el; az Uptime Kuma `127.0.0.1`-es `/health` monitora és az izzók
(UDP) nem érintettek.

### Más tanúsítványok a Pi-n

Az nginx a tanúsítványokat induláskor olvassa be. Ha a Pi-n más,
automatikusan megújuló Let's Encrypt-tanúsítvány is van, ez a hook megújítás
után újratölti az nginx-et:

```bash
printf '#!/bin/sh\nsystemctl reload nginx\n' | sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx
sudo chmod 755 /etc/letsencrypt/renewal-hooks/deploy/reload-nginx
```

## Frissítés

A `develop` ágon fejlesztünk; kiadáskor a `develop` a `main`-be kerül. Utána
a Pi-n:

```bash
/opt/wizsla/scripts/deploy.sh
```

Lépései: a `main` lehúzása (csak fast-forward), adatbázismentés a migrációk
előtt, `npm ci`, `npm run db:deploy`, `npm run build`, a webapp fordítása
(`web/`: `npm ci`, `npm run build`), `pm2 startOrReload`, `pm2 save`, végül a
`/health` megvárása. Ha a lehúzott változás magát a `deploy.sh`-t is
módosította, a szkript a lehúzás után az új változattal indul újra. Ha a
Pi-n helyi módosítás van a repóban, a szkript leáll, és nem ír felül semmit.

## Felügyelet (Uptime Kuma)

Új monitor:

- Típus: **HTTP(s) – Json Query**
- URL: `http://127.0.0.1:3200/health` (ugyanazon a Pi-n fut)
- Json Query: `status`, elvárt érték: `ok`
- Intervallum: 60 mp, újrapróbálkozás: 2 (a telepítéskori rövid újraindítás
  ne riasszon)

A `/health` API-kulcs nélkül elérhető, csak az adatbázist és a memóriát
nézi, izzót nem kérdez. Adatbázishiba esetén 503-mal és `"status": "error"`
-ral válaszol. Az offline izzók nem teszik hibássá (a lekapcsolt fali kapcsoló
normális állapot); a `bulbs.online` mezőre külön monitor is tehető.

```json
{
  "status": "ok",
  "version": "2.1.0",
  "node": "v24.22.3",
  "uptime": 3600,
  "database": "ok",
  "bulbs": { "total": 12, "online": 12 },
  "lastBackup": "2026-11-27T03:00:00.000Z"
}
```

## Naplók

```bash
pm2 logs wizsla             # élő napló
pm2 logs wizsla --lines 200
```

A `pm2-logrotate` forgatja a naplófájlokat. Minden vezérlő parancs egy sort
ír („Telefon → Konyha: {"on":true} (2/2 ok)”), és a `GET /commands`
végponton (admin) 90 napig visszakereshető. `LOG_FORMAT=json` esetén minden
sor egy JSON objektum (pl. `jq`-val szűrhető).

## Adatbázismentés

A szolgáltatás naponta ment a `/opt/wizsla/data/backups/` könyvtárba
(`VACUUM INTO`, futás közben is konzisztens), és a legutóbbi 14-et tartja meg
(`BACKUP_KEEP`). Kézzel: `npm run cli -- db:backup`.

Visszaállítás:

```bash
cd /opt/wizsla
pm2 stop wizsla
cp data/backups/wizsla-20261127-030000.db data/wizsla.db
pm2 start wizsla
```

A mentések ugyanazon az SD kártyán vannak; ha a kártya tönkremegy, velük
együtt vesznek el. Érdemes a `data/backups/` könyvtárat időnként egy másik
gépre is átmásolni.

## Prisma Studio a Pi-n

```bash
# a Pi-n:
cd /opt/wizsla && npm run db:studio
# a saját gépeden:
ssh -L 5555:localhost:5555 pi@pi
```

Majd a böngészőben `http://localhost:5555`.

## Hibaelhárítás

| Tünet                                           | Teendő                                                                        |
| ----------------------------------------------- | ----------------------------------------------------------------------------- |
| `pm2 list` szerint újra és újra indul           | `pm2 logs wizsla`: többnyire hibás `.env` (a hibás változót megnevezi)        |
| Egy izzó tartósan `online: false`               | áram van rajta? Ha igen: Felderítés (új IP-t kaphatott)                       |
| Felderítés nem talál izzót                      | `WIZ_BROADCAST_ADDRESS` a Wi-Fi hálózaté?                                     |
| `/health` 503                                   | `pm2 logs wizsla`; lemez megtelt? (`df -h`)                                   |
| `https://wizsla.example.com` otthon nem tölt be | `ping wizsla.example.com`: a Pi Wi-Fi-címét adja? Fent van a Wi-Fi-je?        |
| 403 a `wizsla.example.com`-on                   | a kérés nem az otthoni hálózatból jön (pl. VPN be van kapcsolva)              |
| 502 a `wizsla.example.com`-on                   | a Wizsla nem fut, vagy a `wizsla.conf` portja nem a `PORT`                    |
| Tanúsítványhiba a böngészőben                   | lejárt: megújítás (HTTPS → Tanúsítvány)                                       |
| `/app` 404, a naplóban „Not built”              | a webapp nem fordult le: `deploy.sh` újra (vagy `npm run --prefix web build`) |
