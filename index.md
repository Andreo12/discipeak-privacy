# DisciPeak — Politika privatnosti / Privacy Policy

Zadnje ažuriranje / Last updated: 2026-12-24 (v1.3.0)
Aplikacija / App: DisciPeak (`com.ganil.discipeak`)
Kontakt / Contact: glihaandreobusiness@gmail.com

---

## Bosanski

**Ukratko:** Treninzi, napredak i fotografije ostaju na tvom uređaju. Jedini podaci koji napuštaju uređaj su oni koje šalješ pri registraciji (e-mail adresa, ime i sedmični cilj), i to jednom, kao obavijest razvojnom timu.

### Podaci koje aplikacija čuva (lokalno na uređaju)
- Ime, "lični razlog" i e-mail adresa koje sam upišeš pri registraciji (lokalni profil).
- Sedmični cilj (broj dana treninga) i historija njegovih promjena, jezik, tema, postavke zvuka i vibracije.
- Tjelesna težina (kg) — **neobavezno** polje koje sam upišeš pri registraciji ili kasnije u galeriji/postavkama. Ostaje samo na uređaju, **nikad se ne šalje** i možeš je u svakom trenutku izbrisati ili ostaviti praznu.
- Evidencija treninga: datum i vrijeme početka, trajanje, vrsta (Standard/Express, uključujući vježbu i broj ponavljanja u Expressu), status validnosti.
- Rank, broj završenih sedmica, značke i historija ranka.
- Fotografije transformacije (početna fotografija i fotografije po nivoima) koje sam dodaš kamerom ili iz galerije. Čuvaju se u privatnoj memoriji aplikacije, aplikacija ih **nikad ne šalje** i privatne kopije **nisu dio sigurnosnih kopija**. Na Androidu 10+ slike snimljene kamerom spremaju se i u galeriju telefona (možeš isključiti u Postavkama); toj kopiji mogu pristupiti druge aplikacije i cloud backup, i ona ostaje nakon brisanja u aplikaciji.
- Privremeni tehnički snimak aktivnog treninga (vremenske oznake sistemskog sata i `elapsedRealtime`, broj restartovanja uređaja) koji služi samo za provjeru da trening nije prekinut ili izmanipulisan.

### Podaci koji se šalju pri registraciji
Kad se registruješ, aplikacija **jednom** pošalje obavijest razvojnom timu DisciPeak: e-mail adresu, ime, sedmični cilj, jezik aplikacije, verziju aplikacije i vrijeme registracije.
- Svrha: da tim zna da se pojavio novi korisnik (obavijest i evidencija registracija). Podaci se ne prodaju, ne koriste za oglase i ne dijele s trećim stranama.
- Pravni osnov: tvoja saglasnost, koju daješ potvrdom na ekranu registracije.
- Obrada: obavijest prima Google Apps Script web aplikacija vlasnika aplikacije; podaci se čuvaju u e-pošti i tabeli (Google Sheets) vlasnika, na Googleovim serverima.
- Brisanje: pošalji zahtjev na kontakt adresu iznad i podatke o registraciji brišemo.
- Treninzi, rank, fotografije i lični razlog se **ne šalju**.

### Dijeljenje
Sliku o novom nivou dijeliš samo kad pritisneš „Podijeli“ i sam izabereš aplikaciju. Na toj slici nisu tvoje fotografije.

### Šta aplikacija NE radi
- Nema lozinke ni korisničkog naloga na serveru: e-mail služi za registraciju i obavijest, ne za prijavu.
- Nema oglasa, analitike, praćenja ni biblioteka trećih strana koje šalju podatke.
- Ne pristupa lokaciji, kontaktima, mikrofonu ni zdravstvenim podacima. Ne traži dozvolu `CAMERA`: fotografija se snima u sistemskoj aplikaciji kamere, a aplikacija dobije samo tu jednu sliku.

