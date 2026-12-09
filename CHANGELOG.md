# Changelog

Änderungen an YFTimeTracker aus Nutzersicht. Der jeweils oberste Abschnitt wird der App einmalig beim ersten Start nach einem Update als "Was ist neu"-Dialog angezeigt.

## 1.14.1 – 2026-12-09
- Behoben: Die Legende der Kalender-Heatmap zeigte noch die alten blauen Farben statt der orangen Abstufungen der Kästchen.
- Behoben: Die Jahresauswahl der Kalender-Heatmap war leer, obwohl ein Jahr angezeigt wurde.
- Verbessert: Schaltflächen, Auswahllisten und Schalter haben Namen, die Bildschirmleser vorlesen können.
- Verbessert: Aktuelle Versionen des Windows App SDK, der .NET-Laufzeitbibliotheken und der Protokollierung.

## 1.14.0 – 2026-10-15
- Neu: Amazon Games, itch.io und die Humble App werden erkannt. Darüber installierte Spiele landen beim ersten Start automatisch in der Bibliothek – wie bei den anderen Launchern rein lokal und ohne Anmeldung. Unter **Einstellungen → Tracking** steht, ob die drei Launcher gefunden wurden.
- Neu: Bei GOG-Spielen füllt „Aus GOG Galaxy übernehmen“ in den Spieldetails die Basis-Spielzeit mit der Spielzeit, die GOG Galaxy auf diesem PC gespeichert hat. Wie bei Steam wird bereits hier erfasste Zeit abgezogen, und übernommen wird der Wert erst mit „Speichern“.
- Behoben: Sind auf einem PC mehrere Steam-Konten angemeldet gewesen, konnte „Aus Steam übernehmen“ die Spielzeit eines anderen Kontos lesen. Jetzt zählt das zuletzt angemeldete Konto.
- Verbessert: Aktuelle Versionen der Datenbank- und Laufzeitbibliotheken.
- Hinweis: Wer den Kontoabgleich auf mehreren PCs nutzt, aktualisiert am besten alle zeitnah. Ältere Versionen zeigen Amazon-, itch.io- und Humble-Spiele als „Manuell“ an.

## 1.13.0 – 2026-10-11
- Neu: Neues App-Icon im Design der App und der Website – eine Stoppuhr mit YF-Monogramm und orangenem Zeitbogen statt des bisherigen blauen Logos. Es erscheint in Taskleiste, Startmenü, Infobereich und auf der Website.
- Verbessert: Der Statuspunkt am Symbol im Infobereich (Tracking läuft oder pausiert) ist kleiner und verdeckt das Logo nicht mehr.

## 1.12.0 – 2026-10-11
- Neu: Riot Client und Rockstar Games Launcher werden erkannt. Riot-Spiele wie VALORANT und über den Rockstar Games Launcher installierte Titel landen automatisch in der Bibliothek – wie bei den anderen Launchern rein lokal und ohne Anmeldung. Über Steam oder Epic gekaufte Rockstar-Spiele bleiben bei ihrem Store. Unter **Einstellungen → Tracking** steht, ob beide Launcher gefunden wurden.
- Neu: Bei Steam-Spielen füllt „Aus Steam übernehmen“ in den Spieldetails die Basis-Spielzeit mit der Spielzeit, die Steam auf diesem PC gespeichert hat. Bereits hier erfasste Zeit wird abgezogen, damit nichts doppelt zählt; übernommen wird der Wert erst mit „Speichern“.
- Verbessert: Aktuelle Versionen des Windows App SDK und des Update-Systems.
- Hinweis: Wer den Kontoabgleich auf mehreren PCs nutzt, aktualisiert am besten alle zeitnah. Ältere Versionen zeigen Riot- und Rockstar-Spiele als „Manuell“ an.

## 1.11.0 – 2026-10-03
- Neu: Eigenes Design, passend zur Website: warmes Graphit im dunklen und Papierweiß im hellen Design, Orange als Signalfarbe und klare Linien statt Verläufen und Leuchteffekten. Dazu neue Schriften: Archivo für Text und Titel, JetBrains Mono für Zeiten und Beschriftungen.
- Verbessert: Schalter, Auswahllisten und Fortschrittsbalken nutzen die Signalfarbe der App statt der Windows-Akzentfarbe.
- Verbessert: In den Diagrammen sind normale Balken neutral; hervorgehoben sind nur der heutige Tag und Bestwerte.
- Behoben: Im Wochendiagramm des Dashboards erschienen die Hilfslinien als breite graue Flächen, und die Stundenbeschriftung passte nicht zur Höhe der Balken.
- Hinweis: Deine gewählte Profilfarbe bleibt erhalten. „Standard“ ist jetzt Orange statt des bisherigen Farbverlaufs.

