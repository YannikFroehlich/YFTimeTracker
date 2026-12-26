# YFDatenbank: Kontoabgleich über Supabase

YFTimeTracker kann Spiele, Spielzeiten und Einstellungen in einem Konto
speichern. Meldet man sich auf einem zweiten PC mit demselben Konto an, stehen
dort dieselbe Bibliothek und alle Spielzeiten zur Verfügung.

Die Funktion ist **optional und standardmäßig aus**. Ohne Anmeldung verhält sich
die App unverändert: alles bleibt lokal, nichts wird übertragen. Die
Spielerkennung selbst arbeitet in jedem Fall rein lokal und fragt keine Web-API.

## Für Benutzer

Das Konto sitzt im **Profil oben rechts**, nicht in den Einstellungen. Das
Sicherungsziel unter *Einstellungen → Daten & Sicherung* steuert etwas anderes:
wohin die tägliche lokale Sicherungs**datei** zusätzlich kopiert wird. Mit
**YFDatenbank (Konto)** landet sie nach der Anmeldung im Storage-Bucket
`backups`; **Aus Konto laden** holt sie auf jedem PC in die lokale
Sicherungsliste zurück. Eine Sicherung desselben Tages wird nie überschrieben,
ältere Kopien verschwinden nach der eingestellten Aufbewahrungsdauer.

1. Profil-Avatar oben rechts anklicken
2. E-Mail und Passwort eingeben, **Konto anlegen**
3. Bestätigungslink aus der Supabase-Mail öffnen
4. Zurück in der App **Anmelden**

Direkt nach der Anmeldung läuft der erste Abgleich. Danach gleicht die App bei
jedem Start sowie bei jedem Spielstart und -ende automatisch ab; **Jetzt abgleichen**
im Profil stößt es von Hand an. Eine laufende Session bleibt bis zu ihrem Ende nur
auf dem PC, auf dem gespielt wird – erst die beendete Session wandert ins Konto.

