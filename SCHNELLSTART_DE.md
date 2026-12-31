# Schnellstart für Marco — ADF v1.0.0
1. ZIP an einen von dir gewählten Speicherort entpacken. Keine Installation oder Rechteänderung erforderlich.
2. Für ein neues Projekt den Text aus prompts/START_NEW_PROJECT.md als erste Nachricht verwenden. Der KI die MASTER_INSTRUCTIONS.md und bei Bedarf die relevanten Richtlinien bereitstellen. Vor jeder Datei-/Werkzeugaktion werden die benötigten Freigaben geklärt.
3. Projektordner selbst festlegen. Sprache, Zielplattform, Architektur und vorgeschlagene Ordnerstruktur bestätigen.
4. Erst dann gemäß SETUP.md den Kern in .ai/ im Projektordner ablegen und passende Adapter ins Projekt-Hauptverzeichnis kopieren: AGENTS.md für Codex, CLAUDE.md für Claude Code, GEMINI.md für Gemini CLI. Vorhandene Dateien vergleichen und zusammenführen, nicht ungefragt ersetzen; für ChatGPT-Projekte den dafür vorgesehenen Text in die Projektanweisungen übernehmen und die passenden Quellen bereitstellen.
5. Die KI füllt bei Bedarf die Vorlagen aus templates/ aus. Prüfe insbesondere PROJECT_PERMISSIONS.md und ROADMAP.md. Leere Felder sind keine Freigaben.
6. Starte die KI im Projektordner (oder Projektchat), frage nach ADF-Version, aktiven Regeln und Freigaben. Erst dann die konkrete Entwicklungsaufgabe beauftragen.
7. Bei einem Modellwechsel prompts/RESUME_PROJECT.md und die aktuelle STATUS.md/AGENT_HANDOVER.md verwenden.
8. Neue Framework-Versionen nur nach deiner Zustimmung und mit Änderungsprotokoll übernehmen.

## Empfohlen: globale Kurzregel
Füge die folgende kurze Regel in vorhandene globale Anweisungen ein (nicht vorhandenen Inhalt überschreiben):
> Arbeite nach meinem AI Development Framework (ADF). Frage vor Projektarbeit nach erlaubten Anwendungen, Aktionen, Pfaden und Modellen. Lies die freigegebene projektbezogene .ai/MASTER_INSTRUCTIONS.md oder fordere sie an. Behaupte keine bestandenen Tests ohne reale Nachweise. Verwende Subagenten nur bei nachweisbarem Mehrwert, im genehmigten Umfang und ohne rekursive Delegation. Keine ungefragten Installationen, Systemänderungen oder öffentlichen Veröffentlichungen. Kommuniziere auf Deutsch, schreibe technischen Code und Dokumentation auf Englisch.

Die genauen Einrichtungsdetails sind in setup/ beschrieben. Globale Kurzregeln sind kein Ersatz für die vollständige Richtlinie. Deine lokale Umgebung wurde für dieses Paket nicht umkonfiguriert; die Anweisungen erzwingen technisch keine Plattformrechte.