## 1.10.1 – 2026-10-02
- Behoben: Die Meldung „Update verfügbar“ verschwindet jetzt, sobald die App auf dem neuesten Stand ist. Erscheint eine noch neuere Version, ersetzt sie die alte Meldung, statt sich daneben zu stapeln.
- Behoben: Startet oder endet im Hintergrund ein Spiel, gehen in der Bibliothek ungespeicherte Eingaben nicht mehr verloren. Bibliothek und Session-Liste flackern dabei nicht mehr und behalten die Auswahl.
- Behoben: Das Löschen einer Session in der Bibliothek fragt jetzt vorher nach, wie auf der Sessions-Seite.
- Verbessert: Im hellen Design sind farbige Texte wie Vergleichswerte, „Jetzt aktiv“ oder Statistik-Dauern deutlich besser lesbar.
- Verbessert: Schmale Fenster: Die Navigation schrumpft auf Symbole, Kopfzeilen überlappen nicht mehr, das Wochendiagramm passt sich der Breite an, und gestapelte Karten schließen bündig ab. Das Fenster hat eine Mindestgröße.
- Verbessert: Lange Statusmeldungen brechen um, statt abgeschnitten zu werden, und lange Spielnamen enden mit „…“.
- Verbessert: „LIVE“ auf dem Dashboard erscheint nur, während ein Spiel erfasst wird. Mit angemeldetem Konto steht im Profil „Mit Konto“ statt „Lokal“.
- Hinweis: Wer ein eigenes Supabase-Projekt betreibt, spielt `supabase/schema.sql` erneut ein. Ein täglicher Job löscht Nachrichten aus dem Kontaktformular jetzt zuverlässig nach 180 Tagen; dafür braucht das Projekt die Erweiterung `pg_cron`.