### Dozvole
- `INTERNET`: samo za jednokratno slanje obavijesti o registraciji (vidi gore).
- `POST_NOTIFICATIONS`: prikaz notifikacije s odbrojavanjem i rezultatom treninga.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE`: da tajmer treninga nastavi raditi kad zaključaš ekran ili pređeš u drugu aplikaciju.
- `WAKE_LOCK`: da zvuk i vibracija na kraju treninga stignu na vrijeme.
- `VIBRATE`: vibracija pri promjeni faze i na kraju treninga.

### Sigurnosna kopija
Ako na uređaju imaš uključen Android Auto Backup, operativni sistem može kopirati lokalnu bazu aplikacije u tvoj Google nalog i vratiti je na novom uređaju. Fotografije transformacije su iz sigurnosne kopije isključene. Time upravlja Google i tvoje postavke uređaja, ne mi.

### Brisanje podataka
Podatke na uređaju brišeš u aplikaciji (Postavke → Resetuj napredak briše treninge, rank i značke; fotografije brišeš pojedinačno u galeriji), u postavkama Androida (Aplikacije → DisciPeak → Pohrana → Obriši podatke) ili deinstalacijom aplikacije. Podatke o registraciji koje smo primili brišemo na zahtjev.

### Djeca
Aplikacija nije namijenjena djeci mlađoj od 16 godina i ne prikuplja namjerno njihove podatke.

### Izmjene
Ako se ova politika promijeni, nova verzija će biti objavljena na ovoj adresi uz novi datum ažuriranja.

---

## English

**In short:** Workouts, progress and photos stay on your device. The only data that leaves the device is what you submit when registering (e-mail address, name and weekly goal), sent once as a notification to the development team.

### Data stored (locally on the device)
- The name, "personal reason" and e-mail address you type when registering (a local profile).
- Weekly goal (number of training days) and the history of its changes, language, theme, sound and vibration settings.
- Body weight (kg) — an **optional** field you may enter when registering or later in the gallery/settings. It stays on the device only, is **never sent anywhere**, and you can clear it or leave it empty at any time.
- Workout log: start date and time, duration, type (Standard/Express, incl. the Express exercise and repetitions), validity status.
- Rank, completed weeks, badges and rank history.
- Transformation photos (start photo and photos per rank) that you add with the camera or from your gallery. They are kept in the app's private storage, are **never uploaded** by the app, and the private copies are **excluded from backups**. On Android 10+, camera photos are also saved to your phone's gallery (you can turn this off in Settings); other apps and cloud backup may access that copy, and it remains after you delete the photo in the app.
- A temporary technical snapshot of the running workout (system clock and `elapsedRealtime` timestamps, device boot count) used only to verify that the workout was not interrupted or tampered with.

### Data sent when you register
When you register, the app sends **one** notification to the DisciPeak team: your e-mail address, name, weekly goal, app language, app version and registration time.
- Purpose: so the team knows a new user has registered (notification and registration record). The data is not sold, not used for advertising and not shared with third parties.
- Legal basis: your consent, given by ticking the box on the registration screen.
- Processing: the notification is received by the app owner's Google Apps Script web application; the data is kept in the owner's e-mail inbox and Google Sheet on Google's servers.
- Deletion: send a request to the contact address above and we delete your registration data.
- Workouts, rank, photos and your personal reason are **not** sent.

### Sharing
The level-up image is shared only when you tap "Share" and choose an app yourself. It does not contain your photos.

### What the app does NOT do
- No password and no server-side user account: the e-mail is used for registration and notification, not for signing in.
- No ads, analytics, tracking or third-party libraries that transmit data.
- No access to location, contacts, microphone or health data. It does not request the `CAMERA` permission: photos are taken in the system camera app and the app only receives that single picture.

### Permissions
- `INTERNET`: only for the one-time registration notification (see above).
- `POST_NOTIFICATIONS`: shows the countdown and result notifications.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE`: keeps the workout timer running when the screen is locked or you switch apps.
- `WAKE_LOCK`: makes sure the end-of-workout sound and vibration arrive on time.
- `VIBRATE`: vibration on phase changes and at the end of a workout.

### Backups
If Android Auto Backup is enabled on your device, the operating system may copy the app's local database to your Google account and restore it on a new device. Transformation photos are excluded from backups. This is controlled by Google and your device settings, not by us.

### Deleting data
On the device: in the app (Settings → Reset progress deletes workouts, rank and badges; delete photos one by one in the gallery), in Android settings (Apps → DisciPeak → Storage → Clear data), or by uninstalling the app. Registration data we received is deleted on request.

### Children
The app is not intended for children under 16 and does not knowingly collect their data.

### Changes
If this policy changes, the new version will be published at this address with a new date.
