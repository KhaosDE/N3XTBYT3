# SITZUNGEN — N3XTBYT3

Ein Einzeiler pro Sitzung, nur anhängen.

- 04.11.2026 — Repository eingerichtet: Regeln, Plan M1–M4, Stand-Dateien (Chat „Ideen Entwickeln“).
- 04.11.2026 — M1 bis M4 umgesetzt (Claude Code): Kern, Oberfläche, Spielstand, Lernkartei, Befehls-Training, Auswertung, 62 Szenarien für alle vier Systeme, Linux-Dateisystem mit Editor, Tickets über mehrere Rechner, MCP-Server, Windows-.exe per GitHub Actions; alles ungeprüft, Abnahmetests durch Tobi offen.
- 05.11.2026 — Grundkurs „Konsole von den Babyschuhen an“ aus IDEEN.md umgesetzt (Claude Code): 35 Lektionen für alle vier Systeme, Willkommensbild, Lektionsansicht mit Tippfehler-Hinweisen, Befehlsbuch (F4) mit „Was tippe ich, wenn …?“, Lexikon (F5), Windows-Dateibefehle, „braucht: Lektion n“ in allen Szenarien; alles ungeprüft, Abnahmetest durch Tobi offen.
- 05.11.2026 — Selbst-Update der .exe (Wunsch Tobi, Ausnahme zu Regel 1): Paket n3xtbyt3_update, Releases build-<n> per GitHub Actions, Prüfsumme, Versionsanzeige; Repository muss Tobi öffentlich machen.
- 06.11.2026 — Fehler im Grundkurs behoben (Wiederholungsschritt „Pfeil hoch“ blieb ohne Erklärung hängen; Selbst-Probieren ohne Rückmeldung bei falschem Befehl); alle Lektionen per Prüfskript durchsucht.
- 06.11.2026 — Zweite Grundkurs-Meldung (whoami bei Aufgabe 2 nicht erkannt) untersucht, nicht nachstellbar; genauere Rückmeldungen beim Selbst-Probieren und Eingabe-Protokoll für die Fehlersuche ergänzt.
- 07.11.2026 — Große Bugsuche (Claude Code): Code-Durchsicht durch vier Prüfer plus Fuzzing; rund 60 Fehler behoben (Shell-Zuordnung, sudo/Pipes, Linux- und Windows-Dateisystem, Editor, Absturz F4/F5 in der Ticketliste, Editor-Antwort im Terminal, Notizmodus, Darstellung bei großer Schrift), alle mit Tests.
- 07.11.2026 — Logikprüfung aus IDEEN.md (Claude Code): Tippfehler im Befehlsnamen, in Argumenten, Optionen, Pfaden und Filtern werden beim Namen genannt; PowerShell-Aliase und -Name gleichwertig; Lektion 3 nimmt Get-Command *process* an; chown meldet unbekannte Benutzer/Gruppen; Bericht 0 allgemein / 0 nicht erkannt.
- 12.11.2026 — Ausrichtung festgehalten: N3XTBYT3 ist Lernplattform für IT-Themen (nicht nur Terminal/Weiterbildung); neue Unverhandelbar-Regel 5 (nur Betrieb/Wartung/Diagnose/Abwehr, kein Angriff). Weiterbildung A und B als offene Ideen notiert.
- 20.11.2026 — Chat: Didaktik-Prüfung verschärft (erklärt statt nur gezeigt): Grundkurs 103, Szenarien 22 Befunde. Lernprinzip in `CLAUDE.md`, Auftrag „Lernprinzip“ in `IDEEN.md` freigegeben (ersetzt Eintrag vom 12.11.).
- 20.11.2026 — Lernprinzip aus IDEEN.md (Claude Code): alle vier Grundkurse und 62 Szenarien überarbeitet – jeder Befehl und Zusatz wird vor der Aufgabe erklärt, Erklärungen mit mindestens zwei Sätzen, Szenarien erklären die Lösung Schritt für Schritt; Windows-Lektion 6 neu; Korrekturen (DHCP-Bereich, host und /etc/hosts); tests/test_didaktik.py mit 0 Befunden.
- 21.11.2026 — Arbeitsweise: Prüf- und Fertig-Regel (Testbefehl auch für die Cloud), Plan-, Eine-Aufgabe- und Prüf-Subagent-Regel in `CLAUDE.md`; Projektbeschreibung und Aussehen nach `docs/projekt.md`; `STAND.md` gekürzt (Fertig und Entscheidungen wortgleich nach `docs/verlauf.md`)
- 13.12.2026 — Chat: Szenario „Server hängt nach Update-Neustart – welche von drei Einheiten?“ ausgearbeitet und in `IDEEN.md` freigegeben.