## 1.10.0 – 2026-09-29
- Neu: Zwei-Faktor-Anmeldung für das Konto. Eingerichtet wird sie in den Einstellungen der Website [tracker.yfserver.de](https://tracker.yfserver.de) mit einer Authenticator-App wie Google oder Microsoft Authenticator. Danach fragt auch die App beim Anmelden nach dem Code, und ohne Code kommt mit dem Passwort allein niemand an die Daten im Konto. Wer die Zwei-Faktor-Anmeldung einschaltet, meldet sich in der App einmal neu an.
- Neu: Auf der Website zählt dasselbe Spiel aus verschiedenen Launchern als ein Eintrag, auch wenn der Name leicht abweicht (etwa „Battlefield™ 6“ und „Battlefield 6“). Spiele bekommen dort Cover-Bilder, auch Xbox- und EA-Spiele ohne Steam-ID.
- Verbessert: Direkt nach der Anmeldung in der App läuft jetzt wie vorgesehen der erste Abgleich. Bisher kam er erst beim nächsten Start oder Spielende.
- Hinweis: Wer ein eigenes Supabase-Projekt betreibt, spielt `supabase/schema.sql` erneut ein (Schemaversion 7) – aber erst, nachdem die App auf allen PCs aktualisiert ist. Ältere App-Versionen können sich bei Konten mit Zwei-Faktor-Anmeldung sonst nicht mehr abgleichen.

## 1.9.0 – 2026-09-28
- Neu: Die Website hat eigene Einstellungen fürs Profil. Neben Benutzername und „Profil öffentlich“ gibt es dort einen Text „Über mich“ und Schalter, ob man in Bestenlisten erscheint und ob Spiele und Aktivität (Verlauf der letzten 30 Tage, zuletzt gespielt) öffentlich sichtbar sind. E-Mail-Adresse und Passwort lassen sich dort ebenfalls ändern, und „Überall abmelden“ beendet auch die Anmeldung in der App.
- Neu: „Mein Profil“ auf der Website zeigt das eigene Profil so, wie andere es sehen – mit Launcher-Anteilen und Erfolgen. Dazu kommen die Seiten „Bestenlisten“ und „Spiele“.
- Neu: Bestenlisten und die Ranglisten der Spieleseiten zählen nur noch Spielzeit, die das Tracking erfasst hat. Von Hand angelegte, bearbeitete oder zu einem anderen Spiel verschobene Sessions sowie die Basis-Spielzeit zählen weiter für die eigene Spielzeit und das Profil, aber nicht mehr für Bestenlisten. In der Session-Liste stehen solche Sessions als „BEARBEITET“. Außerdem zählen in Bestenlisten pro Spieler und Tag höchstens 24 Stunden, und der Betreiber kann Konten mit unplausibler Spielzeit aus den Bestenlisten nehmen.
- Hinweis: Wer ein eigenes Supabase-Projekt betreibt, spielt `supabase/schema.sql` erneut ein (Schemaversion 6), bevor die App aktualisiert wird – sonst schlägt der Kontoabgleich fehl. Bestehende öffentliche Profile bleiben dabei unverändert sichtbar.

## 1.8.1 – 2026-09-28
- Verbessert: Aktualisierte Test- und Release-Werkzeuge. An der App selbst ändert sich nichts.

## 1.8.0 – 2026-09-27
- Neu: Der Kontoabgleich läuft jetzt auch, sobald ein Spiel startet oder endet – nicht mehr nur beim Start der App. Eine beendete Session steht damit kurz nach dem Spielende im Konto und auf anderen PCs.
- Neu: Die Website [tracker.yfserver.de](https://tracker.yfserver.de) nutzt dasselbe Konto wie die App. Dort lassen sich Spieler und Spiele suchen, Bestenlisten und Spieleseiten ansehen und ein eigenes öffentliches Profil anlegen. Jedes Konto bleibt privat, bis man das Profil dort ausdrücklich öffentlich schaltet; öffentlich sind nur Summen, keine einzelnen Sessions, Geräte oder Pfade.
- Verbessert: Eine laufende Session wandert erst nach ihrem Ende ins Konto. Vorher konnte ein zweiter PC eine gerade laufende Session übernehmen, als verwaist schließen und sie dadurch auf dem spielenden PC teilen.
- Verbessert: Ist das Passwort beim Anlegen eines Kontos zu kurz, erscheint eine deutsche Meldung statt des englischen Supabase-Texts. Neue Passwörter brauchen mindestens 8 Zeichen.
- Verbessert: Das Profil verlinkt beim Anmelden die Datenschutzerklärung.
- Entfernt: Der Untertitel „Local Edition“ in der Navigation.
- Hinweis: Wer ein eigenes Supabase-Projekt betreibt, spielt `supabase/schema.sql` erneut ein (Schemaversion 4: öffentliche Profile, Konto löschen, Kontaktformular). Für das Kontaktformular kommt die Edge Function aus `supabase/functions/contact` dazu, siehe `docs/SUPABASE_SETUP.md`.

## 1.7.1 – 2026-09-25
- Behoben: Gelöschte EXE-Zuordnungen und Erkennungsausschlüsse kamen beim Kontoabgleich nicht auf anderen PCs an, sobald ihr Pfad einen Backslash oder Zeichen wie `&`, `#` oder `+` enthielt – also praktisch immer. Sie wurden dort weiter angezeigt.
- Behoben: Startete beim App-Start gleichzeitig ein Abgleich, konnte Supabase die Anmeldung als ungültig verwerfen, sodass man sich erneut anmelden musste.
- Sicherheit: Der Kontoabgleich startet nur noch mit einer `https`-Projekt-URL, damit Passwort und Anmeldedaten nie unverschlüsselt übertragen werden.
- Hinweis: Wer ein eigenes Supabase-Projekt betreibt, spielt `supabase/schema.sql` erneut ein. Sessions und EXE-Zuordnungen können danach nur noch auf Geräte des eigenen Kontos verweisen.

## 1.7.0 – 2026-09-20
- Neu: Sessions zeigen jetzt das Gerät, auf dem sie entstanden sind. Über dem Session-Verlauf lässt sich nach einem einzelnen PC filtern, und die Statistiken enthalten eine Auswertung „Nach Gerät“. Beides erscheint erst, wenn über das Konto Sessions von mehr als einem Gerät vorliegen – auf einem einzelnen PC bleibt die Ansicht unverändert.
- Neu: Basis-Spielzeit je Spiel. In den Spieldetails lassen sich Stunden und Minuten hinterlegen, die vor der Aufzeichnung gespielt wurden. Sie zählen in der Gesamtspielzeit von Dashboard, Bibliothek und Spieldetails mit, bleiben aber aus Statistiken, Kalender, Jahresrückblick und den Tageslimits heraus: ohne Datum ließe sich der Wert keinem Tag zuordnen.
- Neu: Beim Zusammenführen zweier Einträge desselben Spiels werden die Basis-Spielzeiten addiert, damit dabei keine Spielzeit verloren geht.
- Verbessert: Der CSV-Export der Sessions hat eine zusätzliche Spalte „Gerät“.
- Hinweis: Die Basis-Spielzeit wandert mit dem Kontoabgleich auf andere PCs und steht auch in Sicherungen. Wer ein eigenes Supabase-Projekt betreibt, spielt dafür `supabase/schema.sql` erneut ein (Schemaversion 3).

## 1.6.1 – 2026-09-20
- Behoben: Die Stundenskala im Spielzeit-Trend (Statistiken) stimmte nicht mehr mit den Balken überein und driftete bei größerer Fensterhöhe zunehmend auseinander. Die Dauer-Beschriftung über den Balken wurde in der 30-Tage-Ansicht teils abgeschnitten.

## 1.6.0 – 2026-09-19
- Neu: Kontoabgleich mit der YFDatenbank. Das Profil oben rechts ist jetzt ein echtes Konto: nach der Anmeldung mit E-Mail und Passwort werden Spiele, EXE-Zuordnungen, Sessions, Tags, Erkennungsausschlüsse, eigene Cover sowie Anzeigename, Farbe und Einstellungen in einer Supabase-Datenbank gespeichert.
- Neu: Meldet man sich auf einem zweiten PC mit demselben Konto an, werden beide Bestände zusammengeführt statt verdoppelt. Spiele werden dabei über Launcher-Id beziehungsweise Name erkannt, Sessions bleiben ihrem Ursprungsgerät zugeordnet und zählen in der Auswertung zusammen.
- Neu: Der Abgleich läuft bei jedem Start automatisch und lässt sich im Profil über „Jetzt abgleichen" anstoßen. Löschungen wandern mit; ändern beide PCs denselben Eintrag, gewinnt der Stand aus dem Konto, und der Fall wird angezeigt statt still überschrieben.
- Neu: „YFDatenbank (Konto)" ist jetzt als Sicherungsziel nutzbar. Nach der Anmeldung wird die tägliche Sicherungsdatei zusätzlich im Konto abgelegt, ältere Kopien verschwinden dort nach der eingestellten Aufbewahrungsdauer. „Aus Konto laden" holt die Sicherungen auf jedem PC in die lokale Liste, von wo sie wie gewohnt wiederhergestellt werden. Eine Sicherung desselben Tages wird dabei nie überschrieben, auch nicht von einem zweiten PC.
- Hinweis: Das Sicherungsziel ist unabhängig vom Kontoabgleich. Spiele und Spielzeiten gleichen sich mit jeder Anmeldung ab, die Sicherungsdatei landet nur mit dem Sicherungsziel „YFDatenbank (Konto)" im Konto.
- Hinweis: Die Funktion ist optional und standardmäßig aus. Ohne Anmeldung bleibt alles lokal, und die Spielerkennung arbeitet unverändert ohne Konto und ohne Web-API. Einrichtung eigener Builds: `docs/SUPABASE_SETUP.md`.

## 1.5.1 – 2026-09-14
- Verbessert: Das Design verwendet ruhigere dunkle Flächen, dezente Kartenverläufe, klarere Schaltflächen und feinere Icon-Konturen. Akzenttexte und farbige Flächen sind auf das helle und dunkle Design abgestimmt. Anordnung, Abstände und Bedienung bleiben unverändert.
- Verbessert: Einheitliche Rundungen, dezente Lichtkanten und weiche Hover-Übergänge verfeinern die Oberfläche. Diagrammlinien erhalten abgerundete Enden.
- Verbessert: Die App verwendet monitorabhängige DPI-Skalierung. Spiel-Icons und Cover werden passend zur Fenstergröße und Bildschirmauflösung geladen; beim Nachladen einer höheren Auflösung bleibt das bisherige Bild sichtbar.

## 1.5.0 – 2026-09-13
- Neu: In den Einstellungen lassen sich einzelne EXE-Dateien oder vollständige Ordner von der automatischen Spielerkennung ausschließen. Bereits laufende Sessions werden beim nächsten Scan beendet, wenn ihr Prozess von einer neuen Regel erfasst wird.
- Neu: Für jedes Spiel kann in den Spieldetails ein eigenes lokales PNG- oder JPEG-Cover ausgewählt und wieder entfernt werden. Das Cover erscheint in Dashboard, Bibliothek, Suche, Sessions und Jahresrückblick; ohne eigenes Cover bleibt das bisherige EXE-Icon aktiv.
- Neu: Die Statistikseite zeigt zusätzlich Median-Session, bevorzugte Tageszeit, Rekordtag sowie direkte Vergleiche der letzten 7, 30 und 365 Tage mit dem jeweils vorherigen Zeitraum.
- Verbessert: Sicherungen enthalten jetzt auch eigene Cover und Erkennungsausschlüsse. Sicherungen der bisherigen Formatversionen bleiben importierbar.

## 1.4.1 – 2026-09-12
- Verbessert: GitHub Actions sowie Entity Framework Core und die zugehörigen Microsoft.Extensions-Pakete wurden aktualisiert.
- Behoben: Der Release-Ablauf bricht jetzt ab, wenn die berechnete Version nicht dem obersten Changelog-Eintrag entspricht, statt ein Release mit unpassenden Versionshinweisen zu veröffentlichen.

## 1.4.0 – 2026-09-12
- Neu: Spiele lassen sich in der Bibliothek anheften (Stern-Symbol auf der Spielkarte) – angeheftete Spiele stehen danach immer ganz oben in der Liste, unabhängig von Sortierung und laufenden Spielen, und können über den Statusfilter gezielt angezeigt werden.
- Neu: Frei vergebene Tags pro Spiel (in den Spieldetails, komma-getrennt) – filterbar in der Bibliothek und als eigene Donut-Auswertung „Nach Tag“ in den Statistiken. Ein Spiel mit mehreren Tags zählt in jedem seiner Tags voll mit; ungetaggte Spiele laufen in „Ohne Tag“ zusammen.
- Neu: Die Statistiken enthalten eine Kalender-Heatmap für jedes erfasste Jahr. Sie zeigt die tägliche Spielzeit mit festen Intensitätsstufen sowie aktive Tage, den aktivsten Tag und die längste Serie.
- Neu: Unter **Einstellungen → Diagnose & Support** zeigt ein verständlicher Tracking-Verlauf, wann Prozesse erkannt, Spielen zugeordnet oder als Hilfsprozess ausgeschlossen wurden und warum Sessions starten, enden oder geteilt werden. Die letzten 100 Ereignisse bleiben nur bis zum Beenden der App im Arbeitsspeicher; vollständige EXE-Pfade werden dort nicht erfasst.
- Neu: Lokal über die EA app installierte Spiele werden ohne Anmeldung oder Web-API automatisch erkannt; EA-Titel aus Steam oder Epic werden dabei nicht doppelt angelegt.
- Neu: Unter **Einstellungen → Daten & Sicherung** lässt sich ein zusätzliches Sicherungsziel für die tägliche Sicherung wählen – ein OneDrive- oder Google-Drive-Ordner. Die lokale Sicherung läuft dabei unverändert weiter und bleibt die Grundlage für Wiederherstellung; die Datei wird danach zusätzlich in den gewählten Ordner kopiert. „YFDatenbank” ist als kommendes Sicherungsziel bereits auswählbar, aber noch nicht funktionsfähig (Demnächst).
- Verbessert: Das Sicherungsziel in den Einstellungen hat jetzt ein Info-Symbol, das für Lokal, OneDrive, Google Drive und YFDatenbank kurz erklärt, was die jeweilige Auswahl bedeutet und was dafür zu tun ist.

## 1.3.0 – 2026-09-08
- Neu: Der Update-Dialog zeigt jetzt die Versionshinweise des neuen Releases an, bevor installiert wird. „Später erinnern“ verschiebt die automatische Erinnerung um 24 Stunden statt beim nächsten Start erneut zu erscheinen.
- Verbessert: Fehlgeschlagene Updates nennen jetzt die wahrscheinliche Ursache (keine Internetverbindung, blockierter Update-Ordner) statt einer allgemeinen Fehlermeldung – auch im Tray-Menü sichtbar.
- Neu: Das Tray-Symbol zeigt jetzt den Tracking-Zustand an – unterschiedliche Icons für „Tracking aktiv“, „pausiert“ und „Spiel läuft“. Die Kurzinfo beim Überfahren mit der Maus nennt zusätzlich die aktuelle Spielzeit der laufenden Session.
- Verbessert: Die globale Suche toleriert Tippfehler, lässt sich nach Launcher und Session-Zeitraum filtern und ist appweit über `Strg+K` erreichbar. Die sechs letzten Suchbegriffe bleiben lokal gespeichert und können direkt erneut verwendet oder gelöscht werden.
- Neu: Zwei Einträge desselben Spiels lassen sich in der Bibliothek zusammenführen. Sessions und EXE-Zuordnungen wandern auf das gewählte Zielspiel, der doppelte Eintrag verschwindet, und die Spielzeit bleibt vollständig erhalten. Bisher war Löschen die einzige Möglichkeit – und die nahm die Spielzeit des gelöschten Eintrags mit.
- Neu: Eine abgeschlossene Session kann auf ein anderes Spiel umgehängt werden. Dafür wird in den Sessions beim Bearbeiten einfach ein anderes Spiel ausgewählt. Bisher ließen sich nur die Zeiten korrigieren, nicht aber eine Fehlzuordnung.
- Überschneiden sich beim Zusammenführen Sessions beider Einträge, werden sie zu einer Session vom frühesten Start bis zum spätesten Ende zusammengefasst. Dadurch wird dieselbe Spielzeit nicht doppelt gezählt.

## 1.2.0 – 2026-09-07
- Neu: Übersicht der lokalen Sicherungen unter **Einstellungen → Daten & Sicherungen**. Die automatisch angelegten Sicherungen sind dort mit Datum, Größe und Art aufgeführt und lassen sich direkt wiederherstellen – vorher war der Ordner nur über den Explorer erreichbar.
- Behoben: Das Löschen eines Spiels fragt jetzt nach und nennt vorher, wie viele Sessions und wie viel Spielzeit dabei verloren gehen. Bisher löschte ein einzelner Klick das Spiel samt gesamter Spielzeit sofort, während für eine einzelne Session längst nachgefragt wurde.
- Behoben: Der Import einer Sicherung fragt jetzt nach und benennt die gewählte Datei. Bisher ersetzte die Auswahl im Dateidialog den kompletten lokalen Datenbestand ohne Rückfrage.
- Behoben: Eine zu kurz eingestellte Aufbewahrungsdauer räumt nicht mehr alle Sicherungen weg. Von den täglichen Sicherungen und von den Sicherheitskopien vor Änderungen am Datenbestand bleiben jeweils die drei neuesten erhalten, auch wenn sie älter als die eingestellte Frist sind.
- Behoben: Fehlermeldungen beim Import verwenden wieder korrekte Umlaute.
- Behoben: Beim Anlegen oder Umbenennen eines Spiels erscheinen jetzt deutsche Hinweise, wenn der EXE-Pfad oder der Anzeigename fehlt. Bisher stand dort eine englische Systemmeldung mit internem Parameternamen.
- Behoben: Lange Statusmeldungen in der Bibliothek werden nicht mehr von der Spielanzahl und dem Aktualisieren-Symbol überlagert.

## 1.1.5 – 2026-09-07
- Verbessert: Wartungsupdate ohne Änderungen an der Bedienung. Interne Abhängigkeiten wurden aktualisiert, und die interne Beschreibung des Datenbankschemas wurde korrigiert – damit passen künftige Updates die lokale Datenbank zuverlässig an, ohne dass Einträge verloren gehen.

## 1.1.4 – 2026-09-06
- Behoben: Steam-Spiele werden jetzt auch erkannt, wenn sie aus einem einzeln heruntergeladenen Depot laufen (Ordner `steamapps\content\app_<AppId>`, etwa für eine ältere Spielversion). Bisher wurde nur der reguläre Installationsordner unter `steamapps\common` berücksichtigt, sodass solche Starts keine Session öffneten. Die Spielzeit landet beim selben Spieleintrag wie die regulär installierte Version.

## 1.1.3 – 2026-09-06
- Behoben: Über die Xbox-App installierte Spiele (z. B. Forza Horizon 6) werden jetzt wieder erkannt. Ihr Paketordner unter WindowsApps ist nur eine Verknüpfung auf den echten Installationsordner (etwa C:\XboxGames), und laufende Spiele ließen sich deshalb keinem erkannten Spiel zuordnen.
- Verbessert: Scan-Intervall und Heartbeat in den Einstellungen haben ein Info-Symbol, das beim Daraufzeigen erklärt, was der jeweilige Wert bewirkt.

## 1.1.2 – 2026-09-05
- Behoben: Ein geändertes Scan-Intervall wird jetzt sofort übernommen. Bisher lief das Tracking bis zum nächsten App-Start mit dem alten Intervall weiter.
- Behoben: Ein erreichtes Tages- oder Wochenlimit wird pro Zeitraum wirklich nur einmal gemeldet. Nach einem Neustart der App erschien die Meldung bisher am selben Tag erneut.
- Verbessert: Laufende Spiele werden zuverlässiger erkannt. Die Prozesserkennung kommt jetzt auch an Programme heran, die mit erhöhten Rechten oder unter Anti-Cheat-Schutz laufen, und benötigt dabei weniger Rechenzeit.
- Verbessert: Weniger Hintergrundlast – die Dashboard-Daten werden nur noch aktualisiert, solange das Dashboard auch wirklich sichtbar ist, statt durchgehend alle fünf Sekunden.
- Verbessert: Die lokalen Logdateien bleiben deutlich kleiner, weil nicht mehr jede einzelne Datenbankabfrage protokolliert wird. Das verkleinert auch den Diagnosebericht.
- Verbessert: Geht der PC in den Energiesparmodus, endet die laufende Session jetzt zum gemeldeten Zeitpunkt des Wechsels, statt erst über die ausgefallenen Scans geschätzt zu werden. Auch kurze Schlafphasen zählen dadurch nicht mehr als Spielzeit.

## 1.0.4 – 2026-09-05
- Verbessert: Geringerer Arbeitsspeicherverbrauch im Hintergrundbetrieb – Spiel-Icons werden jetzt in der tatsächlich benötigten Größe statt immer in voller Auflösung geladen, und Bibliotheks-, Sessions- sowie Statistikdaten bleiben nach dem Verlassen der jeweiligen Seite nicht mehr dauerhaft im Speicher.

## 1.0.0 – 2026-09-04
- Neu: Option "Minimiert starten" in den Einstellungen – die App startet auf Wunsch direkt im Tray, sowohl beim manuellen Start als auch über den Windows-Autostart.
- Verbessert: Der Einrichtungs-Assistent merkt sich jetzt, wenn er mit "Später" übersprungen wurde, und poppt danach nicht mehr bei jedem Start erneut auf.

## 0.15.0 – 2026-09-03
- Neu: Lokales Profil mit editierbarem Anzeigename und wählbarer Akzentfarbe für den Avatar, bearbeitbar per Klick auf das Profil-Icon oben rechts. Name und Farbe verlassen das Gerät nicht.
- Neu: Benachrichtigungsverlauf über das Glocken-Icon – erreichte Zeitlimits und verfügbare Updates bleiben dort nachvollziehbar, statt nur einmalig als Tray-Hinweis zu erscheinen. Das automatische "Update verfügbar"-Popup beim App-Start entfällt dafür; Updates lassen sich weiterhin über Einstellungen oder das Tray-Menü installieren.

## 0.14.0 – 2026-09-03
- Neu: Fortschrittsanzeige für Spielzeit-Limits in Bibliothek, Spieldetails und Dashboard – zeigt den heutigen Stand relativ zum Tageslimit, bevor die Benachrichtigung ausgelöst wird.

## 0.13.0 – 2026-09-03
- Neu: Tages- und Wochenlimit pro Spiel in den Spieldetails hinterlegbar. Wird ein Limit erreicht, erscheint einmalig eine Windows-Benachrichtigung im Infobereich.

## 0.12.0 – 2026-09-01
- Neuer "Was ist neu"-Dialog: zeigt die wichtigsten Änderungen einer Version einmalig beim ersten Start nach einem Update.
