---
name: janeway
description: Mit Janeway Cloud bauen - Drive, Datenbanken, Workflows und Agenten über den MCP-Server "janeway" oder die REST-API. Nutzen, wenn Code oder Automationen auf Janeway zugreifen sollen oder die Person Janeway, Drive, Datenbanken, Workflows oder einen API-Schlüssel erwähnt.
---

# Janeway Cloud

Zwei Wege, nie vermischen:

1. **Im Gespräch** (du liest, legst an, startest): die Werkzeuge des MCP-Servers `janeway` (https://api.janeway.io/mcp). Die Person
   handelt mit ihren eigenen Rechten. Fehlen die Werkzeuge, sag: `/mcp` öffnen und bei "janeway" anmelden
   (Janeway-Konto mit zweitem Faktor).
2. **Im Code, der ohne Menschen läuft** (Skript, Server, Cron): REST-API `https://api.janeway.io/v1/<dienst>/…` mit
   `Authorization: Bearer $JANEWAY_API_KEY`. Pfade nie raten: die Spec `https://api.janeway.io/openapi.json` lesen
   (Feld `x-janeway-scope` nennt das nötige Recht).

## Arbeitsbereich

Zuerst `janeway_arbeitsbereiche` aufrufen und den Bereich nennen, in dem du arbeitest. Nie raten. Ein Schlüssel der
Organisation braucht in jedem Aufruf `X-Workspace-Id: <bereich>`.

## API-Schlüssel

Du legst nie selbst einen Schlüssel an und fragst nie danach, ihn ins Gespräch zu kopieren. Stattdessen:

1. Die kleinste nötige Menge Rechte bestimmen (`<dienst>:read|write|delete`; Dienste: drive, datenbanken,
   workflows und agents nur read|write, calendar, contacts, notes, tasks, mail).
2. Diesen Link geben: `https://console.janeway.io/schluessel?name=<projektname>&scopes=<recht1>,<recht2>`
   (für alle Bereiche einer Organisation zusätzlich `&org=1`, nur Org-Admins). Die Seite füllt nur vor; die Person
   prüft und legt selbst an. Drive-Ordner wählt sie dort selbst.
3. Die Person trägt den Schlüssel in `.env` als `JANEWAY_API_KEY` ein. Prüfe, dass `.env` in `.gitignore`
   steht. Lies den Schlüssel nur aus der Umgebung, nie in Ausgaben, Logs oder Commits.

## Grenzen (ehrlich sagen, nicht umgehen)

- **Schlüssel schreibt nur Entwürfe, live schaltet nur die Person.**
- Workflows bauen: Bausteine aus `GET /workflows/katalog` und `/workflows/katalog/{typ}`, dann `POST /workflows`
  bzw. `PATCH /workflows/{id}` zweistufig: erst mit `?pruefen=1` (liefert `rezept_hash`), dann mit diesem Hash
  speichern. Das ergibt einen Entwurf. `GET /workflows/{id}?graph=1` liefert den Graphen.
- Live gehen (Version anlegen, aktivieren) nur im Gespräch über MCP (`workflows_version`, `workflows_activate`), weil
  die Person zustimmt; per Schlüssel kommt dafür 409. Sag der Person, dass sie die Version bestätigen muss.
- Agenten: `POST /agents` per Schlüssel legt immer ausgeschaltet an, `PATCH` ändert nur den Entwurf. Einschalten
  macht die Person in der App Automations. Ein Schlüssel der Organisation darf ändern, nicht anlegen (403).
- Läufe mit KI-Baustein buchen Guthaben des Bereichs und scheitern bei leerem Guthaben; Schlüssel haben ein Limit je
  Minute.
- Fehler: 401 Schlüssel ungültig oder widerrufen, 403 Recht fehlt (Recht im Link ergänzen, neuen Schlüssel anlegen),
  429 Limit erreicht (Header `Retry-After` abwarten).
- Code-Hosting gibt es nicht. Datenbanken sind über die REST-API erreichbar, nicht per Postgres-Verbindung.

Anleitung: https://console.janeway.io/anleitungen/claude
