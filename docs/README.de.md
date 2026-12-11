# ServicePuck – Modular Network Services

[English](../README.md) · [Projektwebsite](https://puck.its-e.de/)

ServicePuck ist eine geplante freie, modulare Plattform für kompakte Netzwerk-Appliances. Sie entsteht aus PrintPuck, einem lokalen Druckserver-Projekt für günstige Hardware und eine zentrale, browserbasierte Verwaltung.

**Projektstatus: Vorbereitungsphase für v0.4.** Dieses öffentliche Repository enthält derzeit Dokumentation, aber noch keinen freigegebenen Anwendungscode und keine installierbare ServicePuck-Version. Die nachfolgenden Funktionen beschreiben die Entwicklungsbasis und Zielarchitektur, nicht garantierte Eigenschaften eines veröffentlichten Produkts.

## Warum ServicePuck?

Viele kleine Netzwerkdienste benötigen keinen vollwertigen Server. ServicePuck soll vorhandene Router, Thin Clients und Einplatinencomputer in lokal verwaltete, wartbare Netzwerkgeräte verwandeln. Die Software soll auch auf ressourcenarmer Hardware laufen und ohne proprietäre Verwaltungsanwendung auskommen.

## Architektur und Funktionsumfang

Der geplante Core übernimmt die Weboberfläche, Benutzer- und Rechteverwaltung, Systeminformationen, Dienstverwaltung, Konfiguration sowie signierte Updates und Wiederherstellung. Der Print-Bereich wird daraus als eigenständiges Add-on ausgegliedert.

Die bisherige PrintPuck-Entwicklung umfasst automatische Druckererkennung über DNS-SD und IPP/IPPS, CUPS-Warteschlangen, AirPrint-Freigaben, Geräte- und Verbrauchsmaterialstatus, Papierzufuhrinformationen, universelle A4-Testseiten und geplante Wartungsdrucke für geeignete Tintenstrahldrucker. Welche Funktionen und Geräte im öffentlichen ServicePuck-Release unterstützt werden, wird mit dessen Abnahme festgelegt.

Weitere Add-ons ab v0.5 sind Gegenstand der Planung: WireGuard, DNS-Filterung, Netzwerkdiagnose und Remote-Konnektivität. Es handelt sich nicht um bereits verfügbare Module.

## Hardware

| Plattform | Einordnung |
| --- | --- |
| Google Wifi AC-1304 (Gale), OpenWrt ARMv7 | Erprobte Entwicklungsbasis von PrintPuck; ServicePuck-Migration offen |
| HP T520, Debian AMD64 | PrintLab-Entwicklungsplattform; vollständige Hardwareabnahme offen |
| NanoPi R3S, ARM64 | Kandidat für neue Referenzhardware; nicht validiert |
| Raspberry Pi und weitere SBCs, ARM64 | Kandidaten; nicht validiert |
| Weitere OpenWrt-Geräte und Debian-Mini-PCs | Mögliche Plattformen, abhängig von Tests |

Ein bestimmtes Gerät oder Betriebssystem allein garantiert keine Kompatibilität. Die Mindestanforderungen und konkreten Installationswege werden mit dem ersten Release dokumentiert.

## Installation, Bedienung und Updates

Noch nicht öffentlich verfügbar. Bitte keine Vorabstände für den Produktivbetrieb einsetzen. Freigegebene Pakete werden über die [GitHub-Releases](https://github.com/edvernst/servicepuck/releases) beziehungsweise die [Projektwebsite](https://puck.its-e.de/) angekündigt. Es gibt derzeit keine gültigen ServicePuck-Installationsbefehle.

Die Administration soll über einen Webbrowser erfolgen. Native Druckfunktionen unter Windows, macOS, iOS und Linux sollen über Standardprotokolle genutzt werden, soweit Client und Drucker dies unterstützen. Ein separater Windows Manager ist nicht vorgesehen.

Signierte Updates, lokale Wiederherstellung und nachvollziehbare Freigabekanäle (Stable, Beta, Development) gehören zum Zielkonzept. Betriebssystem- und Firmwareupdates werden getrennt behandelt. Keine Verwaltungsoberfläche ungeschützt ins Internet stellen.

## Roadmap und Mitarbeit

- v0.3.x: Abschluss und Abnahme der PrintPuck-Basis.
- v0.4: Modularer Core, Print-Add-on, Benutzerverwaltung und Hardwareprofile.
- v0.5: Add-on-Infrastruktur und weitere Netzwerkdienste.

Weitere Informationen: [Roadmap](../ROADMAP.md), [Architektur](ARCHITECTURE.md), [Mitarbeit](../CONTRIBUTING.md), [Sicherheit](../SECURITY.md), [Lizenzierung](LICENSING.md).

Fehlerberichte und Vorschläge können über [GitHub Issues](https://github.com/edvernst/servicepuck/issues) eingereicht werden. Sicherheitsprobleme bitte nicht öffentlich melden.

## Lizenz

GNU GPL v3 oder neuer (GPL-3.0-or-later) für eigenen veröffentlichten Programmcode. Die [Lizenzdatei](../LICENSE) und die jeweiligen Drittanbieter-Lizenzen sind maßgeblich. Eine vollständige Lizenz- und Abhängigkeitsprüfung vor dem ersten öffentlichen Code-Release steht noch aus.

ServicePuck ist ein unabhängiges Projekt. Erwähnte Produkt- und Herstellernamen dienen der technischen Einordnung und bedeuten keine Zugehörigkeit oder Zertifizierung.
