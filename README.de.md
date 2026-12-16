# Argus

*Deutsch · [English](README.md)*

**Eine KI-Plattform für IT-Infrastruktur und Unternehmenswissen. Kein Chatbot mit Datenbank.**

Argus läuft auf eigenen Servern, im Rechenzentrum oder auf einer eigenen VM in Azure. Es
verbindet ein Sprachmodell mit dem Wissen des Unternehmens, mit seinen Config-Repositories und
Servern und mit Werkzeugen, die nur unter Kontrolle laufen. Die Plattform entscheidet, was das
Modell lesen, ausführen und nach außen geben darf, und protokolliert es. Welches Modell
antwortet, entscheidet das Unternehmen: Claude von Anthropic über die API oder ein lokales
Modell, bei dem nichts das Haus verlässt. Der Chat im Browser ist
nur die Bedienoberfläche.

![Merge-Request-Karte mit der Änderung und dem echten Ergebnis des Prüflaufs gegen die Lab-Server](images/pruef-mr-karte.png)

**Inhalt:** [Was Argus ist](#was-argus-ist) · [Wofür](#wofür) · [Was Argus kann](#was-argus-kann) ·
[Beispiel: Git](#beispiel-argus-korrigiert-eine-netzwerk-konfiguration) ·
[Beispiel: Prüflauf](#beispiel-argus-prüft-eine-änderung-an-echten-servern-bevor-sie-gilt) ·
[Beispiel: IDE](#beispiel-entwickler-nutzen-argus-aus-ihrem-programmier-assistenten) ·
[Beispiel: Windows, Proxmox, NetBox](#beispiel-argus-schaut-auf-windows-server-proxmox-und-netbox) ·
[Beispiel: Rollen und Virenscan](#beispiel-rollen-virenscan-und-vertraulichkeit) ·
[Welches Modell](#welches-modell) · [Wie Argus gewachsen ist](#wie-argus-gewachsen-ist) · [Bilder](#bilder) ·
[Architektur](#architektur) · [Wie eine Aufgabe läuft](#wie-eine-aufgabe-läuft) ·
[Sicherheit](#sicherheit) · [Gemessen](#gemessen) · [Wohin es geht](#wohin-es-geht) ·
[Quellcode und Lizenz](#quellcode-und-lizenz)

## Was Argus ist

Ein typischer KI-Chatbot mit Datenbank legt Dokumente in einen Suchindex, gibt Treffer an ein
Modell und lässt es antworten. Was das Modell sehen und tun darf, steht im Prompt. Argus geht
anders vor: Es behandelt das Modell als fehleranfälligen Baustein, der sich durch präparierte
Inhalte täuschen lässt, und legt alle Entscheidungen über Rechte, Datenwege und Werkzeuge in die
Plattform außerhalb des Modells.

| Frage | Chatbot mit Datenbank | Argus |
|---|---|---|
| Wer entscheidet, was erlaubt ist? | das Modell, gesteuert über den Prompt | eine Policy Engine prüft jede Route, jedes Werkzeug und jeden Weg nach außen mit frischen Rechten aus der Datenbank; Unbekanntes wird gesperrt |
| Wer sieht welche Dokumente? | oft alle alles, was im Index liegt | Wissensbereiche (global, Abteilung, Projekt, persönlich, Infra/Netzwerk); der Index filtert, bevor ein Textabschnitt das Modell erreicht |
| Können Firmendaten abfließen? | je nach Anbieter und Vertrag | das Modell bekommt nur die Abschnitte, die die Person lesen darf, Passwörter aus Repositories sind vorher geschwärzt; hat ein Gespräch Firmendaten gelesen, ist darin jeder Weg ins Internet gesperrt; mit lokalem Modell verlässt nichts das Haus |
| Was passiert mit Code? | meist gar nichts oder direkt auf dem Server | er läuft in abgeschotteten Sandboxen ohne Netz, unter gVisor, mit eigenem Container je Chat |
| Lange Aufgaben | brechen beim Neustart ab | persistente Auftragswarteschlange mit Fortschritt, Abbruch und Wiederanlauf |
| Änderungen an Systemen | nicht vorgesehen oder ungeprüft | Vorschläge als Merge Request, geprüft in der Sandbox; Merge und Ausrollen bleiben bei Menschen |
| Nachweis | Chatverlauf | signiertes Auditprotokoll mit HMAC-Kette und Weitergabe an das SIEM |
| Modell | vom Anbieter vorgegeben | Claude über die API oder lokal; ein Wechsel ist eine Einstellung, und jede Person wählt im Chat aus den Modellen, die ihre Rolle nutzen darf |
| Kosten | pauschal je Platz oder unklar | Verbrauch je Tag, Konto und Modell sichtbar, Tageslimit je Rolle |
| Erweiterung | Umbau der Anwendung | abschaltbare Module, Fachworkflows, MCP-Werkzeuge, Auftragsarten |

Der Wert liegt nicht im Sprachmodell, sondern in der Plattform darum: Rechte, Abschottung,
Nachweis und Erweiterbarkeit. Erscheint ein besseres Modell, wird es eingesetzt, ohne dass Konten,
Wissensbereiche, Regeln oder Audit neu aufgebaut werden.

## Wofür

Argus ist für IT-Teams gebaut, die Server, Netze und Cloud-Ressourcen betreiben: Infrastruktur,
Netzwerk, Security, Workplace und Automatisierung. Ein allgemeiner Assistent wie Microsoft 365
Copilot kennt weder die Config-Repositories noch die Server der Firma und darf dort nichts
prüfen. Argus kennt beides, arbeitet im gewohnten Ablauf mit Git und Merge Requests mit und
ändert nie selbst etwas an laufenden Systemen.

| Bereich | Wobei Argus hilft |
|---|---|
| Infrastruktur und Netzwerk | Config-Repos lesen, Merge Requests reviewen, Ansible, Terraform, Bicep und PowerShell prüfen, Änderungen als Merge Request liefern, Prüfläufe gegen echte Server |
| Betriebswissen | Antworten aus Runbooks, Betriebshandbüchern, Richtlinien und Herstellerdokumentation mit Quellenangabe, getrennt nach Wissensbereichen; Einarbeitung neuer Kolleginnen und Kollegen |
| Entwicklung und Automatisierung | Argus-Werkzeuge direkt aus VS Code und dem Terminal nutzen (MCP), Skripte in der Sandbox prüfen und testen |
| Auswertung | Tabellen, Logs und Exporte in einer Sandbox ohne Internet auswerten, Ergebnis als Datei |
| IT-Sicherheit und Governance | Rollen, Policy, Auditprotokoll, SIEM-Anbindung, abschaltbare Module, Anmeldung über Entra ID, Kosten je Rolle begrenzt |

**Ein Beispiel.** Eine Kollegin fragt nach Ursache und Sofortmaßnahmen aus einem internen
Bericht. Argus sucht in den aufgenommenen Dokumenten und antwortet mit Quellen. Fragt sie im
selben Gespräch nach einer Web-Recherche, lehnt Argus ab: Dieses Gespräch hat Firmendaten
gelesen, also geht aus ihm nichts mehr ins Internet.

![Sperre nach Firmendaten: Im Gespräch mit einem internen Bericht weist Argus die Websuche ab, die Schritte tragen ein Schloss](images/sperre.png)

## Was Argus kann

### Wissen und Dokumente

- **Fragen an eigene Dokumente:** PDF, Word, OpenDocument, Excel, PowerPoint, EPUB, HTML und
  Text. Die Suche kombiniert Bedeutung (bge-m3) und Stichworte (BM25) und ordnet die Treffer mit
  einem Reranker. Kennungen wie Hostnamen, Ticket- oder Seriennummern trifft sie wörtlich. Die
  Quellenangabe kommt aus der Suche, nicht aus dem Modelltext, und kann deshalb nicht erfunden sein.
- **Bilder, Scans und Handschrift:** Seiten ohne Textebene, Fotos und Bildschirmfotos liest das
  Sprachmodell selbst und schreibt sie ab, Tabellen als Tabellen. Kein eigener OCR-Dienst.
- **Wissensbereiche:** global, Abteilung, Projekt, persönlich und der vertrauliche Bereich
  Infra/Netzwerk. Dokumente lassen sich einzeln freigeben, jede Person findet nur, was sie lesen darf.
- **Dateien im Chat:** Eine angehängte Datei landet im eigenen Bereich des Kontos; Ergebnisse
  stehen zum Herunterladen bereit und werden nach einer einstellbaren Frist gelöscht.
- **Webrecherche mit Quellen** über eine eigene Suchinstanz, strikt getrennt von Gesprächen mit
  Firmendaten.

### Auswerten und längere Aufgaben

- **Rechnen und Auswerten** in einer Sandbox ohne Internet (Python, Tabellen), die nur die
  genannten Dateien des Kontos bekommt.
- **Missionen und Unteragenten** für Aufgaben mit vielen Schritten, als Hintergrundauftrag mit
  Fortschritt im Chat.

### Infrastruktur und Netzwerk

- **Config-Repos als Wissen:** Freigegebene Git-Repositories (Gitea, weitere Anbieter über
  denselben Adapter) werden in den Bereich Infra/Netzwerk übernommen. Ansible, Terraform,
  Bicep, PowerShell und Gerätekonfigurationen (IOS, NX-OS, EOS, Junos) werden nach Blöcken
  mit Zeilenbereich zerlegt. Ein Geheimnis-Scan schwärzt Passwörter, Schlüssel und Tokens,
  bevor etwas in den Index kommt.
- **Arbeits-Sandbox je Chat:** Jeder Chat bekommt einen eigenen Container ohne Netz und ohne
  Root, mit OpenTofu, tflint, Bicep, PowerShell mit PSScriptAnalyzer und Pester, ansible-lint,
  yamllint und Python-Prüfung mit Tests. Argus checkt dort ein Repo aus, ändert Dateien, prüft
  und testet sie und zeigt den Diff.
  Der Container schläft bei Inaktivität verschlüsselt ein. Das Git-Token bleibt immer im Backend.
- **Merge-Request-Review:** Argus holt einen MR, legt Basis- und Arbeitsstand in die Sandbox,
  prüft automatisch nur die geänderten Dateien und schreibt ein Review in festen Kategorien:
  Syntax, Logik, Sicherheit, Idempotenz, Best Practice.
- **Änderungen als Merge Request:** Argus legt einen Branch `argus/*` an, committet und öffnet
  einen Merge Request, nach Bestätigung im Chat und nach einem Geheimnis-Scan. Merge, Tag und
  Force-Push sind ihm nicht erlaubt; Branch-Schutz erzwingt das Review durch Menschen.
- **Prüf-Runner mit Leserechten:** `ansible-playbook --check --diff`, `tofu plan` und Bicep
  what-if gegen freigegebene Zielumgebungen, mit Lesekonten und eigenem Service-Principal. Eine
  Vorprüfung ohne Netz sperrt, was im Check-Modus trotzdem etwas ändern würde (`check_mode: false`,
  lokale Befehle, Provider außerhalb des Spiegels). Gegen Produktion erst nach Freigabe durch eine
  zweite Person; den eigenen Antrag gibt niemand selbst frei. Das Ergebnis geht in den Chat und an
  den Merge Request. Ausrollen bleibt Sache der bestehenden Pipeline.
- **IDE-Anbindung über MCP:** Codex und Claude Code, in VS Code oder im Terminal, nutzen
  Wissenssuche, Fragen mit Quellen, Review, Dateiprüfung, Merge Requests und Prüfläufe über den
  MCP-Endpunkt von Argus, angemeldet über OAuth mit denselben Rollen wie im Browser.
  Bestätigungen erscheinen im Argus-Webinterface, damit sich kein IDE-Agent selbst freigibt. Auf
  Wunsch arbeitet der Assistent über Argus mit dem Modell der Firma.
- **Proxmox lesen:** Argus beantwortet Fragen zu Cluster, virtuellen Maschinen, Containern,
  Speicher, Sicherungen und letzten Aufgaben, etwa „Welche VMs haben keine Sicherung?“. Es nutzt
  dafür ein Token, das nur lesen darf, und schickt es nicht ab, wenn das Zertifikat des Servers
  nicht stimmt.
- **NetBox lesen:** Geräte, virtuelle Maschinen, IP-Adressen, Netze und VLANs aus der
  Dokumentation des Netzes, als Antwortquelle im Chat. Ändern kann Argus in NetBox nichts.
- **Prüfläufe mit NetBox und Proxmox:** Für Ansible-Prüfläufe wählt man Standort, Rolle oder Tag
  aus NetBox statt einer Inventardatei; wer freigibt, sieht die vollständige Hostliste.
  `tofu plan` rechnet gegen Proxmox aus, was sich ändern würde, ohne etwas zu ändern. Geändert wird
  weiter nur über Code im Repository und Merge Request.
- **Windows-Server über PowerShell, nur lesend:** Dienste, Updates, Laufwerke, Netz, Firewall,
  Ereignisprotokoll und lokale Konten über einen JEA-Endpunkt, der nur Lesebefehle anbietet.
  Argus schickt nur Befehle aus einer festen Liste, nie Skripttext, und jede Abfrage gibt eine
  zweite Person frei.

### Plattform

- **Policy Engine:** eine einzige Stelle entscheidet über jede Route, jedes Werkzeug, jeden Weg
  nach außen, jeden Missionsschritt und jeden Auftrag: erlauben, bestätigen oder sperren, immer
  mit Grund.
- **Rollen:** acht feste Rollen und eigene, mehrere je Konto; Administratoren sehen keine
  fremden Dateien. Anmeldung lokal oder über Microsoft Entra ID mit App-Rollen, MFA und
  Conditional Access aus Entra.
- **Modellwahl je Gespräch:** Jede Person wählt im Chat aus den Modellen, die ihre Rolle nutzen
  darf, etwa Claude Sonnet für den Alltag und Claude Opus für schwere Aufgaben. Die Plattform
  prüft das Recht bei jedem Aufruf, nicht nur in der Oberfläche.
- **Kostenkontrolle:** Argus zählt Aufrufe, Token und Kosten je Tag, Konto und Modell, ohne
  Inhalte zu speichern. Ein Tageslimit je Rolle begrenzt die Ausgaben; ist es erreicht, sagt
  Argus das deutlich, statt still auf ein anderes Modell zu wechseln. Der Monitor zeigt den
  Verbrauch von heute und den letzten sieben Tagen.
- **Virenscan:** ClamAV prüft Uploads, Bilder, Dokumente vor dem Indexieren und Archive aus
  Repositories, ohne Internet. Fällt der Scanner aus, werden Dateien abgewiesen.
- **Vertraulichkeitsbezeichnungen aus Microsoft Purview:** Argus liest die Bezeichnung aus Office-
  und PDF-Dateien und stuft das Gespräch danach ein, ohne Verbindung zu Microsoft. Die Einstufung
  eines Gesprächs bleibt auch nach einem Neustart erhalten.
- **Abschaltbare Module:** Wissensbasis, Dateien, Websuche, Cloud, MCP, Sandbox, Missionen,
  Unteragenten, Infra/IaC und IDE einzeln für das ganze Unternehmen.
- **Auftragswarteschlange** in PostgreSQL: lange Aufgaben überleben einen Neustart, zeigen
  Fortschritt und prüfen bei jedem Schritt die Rechte neu.
- **MCP-Client:** fremde Werkzeuge über MCP anbinden, je Server freigegeben, jeder Aufruf durch
  die Policy.
- **Nachvollziehbarkeit:** jeder Werkzeugschritt im Chat, Ablaufverfolgung im eigenen Haus,
  signiertes Auditprotokoll mit Weitergabe an das SIEM.
- **Zweisprachig:** Oberfläche und Meldungen auf Deutsch und Englisch.

### Betrieb

- **Geführte Installation** für Linux und Windows: lädt und prüft die Modelle, erzeugt alle
  Geheimnisse, rechnet Kontext und Parallelität aus der Grafikkarte aus und wählt die Engine
  (llama.cpp, vLLM oder SGLang). Lokale Modelle laufen immer in 4 Bit.
- **Zwei Betriebsarten:** Die Installation fragt, ob Claude über die API oder ein lokales Modell
  antwortet. Mit Claude allein braucht der Server keine Grafikkarte und lädt kein Sprachmodell,
  etwa eine VM auf Proxmox. Der API-Schlüssel liegt in Azure Key Vault oder
  als Geheimnis auf dem Server, nie im Chat und nie beim Modell.
- **Azure und on-prem gleichwertig:** Bicep-Vorlage für eine GPU-VM mit Key Vault und Managed
  Identity, `prepare-ubuntu.sh` und eine Prüfliste für eigene Server.
- **Offline-Paket** für Server ohne Internet; eine Registry ist optional.
- **Update und Rücksetzen** mit Sicherung vorher und automatischem Rücksetzen bei Fehler; ein
  Timer auf dem Server holt die freigegebene Version, ohne offenen Port nach innen.
- **Sicherung und Wiederherstellung** mit Manifest, Prüfsummen und getrenntem Schlüsselarchiv.
- **Mehrere Modelle** nebeneinander, mit eigener Messreihe vor jedem Wechsel (siehe
  [Welches Modell](#welches-modell)).
- **Mehrere Instanzen je Modell** mit Ausfallschutz, auch eine zweite auf dem Prozessor. Fällt
  eine aus, schreibt eine andere die Antwort weiter, auch mitten im Satz.

## Beispiel: Argus korrigiert eine Netzwerk-Konfiguration

Viele Firmen pflegen die Konfiguration ihrer Server, Switches und Cloud-Ressourcen als
Textdateien in **Git**, einer Versionsgeschichte für Dateien. Jede Änderung wird mit Autor und
Grund festgehalten. Bevor eine Änderung wirksam wird, wird sie als **Merge Request** vorgeschlagen:
Eine Kollegin oder ein Kollege schaut sie an, gibt sie frei, und erst dann rollt eine automatische
Pipeline sie aus. Dieses Vier-Augen-Prinzip verhindert, dass ein Tippfehler das Netz lahmlegt.

Argus arbeitet genau in diesem Ablauf mit. Es kann Fehler finden und beheben, aber nie selbst
etwas ausrollen. Das Beispiel unten zeigt einen echten Durchlauf mit einem Demo-Repository.

**1. Der Auftrag.** Ein Administrator schreibt im Chat: *"In der SNMP-Rolle unseres
Netzwerk-Repositorys landen Passwörter im Log und die Zertifikatsprüfung ist abgeschaltet. Behebe
beides, prüfe es und schlage die Änderung als Merge Request vor."*

**2. Argus arbeitet in einer abgeschotteten Kopie.** Argus kopiert das Repository in eine
Sandbox, die nur zu diesem Chat gehört: ein Container ohne Netzzugang und ohne Administratorrechte.
Dort liest es die Dateien, ändert sie und lässt dieselben Prüfwerkzeuge laufen, die auch ein Mensch
nutzen würde (hier `ansible-lint`). Bis hierhin verlässt nichts die Sandbox, und die echten
Systeme bleiben unberührt.

**3. Ein Mensch gibt frei.** Bevor etwas in Git geschrieben wird, zeigt Argus eine Freigabekarte
mit genau dem, was sich ändert: Repository, neuer Branch, geänderte Datei und der Unterschied
Zeile für Zeile (rot = entfernt, grün = hinzugefügt). Ein Geheimnis-Scan hat vorher geprüft, dass
kein Passwort in der Änderung steckt. Erst der Knopf *Genehmigen* lässt es weiterlaufen.

![Freigabekarte vor dem Merge Request: Repository, Branch, geänderte Datei und Diff, Knöpfe Genehmigen und Ablehnen](images/git-freigabe-karte.png)

*Die Freigabekarte: eine Zeile kommt dazu (`no_log: true` versteckt die Passwörter), eine fällt
weg (`validate_certs: false` hatte die Zertifikatsprüfung abgeschaltet). Die gelbe Warnung sagt,
dass das Dienstkonto selbst nach `main` mergen dürfte; das sollte der Administrator in Git
einschränken.*

**4. Argus legt den Merge Request an und erklärt ihn.** Nach der Freigabe legt Argus einen eigenen
Branch an (immer `argus/...`), committet die Änderung und öffnet den Merge Request. Im Chat erklärt
es, was es geändert hat, welche Prüfbefunde schon vorher da waren, und verlinkt den Merge Request.
Jeder Schritt steht mit seiner Dauer daneben.

![Nach der Freigabe: Prüfung mit ansible-lint, Branch und Merge Request angelegt](images/git-mr-ergebnis.png)

**5. Menschen entscheiden.** Eine Kollegin prüft den Merge Request wie gewohnt in Git und führt
ihn zusammen. Die vorhandene Pipeline der Firma rollt ihn aus. Argus darf nicht mergen, nicht
taggen, nicht mit Gewalt überschreiben und keine geschützten Branches anfassen; diese Regeln setzt
die Plattform durch, nicht das Wohlverhalten des Modells.

**Wer was darf**, legt ein Administrator je Repository fest: ob Argus überhaupt schreiben darf,
welche Branch-Namen es anlegen darf und welche Branches geschützt sind.

![Git-Verwaltung: freigegebene Repositories mit Schreibrecht und Branch-Mustern](images/git-verwaltung.png)

**Was das einer Firma bringt**

- **Kein Risiko für laufende Systeme:** Argus ändert nie direkt einen Server, Switch oder eine
  Cloud-Ressource. Es schlägt nur vor, Menschen entscheiden.
- **Lückenlos nachvollziehbar:** Jeder Vorschlag ist ein normaler Merge Request in Git, jede
  Aktion in Argus steht im signierten Auditprotokoll.
- **Spart Expertenzeit:** Problem finden, beheben, Prüfungen laufen lassen und die Beschreibung
  schreiben dauert rund eine Minute; die Fachkraft prüft nur noch.
- **Gemessen, nicht versprochen:** In einem Test mit 30 absichtlich fehlerhaften Änderungen hat
  Argus 30 von 57 Fehlern ganz allein korrigiert und fehlerfreien Code in 4 von 5 Fällen nicht
  angefasst. Was es nicht selbst behebt, findet die Prüfung zu 96 % und meldet es der Fachkraft
  (siehe [Gemessen](#gemessen)).

## Beispiel: Argus prüft eine Änderung an echten Servern, bevor sie gilt

Eine Änderung kann in der Datei richtig aussehen und auf dem Server trotzdem etwas anderes
bewirken als gedacht. Deshalb gibt es den **Prüflauf**: Argus fragt die echten Server, was die
Änderung bei ihnen verändern *würde*, ohne etwas zu verändern. Bei Ansible heißt das Check-Modus,
bei OpenTofu `plan`, bei Azure what-if. Das Beispiel unten ist ein echter Lauf gegen Testserver:
Ein Zeitserver soll durch einen neuen ersetzt werden.

**1. Die Verwaltung legt fest, wohin Argus schauen darf.** Für jede Umgebung trägt eine
Administratorin ein: welches Repository, welches Netz, welche Zugangsdaten (nur mit Leserecht)
und ob es ein Testbereich (Lab) oder Produktion ist. Alles andere ist für Argus nicht erreichbar,
auch technisch nicht: Die Prüfcontainer laufen in eigenen Netzen, die nur zu diesen Servern führen.

![Zielumgebungen in der Verwaltung: ein Lab- und ein Produktivstandort mit Repository, Netz und Zugangsart](images/pruef-ziele.png)

**2. Prüflauf im Lab.** Die Entwicklerin bittet im Chat: *"Ersetze den Zeitserver ntp2 durch
ntp3 und prüfe das gegen das Lab."* Argus ändert die Datei in seiner abgeschotteten Kopie, prüft
offline, ob der Lauf wirklich nur liest, und zeigt eine Karte mit der Änderung. Erst nach
*Genehmigen* fragt es die Lab-Server.

![Bestätigungskarte für den Prüflauf gegen das Lab: Ziel, Playbook, Vorprüfung bestanden und die Änderung](images/pruef-lab-karte.png)

**3. Das Ergebnis steht auf dem Merge Request.** Beide Lab-Server melden: Diese Zeile würde sich
ändern, sonst nichts, keine Fehler. Wenn Argus danach den Merge Request vorschlägt, schreibt es
dieses Ergebnis selbst auf die Karte. Es stammt aus dem Prüflauf, nicht aus der Zusammenfassung
des Sprachmodells. Ein fehlgeschlagener Lauf kann so nicht als Erfolg erscheinen.

![Merge-Request-Karte mit der Änderung und dem echten Ergebnis des Prüflaufs: 2 Hosts, 2 mit Änderungen, 0 Fehler](images/pruef-mr-karte.png)

**4. Produktion nur mit zweiter Person.** Für den Prüflauf gegen die Produktivserver zeigt Argus
dieselbe Karte, mit dem Hinweis, dass ein zweiter Mensch zustimmen muss. Der Antrag landet unter
*Freigaben*. Freigeben darf jeder mit dieser Berechtigung, nur nicht die Person, die ihn gestellt
hat. Die Freigabe verfällt nach 24 Stunden.

![Prüflauf gegen Produktion: Karte mit Hinweis auf die Freigabe durch eine zweite Person](images/pruef-prod-karte.png)

![Seite Freigaben: offener Antrag mit Freigeben und Ablehnen, darunter die letzte Entscheidung mit Ergebnis](images/pruef-freigabe.png)

**5. Das Ergebnis geht an die Kolleginnen, die entscheiden.** Auf Wunsch schreibt Argus das
Ergebnis des Produktiv-Prüflaufs als Kommentar an den Merge Request, wieder erst nach
Bestätigung. Wer den Merge Request prüft, sieht damit schwarz auf weiß, was die Änderung auf den
echten Servern bewirken wird. Ausrollen tut weiterhin die bestehende Pipeline, nicht Argus.

![Bestätigungskarte für den Kommentar am Merge Request mit dem Ergebnis des Produktiv-Prüflaufs](images/pruef-kommentar.png)

**Was das bringt**

- **Überraschungen vor dem Ausrollen finden:** Man sieht pro Server, was sich ändern würde, bevor
  es sich ändert.
- **Kein Zugriff zum Ändern:** Argus nutzt nur Konten mit Leserecht. Eine Vorprüfung ohne Netz
  stoppt alles, was im Check-Modus doch etwas verändern könnte.
- **Vier Augen für Produktion:** Niemand gibt seinen eigenen Antrag frei, und jeder Schritt steht
  im Auditprotokoll.

## Beispiel: Entwickler nutzen Argus aus ihrem Programmier-Assistenten

Viele Entwickler schreiben Code zusammen mit einem KI-Assistenten wie Codex oder Claude Code, in
VS Code oder im Terminal. Von sich aus wissen diese Assistenten nichts über die Firma: nicht ihre
Dokumente, nicht ihre Repositories, nicht ihre Server. Argus verbindet sie damit, aber nur mit
dem, was die Person sehen darf, und alles, was etwas verändert, gibt ein Mensch in Argus frei.

**1. Einmal anmelden.** Der Assistent bittet um Zugriff. Im Browser öffnet sich eine Seite von
Argus, die genau zeigt, welches Werkzeug fragt, für welches Konto und wofür: lesen, Änderungen
vorschlagen, Prüfläufe anfordern. Erst nach *Zulassen* steht die Verbindung. Jede Person kann sie
jederzeit wieder trennen.

![Zustimmungsseite: Eine IDE bittet um Zugriff auf ein Argus-Konto und nennt die Berechtigungen](images/ide-zustimmung.png)

**2. Der Assistent bekommt zwölf Argus-Werkzeuge.** In VS Code erscheint Argus als verbundener
Server: Wissensbasis durchsuchen, mit Quellen fragen, Repositories auflisten, Merge Request
prüfen, Dateien prüfen, Änderung vorschlagen, Prüflauf anfordern. Werkzeuge, die nur lesen, sind
als solche markiert.

![Claude Code in VS Code: Argus verbunden mit zwölf Werkzeugen](images/ide-vscode-werkzeuge.png)

**3. Fragen und prüfen.** Der Entwickler fragt im Editor, etwa *„Wann ist das Wartungsfenster im
Lab?“* oder *„Prüf meine Änderung am Playbook“*. Argus antwortet aus der Wissensbasis mit Quellen
und prüft in seiner abgeschotteten Sandbox, mit denselben Rechten wie im Browser. Repositories und
Dokumente über der Einstufung *intern* bleiben verborgen, weil diese Assistenten mit
Cloud-Modellen arbeiten.

**4. Änderungen nur mit Freigabe im Browser.** Schlägt der Assistent einen Merge Request, einen
Kommentar oder einen Prüflauf vor, passiert noch nichts. Die Anfrage erscheint in der Glocke von
Argus; erst *Genehmigen* dort startet sie. Der Assistent kann seine Anfrage nicht selbst
freigeben, und für die Produktion muss weiterhin eine zweite Person zustimmen.

![Die Glocke zeigt zwei offene Freigaben aus der IDE neben dem IDE-Chat](images/ide-glocke.png)

**5. Auf Wunsch: das Modell von Argus.** Statt eines eigenen Cloud-Kontos je Person kann der
Assistent auch über Argus arbeiten. Claude Code nutzt dann das Claude-Konto der Firma oder das
lokale Modell, Codex das lokale Modell. Rechte, Tageslimit und Protokoll gelten wie im Chat; mit
dem lokalen Modell bleibt auch das Gespräch mit dem Assistenten in der Firma.

**Was das bringt**

- **Firmenwissen im Editor:** Antworten mit Quellen aus den eigenen Dokumenten, genau dort, wo der
  Code entsteht.
- **Dieselben Regeln wie im Browser:** dasselbe Konto, dieselben Rollen, dieselben Grenzen; jeder
  Aufruf steht im Audit-Protokoll.
- **Menschen entscheiden:** Änderungen passieren erst nach einem Klick in Argus, nie durch den
  Assistenten allein.

## Beispiel: Argus schaut auf Windows-Server, Proxmox und NetBox

Viele Fragen im Betrieb kommen nicht aus Git, sondern von laufenden Systemen: Läuft der Dienst
noch? Welche virtuellen Maschinen haben keine Sicherung? Welche IP-Adresse ist frei? Argus fragt
diese Systeme selbst ab, immer nur lesend. Abfragen an Produktivserver gibt eine zweite Person
frei.

**1. Windows-Server, nur lesend.** Eine Administratorin meldet Probleme auf einem SQL-Server und
bittet Argus nachzusehen. Argus schlägt drei feste Lesebefehle vor: Dienste, Laufwerke und
Ereignisprotokoll. Freie Skripte schickt es nie. Auf dem Server lässt ein JEA-Endpunkt ohnehin
nur Lesebefehle zu. Bietet er mehr an, verweigert Argus die Abfrage.

![Bestätigungskarte: Ziel, Server, JEA-Endpunkt und die drei Lesebefehle, Hinweis auf Freigabe durch eine zweite Person](images/ps-karte.png)

**2. Eine zweite Person gibt frei.** Der Antrag erscheint unter *Freigaben*. Freigeben darf nur
jemand mit der Rolle Infra-Experte, nie die Person, die gefragt hat.

![Seite Freigaben: offene Windows-Abfrage mit Freigeben und Ablehnen, darunter frühere Entscheidungen](images/ps-freigabe.png)

**3. Argus wertet aus.** Das Ergebnis kommt als Tabellen in den Chat. Auf Nachfrage fasst Argus
zusammen, was kaputt und was dringend ist: Der SQL-Server-Agent ist heute früh abgestürzt, und
das Datenlaufwerk ist zu 95 % voll.

![Zusammenfassung im Chat: SQL-Server-Agent gestoppt, Datenplatte fast voll, nächste Schritte](images/ps-auswertung.png)

**4. Proxmox und NetBox fragen.** Dieselbe Person fragt nach dem Proxmox-Cluster und bekommt
Auslastung je Knoten, die VMs ohne Sicherung und den fehlgeschlagenen Lauf der letzten Nacht.
Aus NetBox nennt Argus Netz, VLAN und freie Adressen für einen neuen Webserver. Ändern kann es in
beiden Systemen nichts.

| | |
|---|---|
| ![Antwort zum Proxmox-Cluster: Tabelle mit CPU und RAM je Knoten, VMs ohne Sicherung, fehlgeschlagene Sicherung](images/proxmox-cluster.png) | ![Antwort aus NetBox: Netz und VLAN der Webserver und drei freie Adressen](images/netbox-adresse.png) |
| Proxmox: Auslastung und Sicherungen | NetBox: Netz, VLAN und freie Adressen |

**5. Prüfläufe mit Hosts aus NetBox und Plan gegen Proxmox.** Für einen Ansible-Prüflauf holt
sich Argus die Server aus NetBox, hier alle Linux-Server am Standort Hamburg. Wer freigibt, sieht
die vollständige Liste. Mit OpenTofu rechnet Argus gegen Proxmox aus, was ein Plan anlegen,
ändern oder löschen würde, ohne etwas zu tun.

| | |
|---|---|
| ![Bestätigungskarte des Ansible-Prüflaufs mit Inventar aus NetBox nach Standort und Rolle](images/ansible-netbox-karte.png) | ![Ergebnis des Prüflaufs: je Server, welche Zeilen sich ändern würden](images/ansible-netbox-ergebnis.png) |
| Ansible-Prüflauf, Hosts aus NetBox | Was sich auf den Servern ändern würde |
| ![Ergebnis von tofu plan gegen Proxmox: eine neue VM, nichts geändert, nichts gelöscht](images/tofu-plan-ergebnis.png) | |
| `tofu plan` gegen Proxmox: eine neue VM | |

*Windows-Server, Proxmox und NetBox sind in diesen Aufnahmen Nachbauten mit erfundenen Daten.
Echt sind Argus selbst, die Freigaben, der Ansible-Prüflauf gegen zwei Linux-Server, der
`tofu plan` und die Antworten des lokalen Modells Qwen 4.*

**Was das bringt**

- **Antworten aus dem echten Zustand:** nicht aus veralteter Doku, sondern aus dem, was Server,
  Cluster und NetBox gerade melden.
- **Kein Risiko für laufende Systeme:** nur Lesekonten und feste Befehle, Produktion nur mit
  zweiter Person.
- **Ein Ort für alles:** Windows, Proxmox, NetBox, Git und Dokumente in einem Gespräch, mit
  denselben Rollen und demselben Audit.

## Beispiel: Rollen, Virenscan und Vertraulichkeit

**Rollen und Rechte.** Was eine Person in Argus darf, steht in ihren Rollen, Recht für Recht:
welches Modell, welche Wissensbereiche, ob sie Prüfläufe beantragen oder freigeben darf. Acht
Rollen sind fertig eingerichtet, eigene lassen sich anlegen. Mit Entra ID kommen die Rollen aus
den App-Rollen der Firma.

| | |
|---|---|
| ![Rollen Infra-Nutzer und Infra-Experte im Vergleich: nur der Experte hat das Recht zum Freigeben](images/rollen-infra.png) | ![Rolle eines Kontos ändern in der Kontenverwaltung](images/rollen-zuordnung.png) |
| Infra-Nutzer und Infra-Experte: nur der Experte gibt frei | Rollen eines Kontos ändern |

**Virenscan.** Jede hochgeladene Datei, jedes Dokument vor dem Indexieren und jedes Archiv aus
einem Repository prüft ClamAV, ohne Internet und auch in verschachtelten ZIP-Dateien. Ein Fund
wird abgewiesen und steht im Monitor und im Auditprotokoll. Fällt der Scanner aus, nimmt Argus
keine Dateien an.

| | |
|---|---|
| ![Upload einer ZIP-Datei abgewiesen: Virenscan hat eine Testsignatur gefunden](images/virenscan-upload.png) | ![Monitor mit Zustand des Virenscanners und den letzten Funden](images/virenscan-monitor.png) |
| Upload abgewiesen (harmlose EICAR-Testdatei) | Zustand des Scanners und letzte Funde im Monitor |

**Vertraulichkeitsbezeichnungen.** Trägt eine Word-, Excel-, PowerPoint- oder PDF-Datei eine
Bezeichnung aus Microsoft Purview, liest Argus sie selbst aus der Datei, ohne Verbindung zu
Microsoft, und stuft das Gespräch danach ein. Welche Bezeichnung welcher Stufe entspricht, legt
die Verwaltung fest.

| | |
|---|---|
| ![Verwaltung: Purview-Bezeichnungen den Stufen von Argus zuordnen](images/purview-zuordnung.png) | ![Angehängte Word-Datei, von Argus als vertraulich erkannt](images/purview-upload.png) |
| Bezeichnungen den Stufen zuordnen | Datei beim Anhängen als „vertraulich“ erkannt |

*Die Datei mit Bezeichnung ist selbst erzeugt, nicht aus einem echten Microsoft-Mandanten.*

## Welches Modell

Argus trennt die Plattform vom Sprachmodell. Rechte, Wissensbereiche, Sperren, Audit und
Werkzeuge sind dieselben, egal welches Modell antwortet. Zwei Wege sind eingebaut:

| | Claude über die API | Lokales Modell |
|---|---|---|
| Modelle | Claude Sonnet als Vorgabe, Claude Opus für schwere Aufgaben, Claude Haiku für interne Kleinaufgaben | Qwen4-35B-A3B, wählbar auch der Vorgänger Qwen3.6 |
| Hardware | keine Grafikkarte für das Sprachmodell nötig | Grafikkarte mit mindestens 16 GB |
| Daten | die für eine Antwort nötigen Textabschnitte gehen an Anthropic | nichts verlässt das Haus |
| Kosten | nach Verbrauch, je Rolle begrenzt, im Monitor sichtbar | Strom und Hardware |
| Stärke | große, aktuelle Modelle ohne eigene Modell-Hardware; die Wahl je Gespräch passt Qualität und Kosten an die Aufgabe an | volle Kontrolle, auch ohne Internet |

![Modellauswahl im Chat im Claude-Betrieb: Claude Sonnet 5.5 als Vorgabe neben dem Eingabefeld](images/modellwahl.png)

Was in beiden Fällen gleich bleibt: Das Modell sieht nur, was die Person lesen darf. Passwörter
und Schlüssel aus Repositories werden vor dem Index geschwärzt. Websuche und Firmendaten kommen
nie im selben Gespräch zusammen. Werkzeuge, Freigaben und Sandboxen entscheidet die Plattform,
nicht das Modell.

**Vertrauliches automatisch lokal.** Wer beide Wege betreibt, kann einen Schalter setzen: Sobald
ein Gespräch Firmendaten gelesen hat, antwortet darin nur noch das lokale Modell, auch für den
Rest des Gesprächs. Ohne lokales Modell sperrt Argus die Antwort mit klarer Meldung, statt die
Daten doch an Claude zu geben.

Für Claude nutzt Argus die offiziellen Schnittstellen von Anthropic mit Zwischenspeicher für
wiederkehrende Anweisungen, damit lange Gespräche günstig bleiben. Fällt die API aus, kann Argus
auf Wunsch auf das lokale Modell ausweichen. Wegen eines erreichten Tageslimits wechselt es nie
still das Modell.

## Wie Argus gewachsen ist

Am Anfang stand eine fertige Lösung, bei der jede Anfrage von Hand als Agenten-Aufruf markiert
werden musste. Daraus wurde Schritt für Schritt ein eigener Agent und schließlich eine Plattform
für Unternehmen. Auch die Grundlage ist erst nach und nach gewachsen.

| Stufe | Was dazukam |
|---|---|
| Anfang | eigener Agent statt fertiger Chat-Lösung: lokales Modell, Dokumentensuche mit Quellen (RAG), Werkzeugaufrufe, die das Modell selbst wählt, Nachdenken vor schwierigen Antworten |
| Ausbau | Webrecherche über eine eigene SearXNG-Instanz statt des kostenpflichtigen Cloud-Dienstes Tavily, Rechen-Sandbox, Aktionen nur mit Rückfrage, Dateizugriff über MCP, Sprache und Telegram |
| Charakter und Gedächtnis | Verhalten, Fähigkeiten und Arbeitsweise in eigenen Dateien (Soul, Skills, Agents), Gedächtnis, das aus Gesprächen dazulernt, Missionen mit Unteragenten, Scans und Bilder |
| Eigene Oberfläche | erst Chainlit, dann Open WebUI, heute eine selbst gebaute Weboberfläche mit Dashboard, Sprachkonsole und Messwerten, die Rollen und Rechte kennt |
| Phasen 0 bis 5 | Policy Engine, Rollen, Wissensbereiche, Regeln für Wege nach außen, Verschlüsselung je Konto, Audit und SIEM, Entra ID, MCP-Freigabe je Server |
| Phase 6 | abschaltbare Module mit verständlichen Sperrhinweisen, Oberfläche auf Deutsch und Englisch |
| Phase 7 | Auftragswarteschlange mit Fortschritt, Abbruch, Wiederanlauf und getrennten Workern |
| Phase 8 | Update und Rücksetzen, Offline-Paket, Azure und on-prem, Engine-Auswahl, Geheimnisse aus Key Vault, Lasttest |
| Phase 9 | Gitea-Anbindung, Arbeits-Sandbox je Chat, Werkzeugketten für IaC, Wissensbereich Infra/Netzwerk, Merge-Request-Review |
| Phase 10 | Git schreiben: Branch, Commit und Merge Request nach Bestätigung |
| Phase 11 | Prüf-Runner mit Leserechten: Ansible-Check, `tofu plan` und Bicep what-if, Vier-Augen-Freigabe für Produktion |
| Phase 12 | IDE-Anbindung über MCP für Codex und Claude Code: Anmeldung mit OAuth, Freigabe im Browser, lokales Argus-Modell für die IDE |
| Phase 13, Teil 1 | neues lokales Modell Qwen 4: mehr Aufgaben richtig gelöst, mehr Fehler gefunden, mehr Text auf einmal |
| Ausrichtung auf IT-Infrastruktur | Claude über die API als zweiter Modellweg, Modellwahl je Gespräch nach Rolle, Kosten und Tageslimit je Rolle, Vertrauliches automatisch lokal, Programmier-Assistenten über Argus an Claude, Installation ohne Grafikkarte, Python-Prüfung in der Arbeits-Sandbox; Funktionen außerhalb der IT entfernt |
| Proxmox und NetBox | Proxmox und NetBox lesend im Chat, `tofu plan` gegen Proxmox, Ansible-Prüfläufe mit Hosts aus NetBox |
| Phase 13, Teil 2 | Windows-Server lesend über PowerShell und JEA, Virenscan mit ClamAV, Vertraulichkeitsbezeichnungen aus Microsoft Purview, mehrere Modell-Instanzen mit Ausfallschutz |
| Als Nächstes | Abnahme mit Claude und Tests an echten Windows-, Proxmox- und NetBox-Systemen beim ersten Kunden, Auslieferung als fertige Images |
| Danach | persönliches Gedächtnis, Hausregeln, Dokumentwerkzeuge und Verbesserungsvorschläge: Argus lernt dazu, Menschen geben frei (siehe [Wohin es geht](#wohin-es-geht)) |

## Bilder

| | |
|---|---|
| ![Web-Recherche in einem eigenen Gespräch: Suchen, gelesene Seiten, Antwort mit Quellen](images/recherche.png) | ![Ein Benutzer hängt eine Tabelle an, Argus wertet sie in der Sandbox aus und legt das Ergebnis als CSV ab](images/datei-auswertung.png) |
| Web-Recherche mit Quellen in einem eigenen Gespräch | Tabelle auswerten in der Sandbox ohne Internet |
| ![Ein Foto im Chat: Argus liest das Typenschild eines Motors](images/bild-im-chat.png) | ![Frage an ein gescanntes Prüfprotokoll ohne Textebene](images/scan-im-chat.png) |
| Foto eines Typenschilds lesen | Gescanntes Protokoll ohne Textebene: Werte außerhalb der Toleranz |
| ![Frage an die eigenen Dokumente: Suchschritt, gefundene Dokumente mit Relevanz, Antwort](images/chat-dokumente.png) | ![Monitor für Administratoren: Durchsatz, Auslastung, Werkzeugaufrufe, Auditprotokoll](images/monitor.png) |
| Frage an die eigenen Dokumente mit Quellen | Monitor für Administratoren |

*Die Aufnahmen zeigen Argus mit dem lokalen Modell Qwen3.6-35B-A3B. Dokumente, Firmen und Namen
darin sind erfunden.*

## Architektur

Das Modell erzeugt und versteht Text und Bilder und schlägt Werkzeugaufrufe vor. Alles andere ist
Plattform: Das Backend (FastAPI) und der Agent (LangGraph) steuern die Schritte, versionierte
Prompts und Fachcode legen die Arbeitsweise fest, die Policy Engine entscheidet über jede Aktion.
Wissen liegt in Dokumenten, Suchindex und Datenbank und wird nicht in das Modell trainiert. Neue
Fähigkeiten entstehen als Werkzeug, Modul oder Auftragsart, nicht durch neues Training. Ob das
Modell lokal läuft oder Claude über die API antwortet, ändert an diesem Aufbau nichts.

```mermaid
flowchart LR
  subgraph Clients
    WEB["Browser"]
    IDE["Codex · Claude Code<br/>VS Code oder Terminal, über MCP"]
  end
  subgraph Argus["Argus, ein Docker-Stapel"]
    CAD["caddy<br/>TLS, Ports 80/443"]
    API["rag-backend<br/>FastAPI · Agent · Policy · Oberfläche"]
    subgraph INT["Netz intern, ohne Ausgang"]
      LLM["llm, optional<br/>llama.cpp · vLLM · SGLang"]
      EMB["embed · rerank"]
      DB[("postgres · qdrant")]
      VO["phoenix<br/>Ablaufverfolgung"]
    end
    subgraph SBX["Sandboxen, ohne Netz, gVisor"]
      CS["calc-sandbox"]
      SM["sandbox-manager"]
      WS["Arbeits-Sandbox<br/>je Chat"]
    end
    SX["searxng"]
  end
  GIT[("Git-Server<br/>z. B. Gitea")]
  INF[("Proxmox · NetBox")]
  SIEM[("SIEM")]
  ANT(("Claude API<br/>Anthropic"))
  WEB --> CAD --> API
  IDE --> CAD
  API -->|"lokal"| LLM
  API -->|"oder per API"| ANT
  API --> EMB
  API --> DB
  API --> CS
  API --> SM --> WS
  API -->|"lesen, Merge Request"| GIT
  API -->|"nur lesen"| INF
  API -->|Audit| SIEM
  API --> SX -->|Websuche| NET((Internet))
```

| Netz | Ausgang | Wer darin hängt |
|---|---|---|
| intern | nein | lokales Modell, Suche, Datenbanken, Ablaufverfolgung, Backend |
| backend | ja | Backend (auch zur Claude API), Suchinstanz |
| sandbox, sandbox-ctl | nein | Rechen-Sandbox, Sandbox-Manager, Backend |
| Arbeits-Sandboxen | gar keins | je Chat ein Container |
| edge | Eingang | nur caddy und Backend |

Jeder Container läuft ohne Linux-Rechte (`cap_drop: ALL`, `no-new-privileges`), mit Grenzen für
Speicher und Prozesse. Nur der Sandbox-Manager hat Zugriff auf Docker, und er startet nur
Container nach festem Muster. Basis-Images sind per Digest festgelegt, Python-Pakete per SHA-256.
Dass nur Backend und Suchinstanz ins Internet kommen, prüft das CI bei jeder Änderung.

## Wie eine Aufgabe läuft

Beispiel: Jemand aus dem Netzwerkteam bittet Argus, einen Merge Request zu prüfen.

1. **Identität:** Die Policy prüft Konto, Rollen, Modul und erlaubte Werkzeuge.
2. **Holen:** Das Backend holt den MR mit seinem Dienstkonto vom Git-Server. Das Token verlässt
   das Backend nie.
3. **Sandbox:** Basis- und Arbeitsstand kommen in die Arbeits-Sandbox des Chats. Ab jetzt gilt
   das Gespräch als vertraulich, jeder Weg ins Internet ist gesperrt.
4. **Prüfen:** Passende Prüfungen laufen als Aufträge nur auf den geänderten Dateien, ohne Netz.
5. **Bewerten:** Das Modell bewertet die Befunde, ergänzt eigene und schreibt das Review in
   festen Kategorien. Will es etwas ändern, schlägt es einen Merge Request vor, den die Person
   im Chat bestätigt.
6. **Nachweis:** Jeder Schritt steht im Chat und im Auditprotokoll, mit Commit-SHA und Hash des
   Diffs.

Bei einer Frage an Dokumente ist es derselbe Weg: Die Suche filtert auf die Wissensbereiche, die
das Konto lesen darf, nur ausgewählte Abschnitte gehen an das Modell, die Quellenliste kommt aus
der Suche.

## Sicherheit

Prompt Injection lässt sich im Modell nicht zuverlässig verhindern. Deshalb hängt die Sicherheit
an Rechten, Freigaben und Abschottung, nicht daran, dass sich das Modell richtig verhält.

| Argus ist sicher, weil … | Prüfbar über |
|---|---|
| das Modell selbst nichts hinausschicken kann: Werkzeuge ruft nur die Plattform auf, und nur Backend und Suchinstanz erreichen das Internet | Netzprüfung `setup/check_networks.py` im CI |
| Firmendaten und Internet nie im selben Gespräch zusammenkommen | Tests der Regeln, Agenten-Messung (Gruppe Sicherheit) |
| jede Person nur sieht, was sie darf | Testmatrix aller Routen und Werkzeuge gegen jede Rolle |
| Code nur in Sandboxen ohne Netz läuft, nie auf dem Server | Compose-Datei, Tests der Sandboxen unter runc und gVisor |
| Änderungen nur als Merge Request entstehen und Menschen mergen | Rechte des Git-Dienstkontos, Branch-Schutz |
| keine Schadsoftware in Index, Chat oder Sandbox gelangt | ClamAV vor jeder Verarbeitung, ohne Scanner keine Annahme, Tests mit EICAR auch in verschachtelten Archiven |
| fremde Inhalte als Daten gelten, nicht als Anweisung | Agenten-Messung mit Injection in Dokument, Webseite und Repo |
| alles nachvollziehbar ist | HMAC-verkettetes Audit, Weitergabe an das SIEM |
| gespeicherte Daten je Konto verschlüsselt sind | AES-256-GCM, Hauptschlüssel lokal oder in Azure Key Vault |

Was daraus nicht folgt: Argus ist kein TISAX-Nachweis, macht die relevanten Eigenschaften aber
prüfbar. Wer Root auf dem Server hat, kommt zur Laufzeit an Daten. Unveränderlich ist das Audit
erst im SIEM. Mit Claude gehen die Textabschnitte eines Gesprächs an Anthropic; wer das für
Firmendaten nicht will, schaltet sie automatisch auf das lokale Modell um.

## Gemessen

Gemessen mit dem lokalen Modell auf einem PC mit einer RTX 5070 Ti (16 GB), also einer
Grafikkarte aus dem Handel, und dem Sprachmodell Qwen4-35B-A3B. Argus nutzt es seit Dezember
2026; der Vorgänger war Qwen3.6-35B-A3B. Zeilen mit * sind noch mit dem Vorgänger gemessen. Die
Messreihen mit Claude folgen mit dem ersten Betrieb über die API; es sind dieselben Testfälle. Die
Werte belegen den Entwicklungsstand, nicht die Kapazität auf der Zielhardware. Alle Messreihen
liegen im Quellrepo und lassen sich wiederholen. Die Testfälle sind absichtlich schwer und
enthalten versteckte Fehler und Angriffe.

| Was | Ergebnis | Einordnung |
|---|---|---|
| Dokumentensuche: richtiges Dokument an erster Stelle | 96 % von 60 Fragen (vor dem Umbau 67 %), 0,17 s auf der Grafikkarte | sehr gut |
| Ganzer Agent: Aufgaben richtig gelöst | 95 von 96 (Vorgänger: 91), 46 s im Median, auch mit versteckten Anweisungen in Dokumenten und Webseiten | sehr gut: nur noch eine Aufgabe falsch, dafür wartet man länger auf die Antwort (Vorgänger: 24 s) |
| Merge Request prüfen | 55 von 57 absichtlich eingebauten Fehlern gefunden (96 %; Vorgänger: 52), 52 s im Median | sehr gut: Die Fachkraft bekommt fast jeden Fehler gemeldet |
| Fehler selbst beheben und als Merge Request vorschlagen * | 30 von 57 Fehlern ohne menschliche Hilfe korrigiert, 24 Merge Requests in je rund einer Minute. Fehlerfreien Code ließ Argus in 4 von 5 Fällen unverändert. Argus darf eine Zeile nur ändern, wenn es dafür einen konkreten Fehler nennen kann; das senkte unnötige Änderungen von 144 auf 14 Zeilen | gut für ein kleines Modell auf einer einzelnen Grafikkarte. Was Argus nicht selbst behebt, meldet das Review, und jeder Merge Request wird ohnehin von einem Menschen geprüft. Mit größeren Modellen soll der Anteil steigen |
| Scans, Fotos und Handschrift * | 111 von 111 Prüfungen auf 11 Testseiten; Ziffernfehler erst unter 150 dpi oder bei 4 pt Schrift | sehr gut |
| Geschwindigkeit | 81 bis 84 Token/s (ein Token ist etwa ein Wortteil) | schneller, als man mitlesen kann |
| Zehn Anfragen gleichzeitig | keine Fehler; das erste Wort kommt nach 8,4 s im Median, bei ein oder zwei Anfragen nach 0,1 s | eine Grafikkarte aus dem Handel reicht für eine kleine Gruppe; für zehn Personen, die genau gleichzeitig fragen, braucht es eine größere Karte oder eine zweite Instanz |
| Text, den eine Anfrage fassen kann | 100.000 Token, vorher 72.000 | deutlich über hundert Seiten auf einmal |
| Automatische Tests | über 1.900 Tests, dazu Tests gegen echte Datenbanken, Git und Sandboxen | prüfen jede Änderung, bevor sie ausgeliefert wird |

**Was das neue Sprachmodell gebracht hat:** Es löst mehr Aufgaben richtig, findet mehr Fehler und
kann mehr Text auf einmal lesen. Der Preis: Lange Dokumente liest es auf dieser Grafikkarte
langsamer ein. Der Wechsel war eine Einstellung; Konten, Rechte und Daten blieben unverändert.

## Wohin es geht

Argus ist so gebaut, dass neue Fähigkeiten demselben Muster folgen: eine Aktion im Katalog, ein
Modul zum Abschalten, eine Datenquelle als Wissensbereich, MCP-Server oder Fachworkflow, lange
Abläufe als Auftragsart und eine eigene Messreihe. Damit erben sie Rechte, Sperren, Audit und
Abschaltbarkeit, ohne dass Modell, Oberfläche oder Sicherheitsmodell neu gebaut werden.

**Als Nächstes**

- **Abnahme mit Claude:** Ein fertiges Prüfprogramm testet beim Kunden mit dessen Schlüssel die
  Anbindung, Werkzeuge, Bilder und Kostenbuchung und danach die großen Messreihen, mit fester
  Kostengrenze.
- **Erster Einsatz an echten Systemen:** Windows-Server, Proxmox und NetBox einer Firma statt
  Nachbauten, dazu Entra ID und Purview im echten Mandanten.
- **Auslieferung als fertige Images** mit geführter Installation.

**Danach: Gedächtnis, Hausregeln und Dokumente**

Argus soll aus seiner Arbeit dazulernen, aber unter Aufsicht: Es schlägt vor, was es sich merken
oder besser machen will, und Menschen geben frei, was dauerhaft bleibt.

- **Persönliches Gedächtnis:** Argus merkt sich Rolle, Zuständigkeiten, Arbeitsweise und
  Vorlieben einer Person, nie Inhalte aus Dokumenten, Tickets oder Code. Jede Person sieht ihre
  Erinnerungen im Browser, kann sie ändern, löschen oder das Gedächtnis ganz abschalten.
  Administratoren sehen fremde Erinnerungen nicht.
- **Hausregeln je Wissensbereich:** kurze, gepflegte Regeln wie „Changes gehen ins CAB“, die
  Argus in jedem passenden Gespräch beachtet. Argus darf Regeln nur vorschlagen; eingetragen
  werden sie von einer Person mit Kuratorrecht, mit Versionen und Audit.
- **Dokumente erzeugen:** PowerPoint, Word, Excel und PDF aus festen Vorlagen in der Sandbox ohne
  Internet, mit Quellenverzeichnis, bearbeitbaren Diagrammen und der Vertraulichkeitsstufe des
  Gesprächs im Dokument.
- **Verbesserungsvorschläge:** Daumen hoch oder runter je Antwort und eine anonyme Auswertung
  im Monat, nur Themen, die mehrere Personen betreffen. Daraus schlägt Argus vor, wo eine
  Hausregel, ein Skill oder ein Dokument fehlt; entscheiden tut der Kurator.
- **Kleinere Bausteine:** Prüfpflicht vor dem Commit, Rückgängig je Schritt in der
  Arbeits-Sandbox, Aufgabenliste, Rückfragen mit Knöpfen und ein Plan-Modus ohne Schreibrechte.
- **Später:** Skill-Vorschläge aus erfolgreich erledigten Aufgaben (erst nach Freigabe und
  Messung) sowie Microsoft 365 über Graph und das Ticketsystem als direkte Anbindung.

**Skalierung und Betrieb**

- **Kubernetes:** Helm-Chart für den ganzen Stapel, NVIDIA GPU Operator, Modellserver mit
  mehreren Repliken und Autoscaling nach Warteschlange, Arbeits-Sandboxen als Pods mit gVisor
  als RuntimeClass, Netzwerkregeln statt Docker-Netzen. Der Sandbox-Manager spricht dann die
  Kubernetes-API statt Docker an.
- **Hochverfügbarkeit:** PostgreSQL mit Replikat, Qdrant im Cluster, mehrere Backend-Instanzen
  hinter dem Proxy, kein einzelner Ausfallpunkt mehr.
- **Mehrere Grafikkarten und Knoten:** große Modelle über Tensor-Parallelität, getrennte Pools
  für Chat, Einbettung und Hintergrundaufträge.
- **Mandanten:** mehrere Gesellschaften oder Standorte auf einer Installation mit getrennten
  Schlüsseln und Wissensbereichen.

**Neue Datenquellen und Anbindungen**

- SharePoint und Teams über Microsoft Graph mit den Rechten der angemeldeten Person.
- Weitere Git-Plattformen (GitLab, Azure DevOps, Bitbucket) über denselben Adapter.
- Ticketsystem, Monitoring und CMDB als MCP-Server oder Modul.

**Weitere IT-Bereiche**

- Änderungsmanagement: Change-Beschreibung, Risiko und Rückfallplan aus dem Merge Request
  vorbereiten, Vorlage für das CAB.
- Security und Workplace: Härtungsvorgaben und Richtlinien gegen Konfigurationen prüfen, mit
  eigener Messreihe je Bereich.
- Agenten, die wiederkehrende Aufgaben im Hintergrund erledigen, etwa nächtliche Reviews offener
  Merge Requests oder Abgleich von Gerätekonfigurationen mit dem Soll, immer mit Freigabe durch
  Menschen.

**Modelle**

- Neue Claude-Modelle per Einstellung, nach eigener Messung.
- Lokal größere Modelle wie gpt-oss-120b in 4 Bit auf einer Karte mit 80 oder 96 GB.

## Quellcode und Lizenz

Dieses Repo ist ein Schaufenster: Es beschreibt Argus, der Quellcode ist nicht öffentlich.
Texte und Bilder hier stehen unter der [PolyForm Noncommercial License 1.0.0](LICENSE)
([NOTICE](NOTICE)). Jede kommerzielle Nutzung von Argus, auch der interne Einsatz in einem
Unternehmen, braucht eine Lizenz des Urhebers. Anfragen zu Einsatz, Lizenz oder einer
Vorführung über [GitHub](https://github.com/Donofluziver-dev).