> Der Bestätigungslink führt nach erfolgreicher Bestätigung auf die Website
> ([tracker.yfserver.de](https://tracker.yfserver.de)).
> Dort meldet man sich mit demselben Konto an und kann unter „Einstellungen“ ein
> öffentliches Profil anlegen.

### Was im Konto landet

| Wandert mit | Bleibt auf diesem PC |
|---|---|
| Spiele, EXE-Zuordnungen, Tags | Autostart, Sicherungsziel und -ordner |
| Sessions (Spielzeiten) | Zuletzt gesehener Changelog, Update-Erinnerungen |
| Erkennungsausschlüsse | Suchverlauf, Ersteinrichtungs-Status |
| Cover-Bilder | Angemeldete E-Mail, Zeitpunkt des letzten Abgleichs |
| Basis-Spielzeit je Spiel | Namen der bekannten Geräte (Kopie aus dem Konto) |
| Anzeigename und Akzentfarbe | |
| Übrige Einstellungen (Theme, Intervalle …) | |

Abmelden lässt die lokalen Daten unberührt.

## Für eigene Builds

Der ausgelieferte Build bringt die Verbindung zu einem Supabase-Projekt mit, damit
Benutzer sich schlicht anmelden können. Wer die App selbst baut, braucht ein
eigenes Projekt.

### 1. Schema einspielen

**SQL Editor → New query**, Inhalt von [`supabase/schema.sql`](../supabase/schema.sql)
einfügen, **Run**. Das Skript ist idempotent und legt Tabellen, Indizes,
Trigger, RLS-Policies und die Storage-Buckets `game-artwork` und `backups` an.

Danach sollten unter **Table Editor** zwölf Tabellen stehen, jede mit aktivem RLS.

> **Wichtig:** Ohne die Row-Level-Security-Policies aus dem Skript könnte jeder
> angemeldete Benutzer des Projekts alle Daten lesen. Niemals ohne diesen Block
> einspielen.

Bei einem Projekt, das bereits auf Schemaversion 2 läuft, genügt dasselbe
Skript erneut: `create table if not exists` lässt vorhandene Tabellen
unangetastet, und der Abschnitt *Nachträglich ergänzte Spalten* zieht neue
Spalten per `alter table … add column if not exists` nach — seit Version 3
`games.baseline_minutes` für die Basis-Spielzeit. Außerdem ersetzt es die
Geräteverweise in `game_executables`, `game_sessions` und `sync_runs` durch
Schlüssel über `(device_id, user_id)`, damit eine Zeile nur auf ein Gerät des
eigenen Kontos zeigen kann (erfordert Postgres 15 oder neuer, Standard bei
Supabase). Seit Version 4 legt es außerdem die Tabelle `player_profiles` und die
Funktionen `search_players` und `get_player_profile` für öffentliche Profile auf
der Website an (siehe [Öffentliche Profile](#öffentliche-profile-website)). Seit
Version 5 kommen in `player_profiles` die Spalten `bio`, `show_in_leaderboards`,
`show_games` und `show_activity` dazu (alle Schalter standardmäßig an, bestehende
öffentliche Profile bleiben also unverändert) sowie die Funktion `get_games` für
die Spieleliste der Website. Seit Version 6 trägt `game_sessions` die Spalte
`is_manual` für von Hand angelegte, bearbeitete oder verschobene Sessions; die
App ab 1.9.0 schreibt sie beim Abgleich und braucht sie deshalb.

Wer von Schemaversion 1 kommt (geräteorientiert, vor dem Kontoabgleich), spielt
vorher [`supabase/reset-schema-v1.sql`](../supabase/reset-schema-v1.sql) ein. Das
Skript löscht die alten Tabellen samt Inhalt — die beiden Formen lassen sich
nicht ineinander überführen.

### 2. Verbindung hinterlegen

**Project Settings → API Keys** liefert:

- **Project URL** — `https://<projektkennung>.supabase.co`
- **Publishable key** — `sb_publishable_…`; in älteren Projekten heißt derselbe
  Schlüssel **anon key** und ist ein JWT. Beide Formen funktionieren.

Den **Secret Key** (früher `service_role`) braucht die App nicht. Er umgeht RLS
und gehört nie in eine Desktop-Anwendung.

Beides kommt in `YFTimeTracker.App/cloud.config.json`, Vorlage liegt als
`cloud.config.example.json` daneben:

```json
{
  "projectUrl": "https://beispiel.supabase.co",
  "publishableKey": "sb_publishable_..."
}
```

Die Datei ist gitignoriert (siehe `AGENTS.md`: keine Schlüssel im Repository) und
wird beim Bauen ins Ausgabeverzeichnis kopiert. Fehlt sie, bleibt der
Kontoabgleich einfach aus — die App läuft unverändert lokal.

Für Releases über GitHub Actions schreibt `release.yml` die Datei selbst, und
zwar aus den Repository-Secrets (**Settings → Secrets and variables → Actions**):

| Secret | Wert |
|---|---|
| `SUPABASE_PROJECT_URL` | Project URL |
| `SUPABASE_PUBLISHABLE_KEY` | Publishable Key |

Fehlt eines davon, bricht der Release ab, statt einen Build ohne Konto zu
veröffentlichen. `New-Release.ps1` prüft außerdem, dass eine vorhandene
`cloud.config.json` tatsächlich im veröffentlichten Build landet.

### 3. Bestätigungsmail abschalten (optional)

Für ein Einzelnutzer-Projekt: **Authentication → Sign In / Providers → Email** →
*Confirm email* aus. Dann meldet „Konto anlegen" direkt an.

### 4. Adresse der Website eintragen

Bestätigungs- und Passwort-Links führen auf die **Site URL** des Projekts. Ohne
Website steht dort `localhost:3000` (daher die Fehlerseite nach der
Bestätigung). Mit Website: **Authentication → URL Configuration** →
*Site URL* auf die Adresse der Website setzen und unter *Redirect URLs*
zusätzlich `<website>/**` sowie für die Entwicklung
`http://localhost:5173/**` eintragen.

## Öffentliche Profile (Website)

Die Website liest dasselbe Supabase-Projekt. Jedes Konto ist **privat**, bis man
auf der Website unter „Einstellungen“ einen Benutzernamen wählt und „Profil
öffentlich“ einschaltet.
Das steht in `player_profiles` – bewusst getrennt von `profiles`, das die App
beim Abgleich überschreibt.

Die Basistabellen bleiben per RLS gesperrt. Fremde Profile gibt es nur über
Funktionen, die ausschließlich Summen liefern:

| Funktion | Liefert |
|---|---|
| `search_players(query)` | Benutzername, Anzeigename, Akzentfarbe, Gesamtspielzeit – nur öffentliche Profile, höchstens 20 |
| `get_player_profile(username)` | „Über mich“, Gesamtzeit, Anzahl Sessions, zuletzt gespielt, Zeit je Spiel, Spielzeit der letzten 30 Tage je Tag |
| `get_discover()` | Startseite: Summen, Bestenlisten (7 Tage, 30 Tage, gesamt), beliebte Spiele, zuletzt aktiv, neue Profile, Spielzeit aller Spieler je Tag |
| `get_game(name)` / `search_games(query)` | Ein Spiel mit Rangliste und Tagesverlauf bzw. Spielesuche |
| `get_games()` | Alle Spiele öffentlicher Spieler mit Spielerzahl und Summen, höchstens 200 |

Die Schalter in `player_profiles` setzen diese Funktionen selbst durch, nicht
die Website:

| Schalter aus | Wirkung für alle außer dem Eigentümer |
|---|---|
| `show_in_leaderboards` | fehlt in den Bestenlisten und in den Ranglisten der Spieleseiten |
| `show_games` | Profil ohne Spieleliste (`games` ist `null`), fehlt in den Ranglisten der Spieleseiten, unter „Zuletzt aktiv“ ohne Spielnamen (`game` ist `null`) |
| `show_activity` | Profil ohne Tagesverlauf und Zeitpunkte (`daily`, `last_played_at` sind `null`), fehlt unter „Zuletzt aktiv“ und in allen Tagesverläufen; „zuletzt gespielt“ der Spieleliste berücksichtigt es nicht |

Summen wie Spielerzahl, Gesamtzeit und beliebte Spiele zählen weiter alle
öffentlichen Profile.

Bestenlisten und die Ranglisten der Spieleseiten zählen nur vom Tracking
erfasste Sessions. Von Hand angelegte, bearbeitete oder verschobene Sessions
(`is_manual`) und die Basis-Spielzeit gehen dort nicht ein; auf dem eigenen
Profil und in allen Summen zählen sie weiter. Außerdem zählen je Spieler und
Tag (Starttag der Session) höchstens 24 Stunden, damit eine eingeschleuste
Riesen-Session nicht mehr als einen Tag bringt (`yf_private.ranked_days`). Das hält die Bestenlisten frei von
Spielzeit, die man sich über die App selbst einträgt – gegen jemanden, der die
lokale Datenbank oder die API direkt manipuliert, schützt es nicht, denn die
Daten stammen immer vom eigenen PC.

### Moderation

Dafür kann der Betreiber einzelne Konten aus Bestenlisten und den Ranglisten der
Spieleseiten nehmen. Die Tabelle `yf_private.leaderboard_bans` ist nicht über
die API erreichbar; der Betroffene kann den Eintrag weder sehen noch aufheben.
Profil, Spieleliste und Summen der Website bleiben unverändert. Gepflegt wird
sie im SQL Editor:

```sql
-- Sperren
insert into yf_private.leaderboard_bans (user_id, reason)
select user_id, 'Unplausible Spielzeit'
from public.player_profiles
where username = 'benutzername'
on conflict (user_id) do nothing;

-- Aufheben
delete from yf_private.leaderboard_bans
where user_id = (select user_id from public.player_profiles where username = 'benutzername');

-- Übersicht
select p.username, b.reason, b.created_at
from yf_private.leaderboard_bans b
left join public.player_profiles p on p.user_id = b.user_id;
```

Wird das Konto gelöscht, verschwindet der Eintrag mit.

Nie heraus gehen `user_id`, E-Mail, EXE-Pfade, Geräte, Einstellungen,
Ausschlüsse oder einzelne Sessions mit Uhrzeit. Laufende Sessions zählen erst
nach ihrem Ende mit, weil die App sie erst dann hochlädt.

### Kontaktformular der Website

Die Edge Function `contact` ([`supabase/functions/contact/index.ts`](../supabase/functions/contact/index.ts))
nimmt das Formular auf `/kontakt` entgegen, speichert die Nachricht in
`contact_messages` und schickt sie per Strato-SMTP weiter. Einrichtung im
Dashboard unter **Edge Functions**: Funktion `contact` mit diesem Code anlegen,
*Verify JWT* aus, und unter **Secrets** `SMTP_PASSWORD` mit dem Passwort des
Postfachs `webmaster@yfserver.de` setzen.

## Wie der Abgleich arbeitet

### Identität statt Zeilennummer

Die lokale SQLite-Id taugt nicht als Schlüssel: Spiel 5 auf dem einen PC ist
nicht Spiel 5 auf dem anderen. Stattdessen bekommt jeder Datensatz eine
Identität, die beide Geräte unabhängig voneinander auf denselben Wert berechnen:

| Datensatz | Identität | Beispiel |
|---|---|---|
| Launcher-Spiel | Quelle und Launcher-Id | `game:steam:346110` |
| Manuelles Spiel | normalisierter Name | `game:manual:mein spiel` |
| EXE-Datei | Spiel und normalisierter Pfad | `exe:game:steam:346110:c:\…\game.exe` |
| Session | Gerät, Spiel und Startzeit | `ses:<machinekey>:game:steam:346110:…` |

Nach dem ersten Abgleich wird die Identität **lokal festgeschrieben** und nicht
mehr neu berechnet. Sonst änderte sich die einer Session, sobald sie auf einem
zweiten PC liegt — ihre Identität enthält den MachineKey des Ursprungsgeräts —
und dieselbe Session würde ein zweites Mal hochgeladen.

Der MachineKey ist ein Hash aus Windows-MachineGuid und Benutzernamen. Zwei
Windows-Konten auf demselben PC bleiben damit getrennte Geräte, und die rohe
MachineGuid verlässt den Rechner nicht.

### Änderungserkennung über Inhalts-Hashes

Jeder Datensatz speichert lokal den Hash, mit dem er zuletzt abgeglichen war.
Weicht der aktuelle Hash ab, wurde hier geändert; weicht der Hash im Konto ab,
dort. Das kommt ohne zusätzliche Zeitstempel in jedem Schreibpfad aus.

Der Hash deckt nur die abgeglichenen Felder ab. Lokale Id und
Installationsverzeichnis gehen nicht ein — sie sind gerätespezifisch und sollen
keinen Abgleich auslösen.

### Löschen braucht Grabsteine

Wird etwas gelöscht, bleibt ein Grabstein zurück, bis die Löschung im Konto
angekommen ist. Ohne ihn wäre „fehlt lokal" nicht von „auf dem anderen PC neu
angelegt" zu unterscheiden — und jedes gelöschte Spiel käme beim nächsten
Abgleich zurück.

Im Konto wird nie wirklich gelöscht, sondern nur `deleted_at` gesetzt. Verschwände
die Zeile, könnte der zweite PC sie nicht von „hier noch nie angekommen"
unterscheiden. Beim erneuten Hochladen desselben Datensatzes wird `deleted_at`
wieder aufgehoben.

Datensätze, die nie abgeglichen wurden, erzeugen bewusst keinen Grabstein — im
Konto haben sie nie existiert.

### Konflikte

Wird derselbe Datensatz auf beiden Seiten zwischen zwei Abgleichen geändert,
**gewinnt der Stand aus dem Konto**. Die lokale Änderung wird verworfen, der Fall
aber gezählt, im Profil angezeigt und ins Log geschrieben — nicht still
überschrieben.

Bei Spielzeiten ist das praktisch ohne Bedeutung: Sessions entstehen je Gerät und
kollidieren nie. Betreffen kann es Dinge wie Name, Tags oder Limits eines Spiels.

### Reihenfolge und Ausfallsicherheit

Erst hochladen, dann übernehmen. Bricht ein Lauf dazwischen ab, sind die eigenen
Daten bereits im Konto; der lokale Bestand bleibt unverändert und der nächste Lauf
holt die Gegenrichtung nach. Der Abgleich ist nie Voraussetzung für das Tracking —
ist Supabase nicht erreichbar, läuft die App unverändert weiter.

## Was wo gespeichert wird

| Wert | Ort | Begründung |
|---|---|---|
| Passwort | nirgends | Geht nur an den einen Anmeldeaufruf |
| Refresh-Token | Windows-Anmeldeinformationsspeicher | Nicht in Exporten oder Diagnosepaketen |
| Access-Token | nur im Arbeitsspeicher | Lebt eine Stunde |
| Publishable Key | `cloud.config.json` neben der App | Nicht im Repository |
| E-Mail, Zeitpunkt des letzten Abgleichs | lokale Einstellungstabelle | Unkritisch, in der Diagnose hilfreich |

## Kosten

Auf dem kostenlosen Plan (500 MB Datenbank, 1 GB Storage) reicht der Platz für
viele Jahre Spielzeitdaten: Spiele und Sessions sind Textzeilen von wenigen
hundert Byte. Der Platzbedarf wird praktisch nur von den Cover-Bildern und, mit
dem Sicherungsziel YFDatenbank, von den Sicherungsdateien bestimmt: je Tag eine
Kopie der lokalen Datenbank, begrenzt durch die Aufbewahrungsdauer. Supabase
nimmt auf dem kostenlosen Plan Dateien bis 50 MB an.

Supabase pausiert Projekte auf dem kostenlosen Plan nach einer Woche ohne
Zugriff. Der Abgleich beim App-Start verhindert das im Normalbetrieb.

## Fehlersuche

| Meldung | Ursache |
|---|---|
| „Für dieses Build ist kein Supabase-Projekt hinterlegt." | `cloud.config.json` fehlt oder ist unvollständig |
| „Die E-Mail-Adresse ist noch nicht bestätigt." | Bestätigungslink noch nicht geöffnet |
| „Anmeldung fehlgeschlagen" | Falsches Passwort, oder das Konto existiert nicht |
| `row-level security policy` im Fehlertext | Schema-Skript nicht (vollständig) eingespielt |
| „Supabase ist nicht erreichbar." | Keine Verbindung, oder Projekt-URL falsch |
| Abgleich meldet dauerhaft Zeilen, die nie ankommen | Untergeordnete Zeilen ohne ihr Spiel im Konto |

Details stehen im Log unter `%LocalAppData%\YFTimeTracker\Logs`. Der Abgleich
protokolliert jeden Lauf mit Richtung, Anzahl und Konflikten.
