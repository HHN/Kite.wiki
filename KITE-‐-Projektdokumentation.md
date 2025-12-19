- [1 Einleitung und Überblick](#1-einleitung--%C3%BCberblick)
    - [1.1 Zweck der Dokumentation](#11-zweck-der-dokumentation)
    - [1.2 Zielgruppen](#12-zielgruppen)
    - [1.3 Stakeholder](#13-stakeholder)
    - [1.4 Förderkontext „KI für Gemeinwohl“](#14-f%C3%B6rderkontext-ki-f%C3%BCr-gemeinwohl)
    - [1.5 Lizenzierung](#15-lizenzierung)
- [2 Produktüberblick](#2-produkt%C3%BCberblick)
    - [2.1 Grundidee und Mehrwert](#21-grundidee-und-mehrwert)
    - [2.2 Nutzungsfluss](#22-nutzungsfluss)
        - [2.2.1 Start der Anwendung](#221-start-der-anwendung)
        - [2.2.2 Einstiegsnovel](#222-einstiegsnovel)
        - [2.2.3 Visual Novels zu Gründungsgesprächen](#223-visual-novels-zu-gr%C3%BCndungsgespr%C3%A4chen)
        - [2.2.4 Feedback und Reflexion](#224-feedback-und-reflexion)
    - [2.3 Anwendungsfelder](#23-anwendungsfelder)
    - [2.4 Abgrenzung und ethische Hinweise](#24-abgrenzung-und-ethische-hinweise)
    - [2.5 Systemvoraussetzungen](#25-systemvoraussetzungen)
    - [2.6 Online-Version und Standalone-Version](#26-bezug-zum-pilotprojekt)
    - [2.7 Barrierefreiheit](#27-barrierefreiheit)
- [3 Nutzer\*innen-Dokumentation](#3-nutzerinnen-dokumentation)
    - [3.1 Erste Schritte](#31-erste-schritte)
        - [3.1.1 Installation und Zugriff](#311-installation-und-zugriff)
        - [3.1.2 Einstiegsnovel](#312-einstiegsnovel)
    - [3.2 Navigation in der Anwendung](#32-navigation-in-der-anwendung)
    - [3.3 Kernfunktionen](#33-kernfunktionen)
        - [3.3.1 Novel auswählen](#331-novel-ausw%C3%A4hlen)
        - [3.3.2 Novel spielen](#332-novel-spielen)
        - [3.3.3 Feedback erhalten](#333-feedback-erhalten)
        - [3.3.4 Wissensbasis nutzen](#334-wissensbasis-nutzen)
        - [3.3.5 Anwendung zurücksetzen / Daten löschen](#335-anwendung-zur%C3%BCcksetzen--daten-l%C3%B6schen)
        - [3.3.6 Rechtliche Informationen](#336-rechtliche-informationen)
    - [3.4 Barrierefreiheit](#34-barrierefreiheit)
    - [3.5 Datenspeicherung](#35-datenspeicherung)
    - [3.6 Häufige Probleme & Lösungen](#36-h%C3%A4ufige-probleme--l%C3%B6sungen)
    - [3.7 Einstellungen anpassen](#37-einstellungen-anpassen)
        - [3.7.1 Audio-Optionen](#371-audio-optionen)
        - [3.7.2 Schriftgröße anpassen](#372-schriftgr%C3%B6%C3%9Fe-anpassen)
- [4 Systemdokumentation (Betrieb & Wartung)](#4-systemdokumentation-betrieb--wartung)
    - [4.1 Voraussetzungen & Installationen](#41-voraussetzungen--installationen)
        - [4.1.1 Git installieren](#411-git-installieren)
        - [4.1.2 Unity installieren](#412-unity-installieren)
        - [4.1.3 Weitere Tools (optional)](#413-weitere-tools-optional)
    - [4.2 Systemkontext & Architektur](#42-systemkontext--architektur)
        - [Level 1: System Context Diagram](#level-1-system-context-diagram)
        - [Level 2: Container Diagram](#level-2-container-diagram)
        - [Level 3: Component Diagram](#level-3-component-diagram)
    - [4.3 Repositories klonen](#43-repositories-klonen)
    - [4.4 In Unity öffnen](#44-in-unity-%C3%B6ffnen)
        - [4.4.1 Unity Hub starten](#441-unity-hub-starten)
        - [4.4.2 Projekt hinzufügen](#442-projekt-hinzuf%C3%BCgen)
        - [4.4.3 Projekt öffnen](#443-projekt-%C3%B6ffnen)
        - [4.4.4 Erste Überprüfung](#444-erste-%C3%BCberpr%C3%BCfung)
    - [4.5 Herunterladen und in Betrieb nehmen des Backends](#45-herunterladen-und-in-betrieb-nehmen-des-backends)
        - [4.5.1 Überblick](#451-%C3%BCberblick)
        - [4.5.2 Voraussetzungen](#452-voraussetzungen)
        - [4.5.3 Repository herunterladen](#453-repository-herunterladen)
        - [4.5.4 IDE-Empfehlung: IntelliJ IDEA mit Maven](#454-ide-empfehlung-intellij-idea-mit-maven)
        - [4.5.5 Linux-Server vorbereiten (Spring Boot + PostgreSQL)](#455-linux-server-vorbereiten-spring-boot--postgresql)
        - [4.5.6 Build (JAR) mittels IntelliJ erstellen](#456-build-jar-mittels-intellij-erstellen)
        - [4.5.7 Konfigurationsdateien erstellen (Server)](#457-konfigurationsdateien-erstellen-server)
        - [4.5.8 Artefakte auf den Server übertragen](#458-artefakte-auf-den-server-%C3%BCbertragen)
        - [4.5.9 SSH-Zugriff & Dateiverwaltung: PuTTY & FileZilla](#459-ssh-zugriff--dateiverwaltung-putty--filezilla)
        - [4.5.10 Deployment & Inbetriebnahme (systemd)](#4510-deployment--inbetriebnahme-systemd)
        - [4.5.11 Laufzeitprüfung & Endpunkte](#4511-laufzeitpr%C3%BCfung--endpunkte)
        - [4.5.12 Wartung & Betrieb](#4512-wartung--betrieb)
        - [4.5.13 Anhang: Schnelle Kurzanleitung](#4513-anhang-schnelle-kurzanleitung)
        - [4.5.14 Platzhalter & Hinweise](#4514-platzhalter--hinweise)
    - [4.6 An eine LLM-API anbinden (Beispiel: OpenAI ChatGPT)](#46-an-eine-llm-api-anbinden-beispiel-openai-chatgpt)
        - [4.6.1 API-Schlüssel erstellen](#461-api-schl%C3%BCssel-erstellen)
        - [4.6.2 API-Schlüssel sicher im Backend einbinden](#462-api-schl%C3%BCssel-sicher-im-backend-einbinden)
        - [4.6.3 Backend neu deployen](#463-backend-neu-deployen)
    - [4.7 Deployment der KITE-Webanwendung](#47-deployment-der-kite-webanwendung)
        - [4.7.1 Voraussetzungen](#471-voraussetzungen)
        - [4.7.2 Ziel-Repository und Branch auswählen](#472-ziel-repository-und-branch-ausw%C3%A4hlen)
        - [4.7.3 Unity-Projekt vorbereiten und Build erstellen](#473-unity-projekt-vorbereiten-und-build-erstellen)
        - [4.7.4 Deployment durchführen](#474-deployment-durchf%C3%BChren)
        - [4.7.5 Deployment-Pipeline prüfen](#475-deployment-pipeline-pr%C3%BCfen)
        - [4.7.6 Deployment-Pipeline anlegen (falls nicht vorhanden)](#476-deployment-pipeline-anlegen-falls-nicht-vorhanden)
        - [4.7.7 Fehlerbehebung](#477-fehlerbehebung)
        - [4.7.8 Ergebnis](#478-ergebnis)
- [5 Entwickler\*innen-Dokumentation (Weiterentwicklung & Anpassung)](#5-entwicklerinnen-dokumentation-weiterentwicklung--anpassung)
    - [5.1 Novel-Erstellung mit Twine](#51-novel-erstellung-mit-twine)
        - [5.1.1 Zweck des Kapitels](#511-zweck-des-kapitels)
        - [5.1.2 Technische Rahmenbedingungen](#512-technische-rahmenbedingungen)
        - [5.1.3 Didaktisch-inhaltliche Konzeption](#513-didaktisch-inhaltliche-konzeption)
        - [5.1.4 Integration von Gender Biases in die Storyline](#514-integration-von-gender-biases-in-die-storyline)
        - [5.1.5 Schreibweise und sprachliche Gestaltung](#515-schreibweise-und-sprachliche-gestaltung)
        - [5.1.6 Aufbau einer Novel](#516-aufbau-einer-novel)
        - [5.1.7 Syntax-Dokumentation für Visual-Novel-Twee-Dateien](#517-syntax-dokumentation-f%C3%BCr-visual-novel-twee-dateien)
        - [5.1.8 Qualitätssicherung und Evaluation](#518-qualit%C3%A4tssicherung-und-evaluation)
    - [5.2 Eine Visual Novel importieren](#52-eine-visual-novel-importieren)
        - [5.2.1 Benötigte Dateien](#521-ben%C3%B6tigte-dateien)
        - [5.2.2 Import in Unity starten](#522-import-in-unity-starten)
        - [5.2.3 Ergebnis](#523-ergebnis)
        - [5.2.4 Löschen einer Novel aus der novels.json](#524-l%C3%B6schen-einer-novel-aus-der-novelsjson)
    - [5.3 Neuen Character erstellen und hinzufügen](#53-neuen-character-erstellen-und-hinzuf%C3%BCgen)
        - [5.3.1 Überblick: Aufbau des Character-Prefabs](#531-%C3%BCberblick-aufbau-des-character-prefabs)
        - [5.3.2 Benötigte Komponenten](#532-ben%C3%B6tigte-komponenten)
        - [5.3.3 Checkliste](#533-checkliste)
        - [5.3.4 Animator (abhängig von FaceImage)](#534-animator-abh%C3%A4ngig-von-faceimage)
        - [5.3.5 Finalisierung und Überprüfung des Prefabs](#535-finalisierung-und-%C3%BCberpr%C3%BCfung-des-prefabs)
    - [5.4 Erstellen eines neuen Hintergrundes (Novel Image)](#54-erstellen-eines-neuen-hintergrundes-novel-image)
        - [5.4.1 Aufbau & Hierarchie](#541-aufbau--hierarchie)
        - [5.4.2 Statische Dekorationen](#542-statische-dekorationen)
        - [5.4.3 Der NovelImageController](#543-der-novelimagecontroller)
        - [5.4.4 Aktivierbare Dekorationen](#544-aktivierbare-dekorationen)
        - [5.4.5 Schnittstelle: IDecorationInteraction](#545-schnittstelle-idecorationinteraction)
        - [5.4.6 Beispielimplementierungen](#546-beispielimplementierungen)
        - [5.4.7 Verwendung im NovelImageController](#547-verwendung-im-novelimagecontroller)
    - [5.5 Logische Integration und Verwendung des Characters](#55-logische-integration-und-verwendung-des-characters)
        - [5.5.1 Definition der Character-ID](#551-definition-der-character-id)
        - [5.5.2 Deklaration in den Novel-Metadaten](#552-deklaration-in-den-novel-metadaten)
        - [5.5.3 Zuweisung der visuellen Szene](#553-zuweisung-der-visuellen-szene)
    - [5.6 Rechtliche Texte bearbeiten](#56-rechtliche-texte-bearbeiten)
        - [5.6.1 Bearbeitung](#561-bearbeitung)
        - [5.6.2 Hinweise zur Zeichencodierung und Textdarstellung](#562-hinweise-zur-zeichencodierung-und-textdarstellung)
    - [5.7 Biases bearbeiten / aktualisieren](#57-biases-bearbeiten--aktualisieren)
        - [5.7.1 Aufbau eines Bias-Eintrags](#571-aufbau-eines-bias-eintrags)
        - [5.7.2 Erklärung der Felder](#572-erkl%C3%A4rung-der-felder)
        - [5.7.3 Bias hinzufügen oder ändern](#573-bias-hinzuf%C3%BCgen-oder-%C3%A4ndern)
        - [5.7.4 Hinweise zur Verknüpfungen zwischen Novel und Wissensbasis](#574-hinweise-zur-verknüpfungen-zwischen-novel-und-wissensbasis)
    - [5.8 Sounds](#58-sounds)
        - [5.8.1 Ablage der Sound-Dateien](#581-ablage-der-sound-dateien)
        - [5.8.2 Format in SoundMapping.txt](#582-format-in-soundmappingtxt)
        - [5.8.3 Sound hinzufügen](#583-sound-hinzuf%C3%BCgen)
    - [5.9 Face Expressions / Animationen hinzufügen](#59-face-expressions--animationen-hinzuf%C3%BCgen)
        - [5.9.1 Verzeichnisstruktur](#591-verzeichnisstruktur)
        - [5.9.2 Namenskonvention](#592-namenskonvention)
        - [5.9.3 Typen von Animationen](#593-typen-von-animationen)
        - [5.9.4 Blinking (unabhängige Augenbewegungen)](#594-blinking-unabh%C3%A4ngige-augenbewegungen)
        - [5.9.5 Neue Animation erstellen](#595-neue-animation-erstellen)
        - [5.9.6 Tipp](#596-tipp)
    - [5.10 Neue Character-Illustrationen in einem Grafikprogramm erstellen](#510-neue-character-illustrationen-in-einem-grafikprogramm-erstellen)
        - [5.10.1 Welche Tools eignen sich zur Erstellung der Illustrationen?](#5101-welche-tools-eignen-sich-zur-erstellung-der-illustrationen)
        - [5.10.2 Dateigrößen und Formate für Characters](#5102-dateigrößen-und-formate-f%C3%BCr-characters)
        - [5.10.3 Modularer Aufbau: Varianten und Kombinationsregeln](#5103-modularer-aufbau-varianten-und-kombinationsregeln)
        - [5.10.4 Module einer Character-Illustration](#5104-module-einer-character-illustration)
        - [5.10.5 Regeln zur Character-Gestaltung für eine Novel](#5105-regeln-zur-character-gestaltung-f%C3%BCr-eine-novel)
        - [5.10.6 Wie baue ich einen neuen Character auf?](#5106-wie-baue-ich-einen-neuen-character-auf)
        - [5.10.7 Generelle gestalterische Richtlinien für Illustrationen](#5107-generelle-gestalterische-richtlinien-f%C3%BCr-illustrationen)
        - [5.10.8 Workflow-Beispiele](#5108-workflow-beispiele)
        - [5.10.9 Bereitgestellte Beispieldateien](#5109-bereitgestellte-beispieldateien)
    - [5.11 UI-Elemente und Designvorgaben](#511-ui-elemente-und-designvorgaben)
        - [5.11.1 Typografie](#5111-typografie)
        - [5.11.2 Farben](#5112-farben)
        - [5.11.3 Icons und Grafiken](#5113-icons-und-grafiken)
        - [5.11.4 Panorama erstellen für Novel-Auswahlraum](#5114-panorama-erstellen-f%C3%BCr-novel-auswahlraum)
        - [5.11.5 Hintergründe für Novels erstellen](#5115-hintergr%C3%BCnde-f%C3%BCr-novels-erstellen)
        - [5.11.6 Hintergrund der FoundersBubble tauschen](#5116-hintergrund-der-foundersbubblescene-tauschen)
        - [5.11.7 Button-Grafiken und 9-Slicing](#5117-button-grafiken-und-9-slicing)
- [6 Architektur und Implementierungsdetails](#6-architektur-und-implementierungsdetails)
    - [6.1 Erklärung des Scroll-Mechanismus in dem Novel-Auuswahlraum](#61-erkl%C3%A4rung-des-scroll-mechanismus-in-dem-novel-auswahlraum)
        - [6.1.1 Grundlegendes Konzept](#611-grundlegendes-konzept)
        - [6.1.2 Hauptkomponenten des Scroll-Systems](#612-hauptkomponenten-des-scroll-systems)
        - [6.1.3 Visuelle Effekte](#613-visuelle-effekte)
        - [6.1.4 Zusammenfassung](#614-zusammenfassung)
    - [6.2 Wie funktioniert das Spielen einer Visual Novel?](#62-wie-funktioniert-das-spielen-einer-visual-novel)
        - [6.2.1 Übersicht](#621-%C3%BCbersicht)
        - [6.2.2 Hauptkomponenten](#622-hauptkomponenten)
        - [6.2.3 Der Spielablauf](#623-der-spielablauf)
        - [6.2.4 Zusammenfassung des Ablaufs](#624-zusammenfassung-des-ablaufs)
        - [6.2.5 Besondere Features](#625-besondere-features)
    - [6.3 Wie funktioniert das Speichern und Laden?](#63-wie-funktioniert-das-speichern-und-laden)
        - [6.3.1 Der Speicherprozess](#631-der-speicherprozess)
        - [6.3.2 Der Ladevorgang](#632-der-ladevorgang)
        - [6.3.3 Neustart der Novel](#633-neustart-der-novel)
        - [6.3.4 Zusammenfassung des Ablaufs](#634-zusammenfassung-des-ablaufs)
    - [6.4 Die `FoundersBubbleScene`: Der Novel-Auswahlraum](#64-die-foundersbubblescene-der-novel-auswahlraum)
        - [6.4.1 Verantwortlichkeiten des `FounderBubbleSceneController`](#641-verantwortlichkeiten-des-founderbubblescenecontroller)
        - [6.4.2 Aufbau der UI-Komponenten](#642-aufbau-der-ui-komponenten)
    - [6.5 Die `MainMenuScene`: Der Einstiegspunkt der Anwendung](#65-die-mainmenuscene-der-einstiegspunkt-der-anwendung)
        - [6.5.1 Verantwortlichkeiten des `MainMenuSceneController`](#651-verantwortlichkeiten-des-mainmenuscenecontroller)
        - [6.5.2 Aufbau der Szene](#652-aufbau-der-szene)
    - [6.6 Die `FeedbackScene`: Darstellung der Analyse](#66-die-feedbackscene-darstellung-der-analyse)
        - [6.6.1 Verantwortlichkeiten des `FeedbackSceneController`](#661-verantwortlichkeiten-des-feedbackscenecontroller)
        - [6.6.2 Aufbau der Szene](#662-aufbau-der-szene)
- [Anlage](#anlage)
    - [A.1 Repository klonen](#a1-repository-klonen)
        - [Voraussetzungen](#voraussetzungen)
        - [Repository-URL kopieren](#repository-url-kopieren)
        - [Repository klonen](#repository-klonen)
        - [In das Repository wechseln](#in-das-repository-wechseln)
        - [Überprüfen der Remote-URL](#%C3%BCberpr%C3%BCfen-der-remote-url)
        - [Branches ansehen und wechseln](#branches-ansehen-und-wechseln)
        - [Branch-Übersicht und Hinweise zum Deployment](#branch-%C3%BCbersicht-und-hinweise-zum-deployment)
    - [A.2 Entwicklungsumgebung und verwendete Tools](#a2-entwicklungsumgebung-und-verwendete-tools)
        - [Überblick](#%C3%BCberblick)
        - [Installation & Setup](#installation--setup)
    - [A.3 Servereinrichtung und Konfigurierung von Backend und App](#a3-servereinrichtung-und-konfigurierung-von-backend-und-app)
        - [Systemvorbereitung und Installation](#systemvorbereitung-und-installation)
    - [A.4 Spezifikationen der Visual Novels](#a4-spezifikationen-der-visual-novels)
        - [Formatvorgaben für Visual Novels (Twee + Meta)](#formatvorgaben-f%C3%BCr-visual-novels-twee--meta)
        - [Meta-File – Spezifikation (visual_novel_meta_data.txt)](#meta-file--spezifikation-visual_novel_meta_datatxt)
        - [Twee-File – Spezifikation (visual_novel_event_list.txt)](#twee-file--spezifikation-visual_novel_event_listtxt)
        - [Export aus Twinery](#export-aus-twinery)
    - [A.5 Keywords](#a5-keywords)
        - [Basis-Keywords](#basis-keywords)
        - [Sounds](#sounds)
        - [Biases](#biases)
        - [Character Actions](#character-actions)
    - [A.6 Vorgeneriertes Feedback für bestehende Novels](#a6-vorgeneriertes-feedback-f%C3%BCr-bestehende-novels)
        - [Ziel](#ziel)
        - [Überblick über den Gesamtprozess](#%C3%BCberblick-%C3%BCber-den-gesamtprozess)
        - [Funktionsweise der Feedback-Generierung](#funktionsweise-der-feedback-generierung)
        - [Ausgabedateien](#ausgabedateien)
        - [Resume-Mechanismus (Wiederaufnahme nach Abbruch)](#resume-mechanismus-wiederaufnahme-nach-abbruch)
        - [Einrichtung im Projekt StandAloneKITE2](#einrichtung-im-projekt-standalonekite2)
        - [Einbindung der generierten Feedbacks in die Unity-App](#einbindung-der-generierten-feedbacks-in-die-unity-app)
        - [Zusammenfassung](#zusammenfassung)
        - [Validierung der generierten Pfade und Feedbacks](#validierung-der-generierten-pfade-und-feedbacks)
    - [A.7 Der Feedback-Prompt](#a7-der-feedback-prompt)
        - [1. Zweck und Zielsetzung](#1-zweck-und-zielsetzung)
        - [2. Kernkomponenten des Prompts](#2-kernkomponenten-des-prompts)
        - [3. Technische Einbindung](#3-technische-einbindung)
    - [A.8 Glossar](#a8-glossar)
    - [A.9 Alle URLs im Überblick](#a9-alle-urls-im-%C3%BCberblick)
    - [A.10 Literatur](#a10-literatur)
    - [A.11 Impressum](#a11-impressum)
    - [A.12 Datenschutzerklärung](#a12-datenschutzerkl%C3%A4rung)
    - [A.13 Nutzungsbedingungen](#a13-nutzungsbedingungen)
    - [A.14 Wissensbasis](#a14-wissensbasis)
    - [A.15 Visual-Novel-Skripte (Twee)](#a15-visual-novel-skripte-twee)

---
---

# 1 Einleitung und Überblick

## 1.1 Zweck der Dokumentation

Die vorliegende Dokumentation stellt die zentrale Wissensbasis für die Nutzung, Weiterentwicklung und Administration der KITE-Anwendung dar. Sie bündelt technische, organisatorische und inhaltliche Informationen und verfolgt drei Hauptziele:

- **Nutzer\*innen unterstützen** bei der Anwendung im Alltag durch leicht verständliche Anleitungen und Erklärungen.
- **Entwickler\*innen und Administrator\*innen befähigen**, die Software zu warten, anzupassen und weiterzuentwickeln.
- **Transparenz sicherstellen** gegenüber Partner\*innen und der Öffentlichkeit durch nachvollziehbare Angaben zu Zielen, Architektur, Lizenzen und rechtlichen Rahmenbedingungen.

Diese Dokumentation bündelt alle relevanten Informationen, damit KITE sicher betrieben, fachlich eingeordnet und langfristig weiterentwickelt werden kann.

> **Hinweis zur Systemumgebung:**\
> Diese Dokumentation wurde überwiegend auf **Windows 10 / 11** erstellt und getestet.\
> Pfadangaben, Befehle und Screenshots beziehen sich daher auf die **Windows-Umgebung**.\
> Nutzer\*innen anderer Betriebssysteme (z. B. **macOS** oder **Linux**) können die beschriebenen Schritte in der Regel sinngemäß ausführen; einzelne Befehle und Dateipfade können jedoch abweichen.

---

## 1.2 Zielgruppen

Die Dokumentation richtet sich an mehrere Zielgruppen mit unterschiedlichen Interessen:

- **Gründerinnen und gründungsinteressierte Frauen** – primäre Nutzerinnengruppe, die von der Anwendung in ihrer Auseinandersetzung mit diskriminierenden Situationen profitiert.
- **Berater\*innen und Multiplikator\*innen** – z. B. aus der Gründungsberatung oder aus Netzwerken für Frauen in der Wirtschaft, die KITE in ihre Arbeit integrieren möchten.
- **Ansprechpersonen für Gründerinnen und Interessierte** – Personen, die z. B. als Investor\*innen, Vermieter\*innen oder Kreditgebende mit Gründerinnen zu tun haben und das eigene Verhalten überprüfen möchten.
- **Systembetreuer\*innen und Administrator\*innen** – Personen, die die bestehende Anwendung betreiben, warten und an veränderte Rahmenbedingungen (z. B. Serverumgebung, Updates) anpassen.
- **Entwickler\*innen und Weiterentwickler\*innen** – Personen oder Organisationen, die den Quellcode und die bereitgestellten Assets (unter MIT- bzw. CC BY-SA-Lizenz) herunterladen, die Anwendung eigenständig installieren und für eigene Kontexte oder Themenfelder anpassen oder weiterentwickeln möchten.
- **Fördergeber und wissenschaftliche Community** – Akteur\*innen, die die Nachvollziehbarkeit, methodische Fundierung und Übertragbarkeit der entwickelten Lösung nachvollziehen möchten.

---

## 1.3 Stakeholder

Die Entwicklung von KITE erfolgte in enger Zusammenarbeit unterschiedlicher Partnerinstitutionen und Expert\*innen:

- **Hochschule Heilbronn** – Projektleitung und wissenschaftliche Federführung (Prof. Dr. Nicola Marsden, Sozioinformatik).
- **Bundesweite Gründerinnenagentur (bga)** – Praxispartnerin für Transfer, Sichtbarkeit und Anbindung an die Zielgruppe.
- **Bundesministerium für Bildung, Familie, Senioren, Frauen und Jugend (BMBFSFJ)** – Fördergeber im Rahmen des Förderrichtlinie _KI für Gemeinwohl_.
- **KITE-Beirat** – Expert\*innen aus den Bereichen Entrepreneurship, Gender Equality und digitale Kommunikation, die beratend eingebunden wurden.

---

## 1.4 Förderkontext „KI für Gemeinwohl“

Das Projekt KITE ist im Rahmen der Förderrichtlinie _KI für Gemeinwohl_ entwickelt worden, mit der das BMBFSFJ Anwendungen der Künstlichen Intelligenz unterstützt, die einen gesellschaftlichen Mehrwert schaffen. Ziel dieser Linie ist es, KI-Technologien so einzusetzen, dass sie Teilhabe fördern und ethisch verantwortungsvoll gestaltet werden.

Die KI-Komponente von KITE dient primär der **Analyse kuratierter Dialoge**: Ein Large Language Model (LLM) interpretiert den tatsächlich gewählten Dialogpfad innerhalb der Anwendung. Grundlage dieser Auswertung ist ein strukturierter Prompt, der Auftrag, Szenenkontext, eine definierte Bias-Wissensbasis sowie das Ausgabeformat präzise festlegt.

Das eingesetzte LLM übernimmt dabei drei zentrale Aufgaben:

1. **Einordnung des Dialogs**  
   Der durchlaufene Dialogpfad wird ausgewertet und mit typischen Mustern geschlechtsbezogener Benachteiligungen abgeglichen, wie sie für Gründerinnen empirisch beschrieben sind.

2. **Erkennen von Biases**  
   Die KI identifiziert potenziell diskriminierende Aussagen, stereotype Zuschreibungen oder strukturelle Muster und ordnet diese der wissenschaftlich kuratierten Bias-Wissensbasis zu.

3. **Reflexionsorientiertes Feedback**  
   Auf Basis der Analyse erzeugt das LLM eine Rückmeldung, die den Gesprächsverlauf zusammenfasst, die erkannten Biases erläutert und mögliche Handlungsspielräume aufzeigt. Die Rückmeldung ist bewusst nicht moralisierend gestaltet und soll einen sicheren Reflexionsraum unterstützen.

Die KI folgt festgelegten Sicherheitsmechanismen, um Halluzinationen zu minimieren und die emotionale Belastung gering zu halten. Analysiert werden ausschließlich die vorbereiteten Dialoge innerhalb der Anwendung; Nutzer*innen geben keine eigenen persönlichen Informationen ein.

**Weiterführende Abschnitte zur KI:**  
– Einsatz im Nutzungskontext: Abschnitt 2.2.4  
– Ethische Rahmenbedingungen: Abschnitt 2.4  
– Technische Einbindung: Abschnitt 4.6  
– Prompt-Design und interne Logik: Anhang A.7

---

## 1.5 Lizenzierung

Um Nachhaltigkeit, Transparenz und Nachnutzung sicherzustellen, wird KITE nach anerkannten Open-Source- und Open-Content-Prinzipien bereitgestellt:

- **Software** – veröffentlicht unter der [MIT-Lizenz](https://opensource.org/licenses/MIT). Dies ermöglicht freie Nutzung, Veränderung und Weitergabe des Quellcodes bei Beibehaltung des Copyright-Hinweises.
- **Inhalte** (Texte, Prompts, Assets, Bilder) – veröffentlicht unter der [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). Dies erlaubt die freie Nutzung und Bearbeitung, solange die Urheber\*innen genannt und abgeleitete Werke unter derselben Lizenz weitergegeben werden.

Damit wird sowohl eine technische als auch inhaltliche Weiterentwicklung durch Dritte ermöglicht, während gleichzeitig Urheber\*innenschaft und Verantwortlichkeiten gewahrt bleiben.

---

# 2 Produktüberblick

## 2.1 Grundidee und Mehrwert

**KITE** ist eine KI-gestützte, gamifizierte Anwendung, die Gründerinnen beim Umgang mit Diskriminierungserfahrungen unterstützt. Ziel ist es, Resilienz zu fördern, Handlungsoptionen aufzuzeigen und Strukturen sichtbar zu machen, die zu Benachteiligungen im Gründungsprozess führen können.

Der Mehrwert von KITE besteht darin, reale Herausforderungen im Gründungskontext erfahrbar zu machen und zugleich in einem geschützten Raum zu üben, wie Gründerinnen in diskriminierenden Situationen reagieren können. Durch das spielerische Setting werden Lernprozesse gefördert, die sowohl emotionale Betroffenheit adressieren als auch analytische Reflexion ermöglichen.

---

## 2.2 Nutzungsfluss

Der typische Ablauf für Nutzer\*innen ist folgendermaßen gegliedert:

### 2.2.1 Start der Anwendung

Beim ersten Aufruf erscheinen die **Nutzungsbedingungen** (siehe [A.13 Nutzungsbedingungen](#a13-nutzungsbedingungen)) und die **Datenschutzerklärung** (siehe [A.12 Datenschutzerklärung](#a13-datenschutzerkl%C3%A4rung)). Eine Zustimmung ist Voraussetzung für die Nutzung.

---

### 2.2.2 Einstiegsnovel

- Nutzer\*innen begegnen einer virtuellen Gesprächspartnerin, die in die Anwendung einführt.
- Sie erläutert die Zielsetzung und die verschiedenen Nutzungsmöglichkeiten:
    - als Gründerin mit eigenen Erfahrungen,
    - als Multiplikator\*in oder Berater\*in von Gründerinnen,
    - als interessierte Person, die sich über Biases informieren möchte.
- Die Einstiegsnovel verdeutlicht die spielerische Herangehensweise (Lernen durch interaktive Dialoge, begleitet von Reflexion und Feedback) und führt in das Prinzip der Perspektivenübernahme ein.

---

### 2.2.3 Visual Novels zu Gründungsgesprächen

- Nach der Einstiegsnovel stehen thematische Visual Novels zur Auswahl, die typische Situationen im Gründungskontext abbilden.
- Nutzer\*innen führen Dialoge entlang von vordefinierten Gesprächsgraphen. Diskriminierende Aussagen sind markiert und werden im Anschluss analysiert.
- Jede Novel behandelt spezifische Biases oder strukturelle Hürden (z. B. Investor\*innengespräche, Banktermine, Beratungssituationen).

---

### 2.2.4 Feedback und Reflexion

- Nach Abschluss einer Visual Novel analysiert ein **Large Language Model** den individuell durchlaufenen Dialogpfad. Die KI fokussiert auf den tatsächlich gewählten Dialogverlauf. Grundlage der Auswertung ist ein strukturierter Prompt, der Rolle, Auftrag, Szenenkontext, eine definierte Bias-Wissensbasis sowie das erwartete Ausgabeformat umfasst.
- Das LLM vergleicht den Dialog mit einer **kuratierten Sammlung relevanter Biases**, wie sie für Gründerinnen empirisch belegt sind.  
- Es identifiziert potenziell diskriminierende Aussagen, implizite Stereotype oder strukturelle Muster und ordnet diese inhaltlich ein.  
- Anschließend generiert es ein **reflexionsorientiertes Feedback**, das den Gesprächsverlauf zusammenfasst, die erkannten Biases erläutert und die gewählten Reaktionen der Nutzer*in einordnet – mit Hinweis auf Stärken wie auch mögliche Grenzen.
- Die Rückmeldungen sind bewusst **nicht wertend oder moralisierend**, sondern unterstützen die Reflexion. Ziel ist es, einen sicheren Raum zu schaffen, in dem Nutzer*innen eigene Reaktionsmuster erkennen und alternative Handlungsmöglichkeiten nachvollziehen können. Das LLM folgt dabei klaren Instruktionen, um die Wahrscheinlichkeit von Halluzinationen zu minimieren und die emotionale Belastung gering zu halten.

---

```mermaid
flowchart TD
    A["Start der Anwendung 
(Nutzungsbedingungen & Datenschutz)"] --> 
    B["Einstiegsnovel
(Einführung & Zielsetzung)"] -->
    C["Visual Novels zu Gründungsgesprächen
(Biases, Dialoge, Szenen)"] -->
    D["Feedback & Reflexion
(Analyse & Einordnung)"]
    D --> E["Ende / Neustart möglich"]
```

_Abb. 2.2.1: Ablauf des typischen Nutzungsszenarios_

---

## 2.3 Anwendungsfelder

KITE kann in unterschiedlichen Kontexten eingesetzt werden:

- **Gründerinnen und gründungsinteressierte Frauen**, die ihre Handlungsoptionen in diskriminierenden Situationen erweitern möchten.
- **Multiplikator\*innen und Beratende** (z. B. Coaches, Gründer\*innenzentren, bga-Partner\*innen), die die Anwendung in Training und Beratung integrieren.
- **Interessierte Personen**, die sich allgemein mit Gender Biases im Unternehmertum auseinandersetzen möchten.

KITE bietet neben der Einstiegsnovel Dialoge an, mit denen die Spieler\*innen folgende Situationen durchspielen können:

- Büro anmieten
- Eltern informieren
- Honorar verhandeln
- Interview abklären
- Investor überzeugen
- Kredit beantragen
- Mit Notarin telefonieren

---

## 2.4 Abgrenzung und ethische Hinweise

KITE ist kein psychologisches Beratungstool. Es dient dem **Erkennen, Einordnen und spielerischen Erproben** von Strategien, ersetzt jedoch nicht professionelle Beratung oder rechtliche Unterstützung.

Für die Auswertung der Dialoge wird ein Large Language Model verwendet. Die dafür entwickelten Prompts (siehe [**Anhang A.14**](#a14-der-feedback-prompt) sind darauf ausgelegt, Halluzinationen zu minimieren und wertschätzendes, auf das tatsächliche Gespräch bezogenes Feedback zu geben (Reichert, Miftari, Herling & Marsden, 2024 [\[NM1\]](#a10-literatur); Marsden, Rothe-Wulf, Tang, Herling & Reichert, 2025 [\[NM2\]](#a10-literatur)).

Die Anwendung speichert nur in sehr begrenztem Umfang Daten lokal im Browser (siehe [A.12 Datenschutzerklärung](#a12-datenschutzerkl%C3%A4rung)). Eine externe Speicherung von Nutzungsdaten findet nicht statt, um die Privatsphäre der Nutzer\*innen bestmöglich zu schützen.

---

## 2.5 Systemvoraussetzungen

- **Browser**: keine speziellen Anforderungen
> **Hinweise:**
> - Für die Nutzung der **Vorlesefunktion** empfiehlt sich **Microsoft Edge** (bessere Sprachqualität).
> - Von der Nutzung mit **Mozilla Firefox** wird abgeraten, da die Qualität der Vorlesestimme stark schwanken kann.
- **Betriebssystem**: keine
- **Hardware**: keine
- **Netzwerk**: stabile Internetverbindung; Einschränkungen in restriktiven Netzwerken (z. B. Unternehmensfirewalls) möglich

---

## 2.6 Online-Version und Standalone-Version

KITE ist in einer Online- und einer Standalone-Variante verfügbar, die sich vor allem in der Art der Feedbackgenerierung unterscheiden.

In der **Online-Version** wird der gewählte Dialogpfad an ein Large Language Model übermittelt, das anhand eines strukturierten Prompts und der Bias-Wissensbasis ein dynamisches, individuell generiertes Feedback erstellt.

Die **Standalone-Version** arbeitet vollständig offline. Sie nutzt vorab über ein LLM erzeugte Feedbacktexte, die ebenfalls dialogpfadbezogen sind, sich jedoch ausschließlich auf die im jeweiligen Verlauf tatsächlich vorkommenden Biases beziehen.

---

## 2.7 Barrierefreiheit

KITE wurde so gestaltet, dass die Nutzung auch für Personen mit unterschiedlichen Bedürfnissen möglichst zugänglich ist. Neben einer klar strukturierten Benutzungsoberfläche stehen verschiedene Einstellungsoptionen zur Verfügung:

- **Vorlesefunktion** – Alle Dialoge können per Text-to-Speech automatisch vorgelesen werden.
- **Audio-Einstellungen** – In-App-Sounds können aktiviert oder deaktiviert werden, um Störungen zu vermeiden oder eine stille Nutzung zu ermöglichen.
- **Schriftgrößenanpassung** – Die Textgröße in den Dialogen kann individuell angepasst werden, um eine bessere Lesbarkeit zu gewährleisten.

Diese Funktionen tragen dazu bei, die Zugänglichkeit für eine breitere Nutzer\*innengruppe sicherzustellen.

---

# 3 Nutzer\*innen-Dokumentation

## 3.1 Erste Schritte

Ziel der interaktiven App **KITE** ist es, Gründerinnen dabei zu unterstützen, resilienter mit diskriminierenden Erfahrungen im Gründungsprozess umzugehen.

Dazu bietet die Anwendung verschiedene Szenarien in Form von **Visual Novels (VNs)**, die zentrale Stationen des Gründungsprozesses simulieren. Sie können frei entscheiden, welche **Novels** Sie in welcher Reihenfolge erkunden.

Die Visual Novels bestehen aus animierten Dialogen, in denen Sie aus verschiedenen Antwortmöglichkeiten wählen können, um den Gesprächsverlauf aktiv zu beeinflussen.

<img alt="Notarin" src="https://github.com/user-attachments/assets/6f3a5373-78ab-45d0-9c69-a6b7ca68b99e" width=45% />

---

Nach jedem Dialog **wertet** eine **KI** Ihren Spielverlauf **aus**. Sie erhalten Feedback, das Ihr Gespräch reflektiert und aufzeigt, welche **Biases und Stereotypen** Gründerinnen häufig begegnen.

<img alt="Feedback_2" src="https://github.com/user-attachments/assets/5647ef8d-0e0f-47b6-8ef8-2917eabc4477" width=45% />

---

Um mehr über diese Biases zu erfahren, können Sie die integrierte **Wissensbasis** nutzen.\
Dort finden Sie weiterführende Informationen zu allen in der Anwendung auftretenden Biases – so lernen Sie, sie künftig schneller zu erkennen und die eigenen Reaktionen zu reflektieren.

<img alt="Novel-Auswahlraum_Wissensbasis" src="https://github.com/user-attachments/assets/6040ea95-cf39-4784-9b08-b31b39976787" width=45% />

---

### 3.1.1 Installation und Zugriff

Für die Nutzung von **KITE** ist keine Installation notwendig, da die Anwendung **browserbasiert** ist.

Sie benötigen lediglich ein **Endgerät (PC, Laptop, Tablet)** sowie eine **stabile Internetverbindung** (siehe [2.5 Systemvoraussetzungen](#25-systemvoraussetzungen)).

Zugriff erfolgt direkt über den folgenden Link: **kite-app.de**

Beim ersten Aufruf erscheint die **Startseite** mit den [Nutzungsbedingungen](#a13-nutzungsbedingungen) und der [Datenschutzerklärung](#a12-datenschutzerkl%C3%A4rung).

Erst nach Ihrer Zustimmung können Sie die Anwendung verwenden.

<img alt="MainMenu" src="https://github.com/user-attachments/assets/aa3e6997-d4a6-41a4-8f3c-cefa72c0c293" width=45% />

---

### 3.1.2 Einstiegsnovel

Bei jedem Start öffnet sich automatisch die **Einstiegsnovel**:

<img alt="Einstiegsnovel" src="https://github.com/user-attachments/assets/898a0b04-9c0a-4644-9eea-fcedf728785c" width=45% />

In dieser Einführung …

- lernen Sie eine virtuelle Gesprächspartnerin kennen, die die Grundidee von KITE erklärt,
- erfahren Sie, wie die Anwendung genutzt werden kann –
    - als Gründerin mit eigenen Erfahrungen,
    - als Multiplikator\*in oder Berater\*in,
    - oder als interessierte Person, die Biases kennenlernen möchte.
- und bekommen das Spielprinzip erklärt: Lernen durch kuratierte Dialoge mit anschließender Reflexion und Feedback.

Die **Einstiegsnovel** vermittelt damit den inhaltlichen und methodischen Rahmen, bevor Sie zu den thematischen **Visual Novels** gelangen.

---

## 3.2 Navigation in der Anwendung

Die Benutzer\*innenoberfläche ist übersichtlich aufgebaut und bietet:

- eine klare Menüführung,
- Zugriff auf alle **Novels**,
- **Einstellungen** (z. B. Barrierefreiheit, Daten löschen),
- sowie **Navigationsleisten** innerhalb der Szenen.

Eine detaillierte Beschreibung der Hauptfunktionen finden Sie in [3.3 Kernfunktionen](#33-kernfunktionen).

---

## 3.3 Kernfunktionen

### 3.3.1 Novel auswählen

Sie können verschiedene Wege nutzen, um eine **Visual Novel** zu finden, zu merken oder direkt zu starten.

Innerhalb des **Novel-Auswahlraums** können Sie durch Wischen nach rechts oder links zwischen den verfügbaren **Novels** wechseln.

<img alt="Novel-Auswahlraum" src="https://github.com/user-attachments/assets/a0a9119c-9fd8-4b8c-a85c-93654df14775" width=45% />

---

Tippen Sie auf eine **Novel**, um eine kurze Inhaltsbeschreibung zu sehen.

Von dort aus können Sie sie **direkt starten** oder **für später merken**.

**Gemerkte Novels** erhalten ein Lesezeichen und sind im Menü unter **„Gemerkt“** abrufbar.

<img alt="Novel-Auswahlraum_NovelAuswaehlen" src="https://github.com/user-attachments/assets/265481db-4fd8-4255-9092-2f760d0f2e73" width=45% />

---

Alternativ können Sie über das **Burgermenü** (oben links) eine vollständige Liste aller **Novels** anzeigen lassen.

<img alt="BurgerMenu" src="https://github.com/user-attachments/assets/cc4f1f44-d2f0-441a-ba1f-c081ec57c3f5" width=45% />

---

Unter dem Menüpunkt **„Gemerkt“** finden Sie alle gespeicherten **Novels** und können sie direkt starten.

<img alt="GemerkteNovels_alleNovels" src="https://github.com/user-attachments/assets/1c055bf5-f192-4be9-9bf3-2e39d58b90f0" width=45% />

---

### 3.3.2 Novel spielen

Nach Ihrer Auswahl startet die **Novel** in der **PlayNovelScene**.

Die Dialoge erscheinen im oberen Bildschirmbereich, während Hintergrundbilder und Characters die Szene visualisieren.

<img alt="ElternNovel" src="https://github.com/user-attachments/assets/0d8675b9-1f9b-4772-a006-16043d8078b1" width=45% />

In einigen Szenen können Sie mit **interaktiven Elementen** spielen – etwa das Licht ein- oder ausschalten oder Animationen wie Dampf, Blasen oder sich bewegende Pflanzen aktivieren. Diese Details erhöhen die Immersion und unterstützen das erzählerische Erlebnis.

| Licht | Kanne |
|-------|-------|
| <img alt="ElternNovel_Licht" src="https://github.com/user-attachments/assets/b789e6ba-6bf3-47a9-b14d-3f4e5f8d315c" /> | <img alt="ElternNovel_Kanne" src="https://github.com/user-attachments/assets/3baf8ba6-ca5c-4c41-a4ce-23e6a7a916d6" /> |

An Entscheidungspunkten können Sie zwischen Antwortmöglichkeiten wählen, die den weiteren Verlauf der Geschichte beeinflussen.

| Zu treffende Auswahl | Getroffene Auswahl |
|----------------------|--------------------|
| <img alt="ElternNovel_Auswahl" src="https://github.com/user-attachments/assets/58cd76fc-71d2-45b2-a952-bc7d03782d92" /> | <img alt="ElternNovel_GetroffeneAuswahl" src="https://github.com/user-attachments/assets/579d774b-5525-4683-844b-9e5a79ca6096" /> |

Beim Klick auf **„Zurück“** erscheint ein Menü mit folgenden Optionen:

- **Weiterspielen**: Die **Novel** wird an derselben Stelle fortgesetzt.
- **Pausieren**: Der Fortschritt wird gespeichert, um später fortzusetzen.
- **Abbrechen**: Beendet die **Novel** ohne Feedback und kehrt zum **Novel-Auswahlraum** zurück.
- **Abschließen**: Die **Novel** endet mit Feedback (nur in der Online-Version).

| Zurück-Button | Gespeicherte Novel |
|---------------|--------------------|
| <img alt="ZurueckButton" src="https://github.com/user-attachments/assets/a0bc6c8f-129e-4a6a-b514-69f0cc6597e5" /> | <img alt="NovelFortsetzen" src="https://github.com/user-attachments/assets/65b5c2df-c9ca-4907-bb05-9392b0f67e0a" /> |

Nach Abschluss oder vorzeitigem Beenden mit Feedback öffnet sich automatisch die **FeedbackScene**.

---

### 3.3.3 Feedback erhalten

Nach jeder abgeschlossenen **Novel** erhalten Sie ein **individuelles Feedback** zu Ihrem Gesprächsverlauf.

Es hebt besondere Situationen hervor, bewertet Ihre Entscheidungen und zeigt alternative Handlungsoptionen auf.

<img alt="Feedback_1" src="https://github.com/user-attachments/assets/c3689e64-cf90-4d0f-b9cc-49780f49218d" width=45% />

Feedback-Varianten

1. **Online-Version (mit LLM-Anbindung)** In der Online-Version werden nach Abschluss der **Novel** die relevanten Spieldaten an ein **Language Model (LLM)** übermittelt. Dieses wertet die Daten anhand eines vordefinierten Prompts (siehe [**Anhang A.14**](#a14-der-feedback-prompt)) aus und generiert darauf basierend ein individuelles Feedback. Das Ergebnis wird an die Anwendung zurückgesendet und in der **FeedbackScene** angezeigt.
2. **Standalone-Version (ohne LLM)** In der Standalone-Variante ist kein externer Server notwendig. Stattdessen wurde für jede existierende **Novel** und für alle möglichen Handlungsverläufe bereits im Vorfeld ein passendes Feedback erstellt – ebenfalls auf Grundlage des definierten Prompts. Nach Abschluss der **Novel** wird das entsprechende Feedback direkt aus den gespeicherten Daten abgerufen und angezeigt.

<img alt="Feedback_2" src="https://github.com/user-attachments/assets/2b85f1b0-7d5e-4a0d-80ba-4228e58189d6" width=45% />

Nach der Feedback-Anzeige gelangen Sie zurück zum **Novel-Auswahlraum**, um neue **Novels** auszuwählen.

Alle erhaltenen Rückmeldungen **sind** zusätzlich im **Archiv** gespeichert.

<img alt="ArchivFeedback" src="https://github.com/user-attachments/assets/c0477870-9f23-48e3-a7ad-c7e7716d4ef7" width=45% />

---

### 3.3.4 Wissensbasis nutzen

Um Erklärungen zu Biases einzusehen, klicken Sie in dem **Novel-Auswahlraum** unten rechts den Button **„Wissen“**. Den vollständigen Inhalt der Wissensbasis finden Sie auch in [**Anhang A.14**](#a14-wissensbasis).

<img alt="Novel-Auswahlraum_Wissensbasis" src="https://github.com/user-attachments/assets/d5d5a30a-3875-4ebc-8469-fa278b003656" width=45% />

Dort finden Sie eine Übersicht aller Biases.

<img alt="Wissensbasis_1" src="https://github.com/user-attachments/assets/3f59d9fa-0e36-4291-a97b-09b482b4f1d5" width=45% />

Zu jedem Eintrag gibt es eine Vorschau und eine detaillierte Erklärung.

<table>
<tr>
  <th>Vorschau</th>
  <th>Detaillierte Erklärung</th>
</tr>
<tr>
  <td valign="top">
    <img width="576" alt="Wissensbasis_2" src="https://github.com/user-attachments/assets/4688dfe4-afae-47e8-8ef2-803bda30351c" >
  </td>
  <td valign="top">
    <img width="576" alt="Wissensbasis_3" src="https://github.com/user-attachments/assets/aba5590c-f9f6-4a20-8b9b-b4e3336a8d6e" >
  </td>
</tr>
</table>

---

### 3.3.5 Anwendung zurücksetzen / Daten löschen

KITE ist datensparsam konzipiert und speichert keine personenbezogenen Daten auf Servern.

Alle Daten – Spielstände, Feedbacks, Favoriten – werden ausschließlich lokal im Browser gespeichert.

Sie können sie jederzeit über den Button **„App zurücksetzen“** löschen.

Löschvorgang:

1. Öffnen Sie die **rechtlichen Informationen**.

<img alt="Novel-Auswahlraum_Rechtliches" src="https://github.com/user-attachments/assets/d304b38e-373c-4ee5-b6a6-9aa325e200a0" width=45% />

2. Wählen Sie den Bereich **Datenschutz**.

<img alt="Rechtliches_Datenschutz" src="https://github.com/user-attachments/assets/c8441969-fbe1-408c-a9ff-f990a825b2db" width=45% />

3. Klicken Sie auf **App zurücksetzen**.

<img alt="Datenschutz_Zuruecksetzen" src="https://github.com/user-attachments/assets/a00077c1-c1eb-46d6-b791-9b9bc1b2c99e" width=45% />

> **Hinweis:** Gelöschte Daten können nicht wiederhergestellt werden.

---

### 3.3.6 Rechtliche Informationen

Das **Paragrafensymbol** oben rechts führt zu den **Rechtlichen Informationen**.

<img alt="FoundersBubble_Rechtliches" src="https://github.com/user-attachments/assets/d304b38e-373c-4ee5-b6a6-9aa325e200a0" width=45% />

Hier finden Sie die statischen Dokumente zur Anwendung:

- **Impressum**
- **Datenschutzerklärung**
- **Nutzungsbedingungen**

<img alt="Rechtliches" src="https://github.com/user-attachments/assets/624b6ee4-1959-4017-9205-994dcfa917f2" width=45% />

> **Hinweis zur Datenlöschung:** Die Funktion **„App zurücksetzen“** zur vollständigen Löschung aller lokal gespeicherten Daten finden Sie im Bereich **Datenschutz**. Eine genaue Anleitung dazu finden Sie in [**3.3.5 Anwendung zurücksetzen / Daten löschen**](#335-anwendung-zur%C3%BCcksetzen--daten-l%C3%B6schen).

---

## 3.4 Barrierefreiheit

KITE wurde barrierearm gestaltet und bietet Funktionen zur individuellen Anpassung:

- **Vorlesefunktion** (Text-to-Speech)
- **Audio-Einstellungen** (In-App-Sounds aktivieren/deaktivieren)
- **Schriftgrößenanpassung**

|  |  |
|--|--|
| <img alt="Einstellungen_1" src="https://github.com/user-attachments/assets/12e1ffa3-5258-4e51-80dd-7f373df18180" > | <img alt="Einstellungen_2" src="https://github.com/user-attachments/assets/6eafc394-de0a-4c28-822b-b5be3d5f159d" /> |

Diese Optionen finden Sie im [**Einstellungsmenü**](#37-einstellungen-anpassen).

---

## 3.5 Datenspeicherung

- KITE speichert Daten ausschließlich lokal im **Browser-Cache**.
- Es erfolgt **keine externe Speicherung oder Weitergabe**.
- Nutzer\*innen können die App jederzeit **zurücksetzen**, um alle Daten zu löschen.

---

## 3.6 Häufige Probleme & Lösungen

- **Keine In-App-Töne hörbar** → Überprüfen Sie, ob die App oder das Gerät stummgeschaltet ist.
- **Dialoge werden nicht vorgelesen** → Aktivieren Sie die **Vorlesefunktion** in den **Einstellungen**.

---

## 3.7 Einstellungen anpassen

<img alt="Novel-Auswahlraum_Einstellungen" src="https://github.com/user-attachments/assets/c1b57272-654d-4d0d-87a7-cbb25bcaa3b4" width=45% />

Das Einstellungsmenü kann von fast allen Szenen aus geöffnet werden, indem oben rechts auf das **Zahnradsymbol** geklickt wird.

---

### 3.7.1 Audio-Optionen

<img alt="Einstellungen_1" src="https://github.com/user-attachments/assets/12e1ffa3-5258-4e51-80dd-7f373df18180" width=45%/>

In den Audio-Optionen können Sie folgende Einstellungen vornehmen:

- **Vorlesefunktion (Text-to-Speech)**\
  Aktiviert oder deaktiviert die automatische Sprachausgabe der Texte.\
  Diese Funktion nutzt die Sprachausgabe Ihres **Browsers** – die Qualität kann daher je nach Browser variieren.\
  Für die beste Qualität empfehlen wir **Microsoft Edge**, von **Mozilla Firefox** wird abgeraten.

  > **Hinweis:**\
  > Da die Vorlesefunktion über den Browser läuft, kann ihre Lautstärke **nur über die Systemlautstärke** angepasst werden.
- **Sound-Effekte**\
  Steuern die Lautstärke aller App-eigenen Sounds.\
  Ziehen Sie den Regler auf die gewünschte Position – beim Verstellen wird ein kurzer **Referenzton** abgespielt.

---

### 3.7.2 Schriftgröße anpassen

<img alt="Einstellungen_2" src="https://github.com/user-attachments/assets/6eafc394-de0a-4c28-822b-b5be3d5f159d" width=45%/>

Unterhalb der Audio-Optionen befindet sich der Bereich **„Schriftgröße“**.\
Hier können Sie die Textgröße aller Texte (außer mancher Buttons oder Menüpunkte) verändern.

1. Ziehen Sie den **Regler** auf die gewünschte Position.
2. Der **Beispieltext** darunter zeigt Ihnen direkt, wie groß die Schrift angezeigt wird.
3. Wenn Sie zufrieden sind, bestätigen Sie mit dem Button **„SCHRIFTGRÖSSE FESTLEGEN“**.

> Diese Einstellung wirkt sich **sofort** auf alle Texte in der App aus.

---

# 4 Systemdokumentation (Betrieb & Wartung)

## 4.1 Voraussetzungen & Installationen

Bevor das Projekt geklont und in **Unity** geöffnet werden kann, müssen einige grundlegende Programme installiert sein. Dies betrifft insbesondere **Git** (für die Versionsverwaltung) und **Unity** (für die Ausführung und Weiterentwicklung der Anwendung).

---

### 4.1.1 Git installieren

**Git** ist notwendig, um das **Repository** lokal zu klonen und Änderungen zu verwalten. Überprüfen Sie, ob Git bereits installiert ist:

```bash
git --version
```

Falls **Git** nicht installiert ist, [Git herunterladen und installieren](https://git-scm.com/downloads).\
Eine detaillierte Installationsanleitung für verschiedene Betriebssysteme finden Sie in [**Anhang A.2**](#a2-entwicklungsumgebung-und-verwendete-tools).

---

### 4.1.2 Unity installieren

Die Anwendung basiert auf **Unity**. Für den Betrieb und die Weiterentwicklung wird die Version `6000.2.7f2` empfohlen.

**Vorgehen:**

1. **Unity Hub herunterladen und installieren:**\
   [Unity Hub Download](https://unity.com/download)
2. **Unity Editor installieren:**\
   Fügen Sie im **Unity Hub** die benötigte Version (`6000.2.7f2`) hinzu.
3. **Module prüfen:**\
   **WebGL Build Support** ist für das Deployment über den Browser erforderlich.

---

### 4.1.3 Weitere Tools (optional)

Je nach Einsatzzweck können weitere Tools sinnvoll sein (z. B. **JetBrains Rider**, **Twinery** oder **PuTTY**).\
Eine Übersicht sowie Installationshinweise finden Sie in [**Anhang A.2**](#a2-entwicklungsumgebung-und-verwendete-tools).

---

## 4.2 Systemkontext & Architektur

### Level 1: System Context Diagram

<table>
<tr>
<td valign="top">

#### Default Version
<img alt="Context Diagram Kite" src="https://github.com/user-attachments/assets/c48bbd13-141f-4c02-b61c-b3e6f12b5b69" />

</td>
<td valign="top">

#### Standalone Version
<img alt="Context Diagram Kite" src="https://github.com/user-attachments/assets/06e0c4e1-ae00-412a-bfc5-31a14e3d7bf0" />

</td>
</tr>
</table>

---

### Level 2: Container Diagram

<table>
<tr>
<td valign="top">

#### Default Version
<img alt="Container Diagram Kite" src="https://github.com/user-attachments/assets/7b6a1388-923a-415b-9195-43e7b06ad7ba" />

</td>
<td valign="top">

#### Standalone Version
<img alt="Container Diagram Kite" src="https://github.com/user-attachments/assets/9fd6c999-6648-4267-8547-7f11c9724ab2" />

</td>
</tr>
</table>

---

### Level 3: Component Diagram

#### Core-Spielablauf
<img alt="Core-GameFlow" src="https://github.com/user-attachments/assets/7da935c2-b267-49e9-a19e-182f59d3dd94" />

---

#### Header-bezogene Komponenten und Beziehungen
<img alt="Diagrams-5" src="https://github.com/user-attachments/assets/5ff0fa1c-4c4e-4265-82e2-fbf3bb28d5bb" />

---

#### Footer-bezogene Komponenten und Beziehungen
<img alt="Footer-related Components and Relationships" src="https://github.com/user-attachments/assets/e1fe1287-36eb-474c-8ea5-bf0e2f96a09d" />

---

## 4.3 Repositories klonen

Hier finden Sie eine Übersicht der Repositories. Im Rahmen des Projekts werden drei zentrale Git-Repositories verwendet.\
Sie trennen die Bereiche **Frontend (Unity-Anwendung)**, **Backend (Server)** und **Web-Deployment (GitHub Pages)**, um eine klare Verantwortungsstruktur und einfaches Deployment zu gewährleisten.

| Repository | Zweck | Hauptinhalt | Sprache / Framework | Hinweise |
|------------|-------|-------------|---------------------|----------|
| **KITE** | Hauptprojekt der Anwendung (Unity-App) | Unity-Szenen, C#-Skripte, Assets | Unity / C# | Wird lokal in Unity Hub geöffnet und im WebGL-Modus ausgeführt. Siehe [4.3 In Unity öffnen](#43-in-unity-%C3%B6ffnen). |
| **KITE-Server** | Backend-Server für die Anwendung | Spring Boot-Projekt, API-Endpunkte, Datenbankanbindung (PostgreSQL) | Java / Spring Boot | Enthält Logik zur Verarbeitung der Anfragen aus der App. Siehe [4.4 Herunterladen und in Betrieb nehmen des Backends](#44-herunterladen-und-in-betrieb-nehmen-des-backends). |
| **KITE-Web** | Statische Website für Deployment über GitHub Pages | HTML, CSS, `index.html`, Konfigurationsdateien | HTML / JavaScript | Dient zur Veröffentlichung der WebGL-Builds. Siehe [4.6 Deployment der KITE-Webanwendung](#46-deployment-der-kite-webanwendung). |

> **Hinweis:**\
> Alle Repositories können mit den jeweiligen Zugriffsrechten über HTTPS oder SSH geklont werden.\
> Details zum Klonen siehe [Anlage A.1 Repository klonen](#a1-repository-klonen).

---

## 4.4 In Unity öffnen

<img alt="Unity Hub" src="https://github.com/user-attachments/assets/81d018b1-5e8f-4d41-9a95-724888ceda69" width=95%/>

Um das geklonte **Repository** als **Unity**-Projekt starten zu können, gehen Sie wie folgt vor:

### 4.4.1 Unity Hub starten

1. **Öffnen Sie** den **Unity Hub** auf Ihrem Computer.
2. **Stellen Sie** sicher, dass die richtige **Unity-Version** installiert ist (für **KITE**: `6000.2.7f2`). _Falls diese Version fehlt, können Sie sie über den Unity Hub unter **„Installs“** nachinstallieren._

---

### 4.4.2 Projekt hinzufügen

1. Klicken Sie im **Unity Hub** auf **„Add“**.
2. **Navigieren Sie** zu dem Ordner, in den Sie das Repository geklont haben. → Dort sollte sich der Unterordner `ProjectSettings` befinden – daran erkennt **Unity**, dass es sich um ein gültiges Projekt handelt.
3. **Wählen Sie** den Projektordner aus und **bestätigen Sie**.

---

### 4.4.3 Projekt öffnen

1. Das Projekt erscheint nun in Ihrer Projektliste im **Unity Hub**.
2. **Klicken Sie** auf den Projektnamen, um es zu öffnen.
3. **Unity** importiert beim ersten Start alle **Assets**. Dieser Vorgang kann je nach Rechnerleistung einige Minuten dauern.

---

### 4.4.4 Erste Überprüfung

<img alt="Unity" src="https://github.com/user-attachments/assets/1abdca5c-c185-4fcd-818d-caaee2b8fec2" />

Nach dem Öffnen sollten Sie einige Grundeinstellungen überprüfen, um sicherzustellen, dass das Projekt korrekt geladen wurde und lauffähig ist:

1. **Szene prüfen:**
    - Öffnen Sie im **Project-Fenster** den Ordner `Assets/_Scenes/MainMenu/` und doppelklicken Sie auf die **MainMenuScene**.

      > Nur in dieser Szene funktioniert der **Play Mode** korrekt.\
      > Wird eine andere Szene geöffnet, startet die Anwendung nicht richtig.
2. **Target Platform kontrollieren:**
    - Menü: `File > Build Profiles > WebDeployment` auswählen
    - Falls nötig, auf **„Switch Platform“** klicken, um WebGL zu aktivieren.
3. **Konsolenmeldungen prüfen:**
    - Öffnen Sie das **Console-Fenster** (`Window > General > Console`).
    - Es dürfen **keine roten Fehlermeldungen** angezeigt werden.
4. **Game View konfigurieren:**
    - Öffnen Sie das **Game-Fenster** (`Window > General > Game`).
    - Oben in der Leiste von „Game“ auf **Simulator** umstellen.
    - Als **Device** z. B. _Samsung Galaxy Note20 Ultra 5G_ auswählen.

      > Damit wird die Darstellung an gängige Smartphone-Auflösungen angepasst.
5. **Testlauf durchführen:**
    - Starten Sie das Projekt über den **Play-Button** in der oberen Menüleiste.
    - Prüfen Sie, ob das Hauptmenü korrekt geladen und bedienbar ist.

---

**Ergebnis:**\
Das Projekt ist nun erfolgreich in **Unity** geöffnet, richtig konfiguriert und kann im **Play Mode** getestet oder für den **WebGL-Build** vorbereitet werden.

---

## 4.5 Herunterladen und in Betrieb nehmen des Backends

Dieses Kapitel beschreibt den **Betrieb des Backends auf einem Linux-Server**, inkl. Download des **Repositories**, **IDE**-Empfehlungen (**IntelliJ** + **Maven**), **Server**-Vorbereitung, **Build** (**JAR**), Konfiguration, **Deployment**, Betrieb (**systemd**) sowie den Einsatz von **PuTTY** und **FileZilla** zur Verwaltung.

---

### 4.5.1 Überblick

- **Technologien**: Java 17, **Spring Boot**, **Maven** (Wrapper vorhanden), **PostgreSQL**
- **Artefakt**: `Kite2Server.jar` (unter `target/`)
- **Konfiguration**: per `application.yml` und/oder Umgebungsvariablen / `.env`
- **Zielsystem**: Linux-Server mit **systemd**

---

### 4.5.2 Voraussetzungen

- Linux-Server mit **Shell**-Zugriff
- **OpenJDK 17** (oder kompatibel)
- **PostgreSQL**-Datenbank (lokal oder extern)
- (Optional) **Maven** lokal – **oder Maven Wrapper** `./mvnw`
- **OpenAI-API-Schlüssel** (`OPENAI_API_KEY`) und ggf. weitere Parameter (`OPENAI_MODEL`, `OPENAI_TEMPERATURE`, `OPENAI_MAX_TOKENS`)
- (Optional) **Basic-Auth** via `API_USERNAME` / `API_PASSWORD`
- **Empfohlen: SSH-Schlüsselbasierte Anmeldung** – erzeugen mit **PuTTYgen** (siehe [4.4.9 SSH-Zugriff & Dateiverwaltung: PuTTY & FileZilla](#449-ssh-zugriff--dateiverwaltung-putty--filezilla))

---

### 4.5.3 Repository herunterladen

Das benötigte **Repository** wird heruntergeladen (geklont), um lokal mit dem Projekt arbeiten zu können. Die detaillierte Anleitung zum Klonen (URL kopieren, **HTTPS / SSH**, **Terminalbefehle**) finden Sie in der [Anlage A.1 Repository klonen](#a1-repository-klonen).

Nach dem erfolgreichen Klonen steht das **Repository** lokal zur Verfügung und kann für die folgenden Konfigurations- und **Deployment**-Schritte verwendet werden.

---

### 4.5.4 IDE-Empfehlung: IntelliJ IDEA mit Maven

**IntelliJ IDEA** bietet eine sehr gute Integration für **Spring Boot** und **Maven**:
- Automatische Erkennung von Maven-Projekten und dem Maven-Wrapper
- Komfortable **Run/Debug-Konfigurationen** für Spring Boot
- Umfangreiche Unterstützung für **Refactoring**, **Code-Analyse** und **Debugging** in Java
- Eingebautes Spring-Tooling (z. B. Anzeige von Bean-Beziehungen, Konfigurationen etc.)

Diese Dokumentation zeigt:
1. wie ein neues Spring-Boot-Projekt mit Maven in IntelliJ angelegt wird
2. wie ein bestehendes Spring-Boot-Maven-Projekt das erste Mal in IntelliJ geöffnet wird

#### Teil A: Neues Spring-Boot-Projekt mit Maven in IntelliJ anlegen

**Voraussetzungen:**
- Installierte **Java Development Kit (JDK)** Version **17**
- Installiertes **IntelliJ IDEA** (Community Edition reicht: https://www.jetbrains.com/idea/)
- **Internetzugang** (für das erste Laden der Maven-Dependencies)

**1. Neues Projekt mit Spring Initializr in IntelliJ erstellen**

> Hinweis: Wir gehen hier von der **kostenlosen Community-Edition** von IntelliJ aus.  
> Dort ist der eingebaute Spring-Initializr-Wizard eingeschränkt, daher wird der **Web-Generator** unter https://start.spring.io/ verwendet.

1. Browser öffnen und **https://start.spring.io/** aufrufen.
2. Basis-Einstellungen setzen:
    - **Project**: `Maven`
    - **Language**: `Java`
    - **Spring Boot**: eine aktuelle, stabile Version (z. B. `3.x.x`)
    - **Project Metadata**:
        - **Group**: z. B. `com.example`
        - **Artifact**: z. B. `demo`
        - **Name**: z. B. `demo`
    - **Packaging**: `Jar`
    - **Java**: `17`
3. Benötigte Spring-Boot-Dependencies auswählen (Button **ADD DEPENDENCIES**):
    - `spring-boot-starter-actuator` für Monitoring und Metriken.
    - `spring-boot-starter-data-jpa` für JPA-/Hibernate-Integration.
    - `spring-boot-starter-security` für Sicherheits- und Authentifizierungsfunktionen.
    - `spring-boot-starter-web` für REST-/Web-Anwendungen (Spring MVC und eingebetteter Server).
4. Auf **GENERATE** klicken. Es wird ein ZIP-Archiv heruntergeladen.
5. Das ZIP-Archiv lokal entpacken:
    - z. B. nach `C:\dev\demo` (Windows) oder `~/dev/demo` (Linux/macOS).
    - Im entpackten Ordner liegt u. a. eine `pom.xml`.
6. In IntelliJ IDEA **Open** auswählen und den entpackten Projektordner öffnen.
7. IntelliJ erkennt das Projekt als **Maven-Projekt** und importiert es. Ggf. auf **Import** klicken.

**2. Projektstruktur verstehen**

Nach dem Erstellen des Projekts sollte ungefähr folgende Struktur vorhanden sein:
- `pom.xml`
- `mvnw` / `mvnw.cmd`
- `src/main/java`
- `src/main/resources`
- `src/test/java`

Wichtige Dateien:
- **`pom.xml`**: zentrale Maven-Konfiguration
- **`src/main/java`**: Java-Code, inkl. der Main-Klasse mit `@SpringBootApplication`
- **`src/main/resources/application.properties`** oder `application.yml`: Konfiguration von Spring Boot (z. B. Port, DB-URL usw.)

**3. Einmalige Projekteinstellungen vornehmen**

1. **Project SDK setzen**:
    - Menü: `File → Project Structure → Project`
    - „Project SDK“ und „Project language level“ auf **17** setzen.
2. **Maven-Integration prüfen**:
    - Im **„Maven“**-Tool-Window (rechts) sollte das Projekt sichtbar sein.
    - **Maven Wrapper verwenden (empfohlen)**: IntelliJ sollte den im Projekt vorhandenen Wrapper (`mvnw`) automatisch nutzen.
    - Optional: Maven-Import manuell über das „Refresh“-Symbol anstoßen.

**4. Projekt das erste Mal bauen (Maven-Build)**

Um sicherzustellen, dass alles korrekt eingerichtet ist:
1.  Im Maven-Tool-Window unter **Lifecycle** die Goals `clean` und danach `package` ausführen.
2.  Maven löscht alte Artefakte, kompiliert den Code, führt Tests aus und erstellt das JAR-File im `target`-Verzeichnis.

**5. Spring-Boot-Run-Konfiguration anlegen**

1. Eine Main-Klasse mit der Annotation `@SpringBootApplication` muss vorhanden sein.
2. Menü: `Run → Edit Configurations`
3. Auf das **„+“**-Symbol klicken und **„Spring Boot“** auswählen.
4. Konfiguration benennen und die Main-Klasse auswählen.
5. Oben rechts die neue Konfiguration auswählen und auf den **Run-Button** (grüner Pfeil) klicken.

Wenn alles korrekt ist, sollte im Run-Console-Output zu sehen sein, wie Spring Boot startet und z. B. auf Port `8080` lauscht.  
Die Anwendung kann dann z. B. unter `http://localhost:8080` im Browser getestet werden (sofern ein Web-Endpoint definiert ist).

#### Teil B: Bestehendes Spring-Boot-Projekt mit Maven erstmals in IntelliJ öffnen

**1. Projektquellcode bereitstellen**

Klonen Sie das Projekt wie oben beschrieben. Im Root-Ordner muss eine **`pom.xml`** liegen.

**2. Projekt in IntelliJ öffnen**

1. IntelliJ starten und **„Open“** auswählen.
2. Den Projektordner auswählen.
3. IntelliJ sollte das Projekt als Maven-Projekt erkennen und importieren. Falls nicht, rechtsklicken Sie auf die `pom.xml` → **„Add as Maven Project“**.

**3. JDK-Version und Maven-Konfiguration prüfen**

1. **Project SDK einstellen**: Unter `File → Project Structure → Project` das SDK und Language Level auf **17** setzen.
2. **Maven-Konfiguration prüfen**: Im Maven-Tool-Window auf **„Reload All Maven Projects“** klicken, um sicherzugehen, dass alle Abhängigkeiten korrekt geladen sind.

**4. Spring-Boot-Run-Konfiguration für ein bestehendes Projekt anlegen**

1. Im Project-View die Hauptklasse suchen (in diesem Projekt: `Kite2ServerApplication` unter `src/main/java/com/hhn/kite2server`).
2. Eine neue **Spring Boot** Run-Konfiguration erstellen (`Run → Edit Configurations → +`).
3. Einen Namen vergeben und die gefundene Main-Klasse sowie das zugehörige Modul auswählen.
4. Die Konfiguration starten.

Wenn die Anwendung fehlerfrei startet, erscheint im Log u. a. eine Zeile, die anzeigt, dass der Tomcat-Server auf einem bestimmten Port lauscht, z. B. `8080`.\
Über diesen Port kann die Anwendung im Browser oder per API-Client aufgerufen werden.

#### Teil C: Typische Probleme und Lösungen

- **Falsches JDK / kein JDK gesetzt**
    - **Symptome:**
        - Rote Fehler in fast allen Klassen
        - Build schlägt fehl
        - Meldungen wie „No JDK specified“
    -   **Lösung**: Unter `File → Project Structure → Project` das SDK und Language Level auf **17** setzen.
- **Maven-Dependencies werden nicht gefunden**
    - **Symptome:**
        - Klassen aus Dependencies (z. B. `org.springframework.*`) sind rot markiert.
    - **Lösung**: Im Maven-Tool-Window auf **„Reload All Maven Projects“**“ klicken oder `mvn clean package` im Terminal ausführen.
- **Spring-Boot-Run-Konfiguration startet nicht**
    - **Symptome:**
        - „No main class specified“
        - „Main class not found“
    - **Lösung**: Sicherstellen, dass in der Run-Konfiguration die korrekte Main-Klasse und das korrekte Modul ausgewählt sind.
- **Port bereits belegt**
    - **Symptom:**
        - Beim Starten Fehlermeldung, dass der Port (z. B. `8080`) bereits in Verwendung ist.
    - **Lösung**: Den anderen Service auf diesem Port stoppen oder den Port in `application.yml` ändern (z. B. `server.port=8081`).

---

### 4.5.5 Linux-Server vorbereiten (Spring Boot + PostgreSQL)

> Beispielhaft für **Debian/Ubuntu**. Für andere Distributionen die passenden Paketnamen/Kommandos verwenden.  
> Für die folgenden Befehle ist `sudo` erforderlich.

---

**1. System aktualisieren & Grundpakete installieren**

Bevor Java, PostgreSQL und die Anwendung installiert werden, sollte das System auf einem aktuellen Stand sein und einige Basis-Werkzeuge installiert werden.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl unzip
```

Erläuterung der Befehle:

- `sudo apt update`: Lädt die aktuelle Paketliste von den Paketquellen.
- `sudo apt upgrade -y`: Installiert alle verfügbaren Updates für bereits installierte Pakete. /
  Die Option `-y` bestätigt alle Rückfragen automatisch mit „Ja“, damit der Befehl ohne Nachfragen durchläuft.
- `sudo apt install -y curl unzip`: Installiert **curl** (für Downloads/API-Tests) und **unzip** (zum Entpacken von ZIP-Archiven).

---

**2. Java 17 installieren**

Die Spring-Boot-Anwendung wird mit **Java 17** betrieben, daher muss ein passendes JDK installiert sein.

```bash
sudo apt install -y openjdk-17-jdk
java -version
```

Erläuterung der Befehle:

- `sudo apt install -y openjdk-17-jdk`: Installiert das OpenJDK 17 (Java Development Kit).
- `java -version`: Prüft, ob die Installation korrekt war. Die Ausgabe sollte `openjdk version "17..."` anzeigen.

---

**3. PostgreSQL installieren und einrichten**

Als Datenbank kommt **PostgreSQL** zum Einsatz.

**Installation des Datenbankservers:**
```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql
```

Erläuterung der Befehle:

- `sudo apt install -y postgresql postgresql-contrib`: Installiert den PostgreSQL-Server und zusätzliche Erweiterungen (`contrib`).
- `sudo systemctl enable --now postgresql`: Startet den Dienst sofort und sorgt dafür, dass er bei jedem Systemstart automatisch gestartet wird.

**Datenbank & Benutzer\*in anlegen:**
Als Nächstes wird ein eigener Datenbankbenutzer und eine Datenbank für die Anwendung angelegt. Wechseln Sie dazu in die PostgreSQL-Konsole:
```bash
sudo -u postgres psql
```

- `sudo -u postgres psql`: Startet die interaktive PostgreSQL-Konsole (`psql`) als Benutzer\*in **postgres** (Standard-Admin-Benutzer\*in von PostgreSQL).

Führen Sie in der `psql`-Konsole die folgenden SQL-Befehle aus. **Ersetzen Sie `GEHEIMES_PASSWORT` durch ein sicheres, starkes Passwort.**

```sql
CREATE USER kite WITH PASSWORD 'GEHEIMES_PASSWORT' LOGIN;
CREATE DATABASE kite OWNER kite ENCODING 'UTF8';
GRANT ALL PRIVILEGES ON DATABASE kite TO kite;
\q
```

Erläuterung der SQL-Befehle:

- `CREATE USER kite WITH PASSWORD 'GEHEIMES_PASSWORT' LOGIN;`: Legt einen neuen PostgreSQL-Benutzer\*in mit dem Namen `kite` an und einem Passwort an.
- `CREATE DATABASE kite OWNER kite ENCODING 'UTF8';`: Erstellt eine neue Datenbank namens `kite`, weist sie dem Benutzer\*in `kite` als Eigentümer\*in zu und legt die Zeichenkodierung auf UTF-8 fest, was für internationale Anwendungen empfohlen wird.
- `GRANT ALL PRIVILEGES ON DATABASE kite TO kite;`: Stellt sicher, dass der\*die Benutzer\*in `kite` alle Rechte auf der Datenbank `kite` besitzt.
- `\q`: Beendet die `psql`-Konsole und kehrt zur Shell zurück.

**Verbindung aus der Anwendung**

Die Spring-Boot-Anwendung verbindet sich später typischerweise mit der URL `jdbc:postgresql://localhost:5432/kite`.
- `localhost`: Verbindung von derselben Maschine (dem Server) aus.
- `5432`: Standard-Port von PostgreSQL.
- `kite`: Name der Datenbank, die oben angelegt wurde.

Die passenden Zugangsdaten in `application.yml` könnten z. B. so aussehen (Beispiel):

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/kite
spring.datasource.username=kite
spring.datasource.password=GEHEIMES_PASSWORT
```

---

### 4.5.6 Build (JAR) mittels IntelliJ erstellen

1. **Maven Tool Window** → _Lifecycle_ → **clean** → **package**
2. Das **Artefakt** entsteht unter: `target/Kite2Server.jar`

Die .jar muss jedes Mal neu gebuildet werden, wenn sich etwas am Code geändert hat.

---

### 4.5.7 Konfigurationsdateien erstellen (Server)

> **Ziel:** Konfiguration (insbesondere Passwörter / API-Keys) von der Anwendung trennen und **nicht** ins JAR packen. Stattdessen liegen Konfigurationsdateien neben dem JAR und Werte können per **Umgebungsvariablen** überschrieben werden.

---

**1. Anwendungskonfiguration: `/opt/kite2server/application.yml`**

**Datei erstellen**

1. Erstellen Sie das Verzeichnis (falls noch nicht vorhanden):

```bash
sudo mkdir -p /opt/kite2server
```

2. Erstellen Sie die Datei `application.yml` mit einem Editor (z. B. `nano`):

```bash
sudo nano /opt/kite2server/application.yml
```

3. Fügen Sie folgenden Inhalt ein:

```yaml
server:
  port: 8080

spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/kite}
    username: ${SPRING_DATASOURCE_USERNAME:kite}
    password: ${SPRING_DATASOURCE_PASSWORD:changeme}
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

# OpenAI / App-spezifisch
openai:
  model: ${OPENAI_MODEL:gpt-4o}
  temperature: ${OPENAI_TEMPERATURE:0.5}
  max-tokens: ${OPENAI_MAX_TOKENS:2000}
```

4. Datei speichern und Editor schließen (in `nano`: `Strg+O`, Enter, `Strg+X`).

**Erklärung der Inhalte von `application.yml`**

- `server.port`:
    - Die Anwendung läuft auf **Port 8080**.
    - Wenn auf demselben Server etwas anderes Port 8080 nutzt (oder ein Reverse-Proxy eingesetzt wird), kann dieser Wert angepasst werden, z. B. `8081`.
- `spring.datasource.*`: Definiert die Datenbankverbindung. Die Syntax `${ENV_NAME:default}` bedeutet: Wenn die Umgebungsvariable `ENV_NAME` gesetzt ist, wird dieser Wert verwendet, ansonsten der `default`-Wert.
- `jpa.hibernate.*`: Konfiguriert Hibernate, das Werkzeug für die Datenbank-Interaktion. `ddl-auto: update` sorgt dafür, dass die Tabellenstruktur automatisch an das Datenmodell angepasst wird.
- `openai.*`: Einstellungen für den Zugriff auf OpenAI-API. Die eigentlichen Secrets (wie der API-Key) werden nicht hier, sondern in der .env-Datei hinterlegt.

---

**2. Umgebungsvariablen-Datei: `/opt/kite2server/kite2server.env`**

Diese Datei enthält alle **sensiblen Werte** (Datenbank-Passwort, API-Key, etc.) und wird später vom `systemd`-Dienst eingelesen.

**Datei erstellen**

1. Datei mit einem Editor anlegen:

```bash
sudo nano /opt/kite2server/kite2server.env
```

2. Folgenden Inhalt einfügen und die **Platzhalter anpassen**:

```bash
# --- Datenbank ---
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/kite
SPRING_DATASOURCE_USERNAME=kite
SPRING_DATASOURCE_PASSWORD=GEHEIMES_PASSWORT

# --- OpenAI ---
OPENAI_API_KEY=Ihr_key_beginnend_mit_sk
OPENAI_MODEL=gpt-4o
OPENAI_TEMPERATURE=0.5
OPENAI_MAX_TOKENS=2000

# --- Security Layer ---
API_USERNAME=admin
API_PASSWORD=sehrGeheim
```

3. Datei speichern und Editor schließen.

**Erklärung der Inhalte:**
- `SPRING_DATASOURCE_PASSWORD`: Muss das **geheime Passwort** sein, das Sie bei der PostgreSQL-Einrichtung vergeben haben.
- `OPENAI_API_KEY`: Ihr persönlicher API-Key von OpenAI. **Niemals** in Git oder öffentliche Dokumentationen einchecken!

---

**3. Dateirechte einschränken**

Zum Schutz der Secrets (API-Keys, Passwörter) sollten die Konfigurationsdateien nur für die technischen Benutzer\*innen lesbar sein, unter dem der Dienst läuft (hier beispielhaft `kite`).

```bash
sudo chown kite:kite /opt/kite2server/kite2server.env /opt/kite2server/application.yml
sudo chmod 640 /opt/kite2server/kite2server.env
```

- `sudo chown kite:kite ...`
    - Setzt den\*die Besitzer\*in der Dateien auf Benutzer\*in `kite` und Gruppe `kite`.
    - Damit hat der Service-Benutzer volle Kontrolle über seine Konfiguration.
- `sudo chmod 640 /opt/kite2server/kite2server.env`
    - Rechte `640` bedeuten:
        - Besitzer\*in (`kite`): lesen + schreiben
        - Gruppe: lesen
        - andere Benutzer\*innen: **keine** Rechte
    - Dadurch ist die Datei nicht für „alle“ sichtbar.  
      → Sehr wichtig, weil hierin Passwörter und API-Keys stehen.

---

### 4.5.8 Artefakte auf den Server übertragen

> Das lokal erzeugte JAR-File (z. B. `Kite2Server.jar`) muss auf den Linux-Server kopiert werden, damit es dort ausgeführt werden kann.  
> Bisher existiert das Artefakt nur auf dem Entwicklerrechner (im `target/`-Ordner).  
> Mit [**SCP**](#4481-%C3%BCber-scp-cli) oder [**SFTP (z. B. FileZilla)**](#4482-mit-filezilla-gui) wird diese Datei sicher über **SSH** auf den Server übertragen.

---

#### 4.5.8.1 Über `scp` (CLI)


- `scp` (secure copy) ist ein Kommandozeilen-Tool, um Dateien **verschlüsselt** über das Netzwerk zu kopieren.
- Es nutzt denselben Kanal wie `ssh` (SSH-Protokoll), d. h.:
    - gleiche Zugangsdaten (Benutzer\*in/Passwort oder SSH-Key),
    - gleiche Sicherheit (verschlüsselte Verbindung).
- Das ist der einfachste Weg, um ein Build-Artefakt aus `target/` direkt in das Installationsverzeichnis auf dem Server zu befördern (z. B. `/opt/kite2server/`).

**Voraussetzungen:**

- Sie haben bereits eine SSH-Verbindung zum Server. (Siehe [4.4.9 SSH-Zugriff & Dateiverwaltung: PuTTY & FileZilla](#449-ssh-zugriff--dateiverwaltung-putty--filezilla) für eine entsprechende Anleitung)


**Kommando:**

```bash
# lokal ausführen (auf Ihrem Entwicklungsrechner, im Projektordner):
scp target/Kite2Server.jar user@server:/opt/kite2server/
```

**Erklärung des Kommandos im Detail:**

- `scp`  
  Das Programm „secure copy“.  
  Syntax grob:  
  `scp [OPTIONEN] QUELLE ZIEL`

- `target/Kite2Server.jar`
    - **Quelle (local)**:
        - Dies ist der Pfad zur Datei, die kopiert werden soll.
        - `target/` ist der Standard-Build-Ordner von Maven.
        - `Kite2Server.jar` ist das erzeugte JAR.
    - Dieser Pfad ist **relativ** zum aktuellen Arbeitsverzeichnis.  
      → Typischerweise führen Sie den Befehl im Projekt-Root aus, wo auch der `target/`-Ordner liegt.

- `user@server:/opt/kite2server/`
    - **Ziel (remote)**:
        - `user@server`:
            - `user`: SSH-Benutzer\*innenname auf dem Server (z. B. `kite`, `ubuntu`, `deploy`, … Alternativ root user).
            - `server`: Hostname oder IP-Adresse des Servers (z. B. `server.example.com` oder `192.168.1.10`).
        - `:/opt/kite2server/`:
            - Pfad auf dem Server, **in den die Datei kopiert wird**.
            - Der abschließende Slash `/` bedeutet: „In dieses Verzeichnis kopieren“.
    - Zusammen bedeutet das:  
      → „Kopiere die Datei in das Verzeichnis `/opt/kite2server/` auf dem Server, verbunden als Benutzer\*in `user`.“

**Was passiert beim Ausführen?**

- Die Shell versucht, eine SSH-Verbindung zu `server` mit dem\*der Benutzer\*in `user` aufzubauen.
- Wenn ein Passwort notwendig ist, werden Sie nach dem Passwort der nutzenden Person `user` auf dem Server gefragt (oder es wird ein SSH-Key verwendet).
- Nach erfolgreicher Authentifizierung wird:
    - die Datei `target/Kite2Server.jar` gelesen,
    - verschlüsselt übertragen,
    - im Verzeichnis `/opt/kite2server/` abgelegt.
- Auf dem Server gehört die Datei dann dem\*der Benutzer\*in `user` (sofern nicht nachträglich mit `chown` geändert).

**Varianten:**

- Mit explizitem SSH-Key:

  ```bash
  scp -i ~/.ssh/id_ed25519 target/Kite2Server.jar user@server:/opt/kite2server/
  ```

    - `-i ~/.ssh/id_ed25519`  
      Gibt den Pfad zu einer bestimmten SSH-Schlüsseldatei an, falls nicht der Standard verwendet werden soll.

- Mit anderem Port (falls SSH nicht auf Port 22, sondern z. B. 2222 läuft):

  ```bash
  scp -P 2222 target/Kite2Server.jar user@server:/opt/kite2server/
  ```

    - `-P 2222`  
      (Großes P) gibt den SSH-Port an, hier `2222`.

---

#### 4.5.8.2 Mit FileZilla (GUI)

- Nicht jede\*r arbeitet gerne auf der Kommandozeile.
- **FileZilla** bietet eine grafische Oberfläche, um Dateien komfortabel per Drag-&-Drop zu übertragen.
- Statt `scp` auf der CLI nutzt FileZilla **SFTP** (SSH File Transfer Protocol), also ebenso eine **verschlüsselte** Verbindung über SSH.

**Wichtig:**  
Es wird **SFTP** verwendet, **nicht** „normales“ FTP.  
SFTP läuft über **Port 22** und verwendet dieselben Zugangsdaten wie `ssh`.

**Schritte in FileZilla:**

1. **Protokoll**: `SFTP – SSH File Transfer Protocol`

    - SFTP (nicht zu verwechseln mit FTPS) ist direkt an SSH gekoppelt.
    - Das bedeutet:
        - gleiche Sicherheit wie SSH,
        - gleiche Benutzer\*innenkonten,
        - gleiche Schlüsseldateien.

2. **Host**: `server.example.com` oder IP

    - Hier wird entweder:
        - der **Hostname** des Servers eingetragen (z. B. `myserver.company.local` oder `server.example.com`),
        - oder die **IP-Adresse** (z. B. `203.0.113.42`).
    - Entspricht dem `server` aus dem `scp`-Beispiel.

3. **Port**: `22`

    - Standardport für SSH/SFTP.
    - Falls der Server auf einem anderen Port lauscht (z. B. `2222`), diesen hier eintragen.

4. **Benutzer\*in/Account**: SSH-User

    - Das ist genau derselbe Account, den Sie auch beim SSH-Login verwenden, z. B.:
        - `kite`
        - `ubuntu`
        - `deploy`
    - Entspricht dem `user` aus dem `scp`-Beispiel (`user@server`).

5. **Passwort** oder **Schlüsseldatei**

    - **Passwort**:
        - Wenn Ihr SSH-Zugang über ein Passwort gesichert ist, tragen Sie dieses hier ein.
    - **Schlüsseldatei**:
        - Wenn Sie sich mit SSH-Key authentifizieren, können Sie in FileZilla unter:
            - `Bearbeiten → Einstellungen → SFTP`
            - Ihren privaten Schlüssel (z. B. `~/.ssh/id_ed25519`) hinzufügen.
        - Dann wird der Key bei der Verbindung verwendet, ähnlich wie bei `ssh`/`scp`.

6. **Ziel: `/opt/kite2server/`**

    - Nach dem Verbinden zeigt FileZilla:
        - links: Ihre **lokalen Dateien**,
        - rechts: die **Dateien auf dem Server**.
    - Rechts im Server-Fenster:
        - Wechseln Sie in das Verzeichnis `/opt/kite2server/`.
            - Falls es nicht existiert, muss es z. B. über ein Terminal mit `sudo mkdir -p /root` angelegt werden. Alternativ kann dies auch über die FileZilla-GUI gemacht werden.
    - Links:
        - Navigieren Sie zum lokalen Projektordner,
        - öffnen Sie den `target/`-Ordner,
        - suchen Sie `Kite2Server.jar`.
    - Kopieren:
        - Ziehen Sie `Kite2Server.jar` per Drag-&-Drop von links (lokal) nach rechts (`/opt/kite2server/` auf dem Server).
    - FileZilla zeigt den Fortschritt der Übertragung an; nach Abschluss liegt die Datei auf dem Server.

**Was passiert dabei technisch?**

- FileZilla baut im Hintergrund eine **SFTP-Verbindung** zum Server auf:
    - über SSH,
    - mit den angegebenen Zugangsdaten.
- Die Datei wird verschlüsselt übertragen,
- im Zielverzeichnis `/opt/kite2server/` abgelegt (mit den Rechten des verbundenen Accounts).

---

#### 4.5.8.3 Zusammenfassung

- **Warum diese Schritte?**
    - Um das lokal gebaute JAR (`Kite2Server.jar`) sicher auf den Linux-Server zu kopieren, damit es dort **gestartet** werden kann.
    - Ohne diesen Schritt würde der Server weiterhin alte Versionen verwenden oder gar keine Anwendung haben.

- **`scp` (CLI)**:
    - Direktes Kommandozeilenwerkzeug.
    - Befehl:

      ```bash
      scp target/Kite2Server.jar user@server:/opt/kite2server/
      ```

    - Kopiert die JAR-Datei via SSH verschlüsselt in das Verzeichnis `/opt/kite2server/` auf dem Server.

- **FileZilla (GUI)**:
    - Grafische Alternative zu `scp`.
    - Verbindung per **SFTP** (über SSH) mit den gleichen Zugangsdaten wie `ssh`.
    - JAR per Drag-&-Drop vom lokalen `target/`-Ordner ins Server-Verzeichnis `/opt/kite2server/` kopieren.

In beiden Fällen ist das Ergebnis identisch:  
Die neue Version der Anwendung liegt als JAR auf dem Server im vorgesehenen Installationsverzeichnis und kann dort im nächsten Schritt (z. B. per `systemd`-Service) gestartet werden.


---

### 4.5.9 SSH-Zugriff & Dateiverwaltung: PuTTY & FileZilla

> **Ziel:** Sichere Anmeldung per **SSH-Schlüssel** statt Passwort  
> – weniger tippen, besser automatisierbar und bietet einen deutlich höheren Schutz vor unbefugtem Zugriff.

---

#### 4.5.9.1 SSH-Schlüsselpaar mit PuTTYgen erzeugen und auf dem Server hinterlegen

Hier geht es darum, ein **Schlüsselpaar** zu erzeugen:

- **Privater Schlüssel** → bleibt **auf Ihrem Windows-Rechner**, wird nicht verteilt
- **Öffentlicher Schlüssel** → landet **auf dem Server** in `~/.ssh/authorized_keys`

Danach meldet sich Ihr SSH-Client (PuTTY, FileZilla) mit dem **privaten** Schlüssel beim Server an,  
der Server vergleicht mit dem **öffentlichen** Schlüssel – passt es, ist die Anmeldung erlaubt.

---

##### Schritt 1: PuTTYgen starten

1. Unter **Windows** das **PuTTY-Paket** installieren: https://putty.org/index.html
2. **PuTTYgen** öffnen

- PuTTYgen ist das Tool aus dem PuTTY-Paket, das **SSH-Schlüsselpaare** erzeugt.
- Das Ergebnis ist:
    - ein privater Schlüssel im **.ppk-Format** (PuTTY Private Key),
    - ein öffentlicher Schlüssel im Textformat für den Server.

---

##### Schritt 2: Key-Typ wählen

- **Empfohlen:** *Ed25519* (EdDSA)
- **Alternativ (Legacy):** *RSA* mit **3072/4096 Bit**

Warum Ed25519?
- Moderner Algorithmus, kürzere Schlüssel, schneller, bei gleicher Sicherheit.
- Wird von aktuellen Linux-Distributionen in der Regel unterstützt.

Warum RSA 3072/4096?
- Falls der Server oder alte Tools **Ed25519** nicht unterstützen.
- Längere Schlüssel (z. B. 4096 Bit) bieten ausreichend Sicherheit, sind aber etwas „schwergewichtiger“.

---

##### Schritt 3: Schlüssel erzeugen

In PuTTYgen:

1. Key-Typ auswählen (z. B. `Ed25519`)
2. Auf **Generate** klicken
3. Maus zufällig innerhalb des Fensters bewegen, bis der Fortschrittsbalken voll ist

Was passiert hier?
- PuTTYgen sammelt **Entropie** (Zufälligkeit), indem Sie die Maus bewegen.
- Daraus wird ein **kryptographisch sicherer Schlüssel** erzeugt, der nicht erraten werden kann.

---

##### Schritt 4: Kommentar & Passphrase setzen (empfohlen)

In PuTTYgen:

- `Key comment`: z. B. `alice@laptop`
- `Key passphrase` + `Confirm passphrase`: ein sicheres Passwort für den **privaten Schlüssel**

Warum?

- **Key comment** hilft Ihnen später zu erkennen, von welchem Rechner der Schlüssel stammt.
- Die **Passphrase** verschlüsselt den privaten Schlüssel auf der Festplatte:
    - Wenn jemand Ihre `.ppk`-Datei stiehlt, kann er sie **ohne Passphrase** nicht verwenden.
    - Damit haben Sie eine **zweite Schutzschicht**:
        1. Dateizugriff auf Ihren Rechner
        2. Kenntnis der Passphrase

Ohne Passphrase ist es bequemer, aber deutlich unsicherer – gerade auf Laptops nicht zu empfehlen.

---

##### Schritt 5: Privaten Schlüssel speichern

In PuTTYgen:

- **Save private key**
- z. B. unter: `C:\Users\<IhrUser>\.ssh\id_ed25519.ppk`

Wichtig:

- Die Datei `*.ppk` ist Ihr **privater Schlüssel**
- Sie bleibt **auf Ihrem Windows-Rechner**
- **Nie per Mail oder Messenger verschicken**, nicht in Git, nicht auf Netzlaufwerke legen, die alle lesen können.

---

##### Schritt 6: Öffentlichen Schlüssel kopieren/speichern

In PuTTYgen sehen Sie oben ein großes Textfeld:

> „Public key for pasting into OpenSSH authorized_keys file“

- Inhalt beginnt mit `ssh-ed25519 AAAA...` oder `ssh-rsa AAAA...`
- Diesen **kompletten Text** markieren und kopieren (Strg+C)
- Optional: Zusätzlich mit **Save public key** als Datei (z. B. `id_ed25519.pub`) speichern.


- Genau dieser Text muss später in die Datei `~/.ssh/authorized_keys` des Ziel-Users auf dem Server.
- Nur dieser **öffentliche** Teil wird verteilt – er ist **nicht geheim**.

---

##### Schritt 7: Public Key auf dem Server hinterlegen

Angenommen, Sie melden sich als Benutzer\*in `user` auf dem Server an (mit Passwort oder bereits existierendem Key):

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
# -> kopierten Public Key in eine neue Zeile einfügen, speichern
chmod 600 ~/.ssh/authorized_keys
chown -R "$USER":"$USER" ~/.ssh
```

- `mkdir -p ~/.ssh`
    - Legt das Verzeichnis `~/.ssh` an (falls es noch nicht existiert).
    - `~` ist das Home-Verzeichnis des aktuellen Users (z. B. `/home/user`).
    - `-p` sorgt dafür, dass kein Fehler kommt, wenn das Verzeichnis schon existiert.

- `chmod 700 ~/.ssh`
    - Setzt die Rechte des Verzeichnisses `~/.ssh` auf:
        - Besitzer\*in: lesen, schreiben, ausführen
        - Gruppe: keine Rechte
        - Andere: keine Rechte
    - Wichtig, weil SSH sehr strikt ist: `~/.ssh` darf **nicht** für andere lesbar sein.

- `nano ~/.ssh/authorized_keys`
    - Öffnet die Datei `authorized_keys` im Editor **nano**.
    - Wenn die Datei noch nicht existiert, wird sie neu angelegt.
    - In diese Datei fügen Sie (per Rechtsklick/Strg+Shift+V) den **öffentlichen Schlüssel** ein, den Sie in PuTTYgen kopiert haben.
    - **Jeder Schlüssel kommt in eine eigene Zeile.**

- `chmod 600 ~/.ssh/authorized_keys`
    - Setzt die Rechte der Datei auf:
        - Besitzer\*in: lesen, schreiben
        - Gruppe: keine Rechte
        - Andere: keine Rechte
    - Ohne diese restriktiven Rechte verweigert der SSH-Daemon oft die Verwendung des Keys.

- `chown -R "$USER":"$USER" ~/.ssh`
    - Setzt Besitzer\*in und Gruppe der kompletten `~/.ssh`-Hierarchie auf den\*der aktuellen Benutzer\*in.
    - Wichtig, wenn Sie z. B. per `sudo` für einen anderen User die Dateien angelegt haben.
    - `$USER` ist eine Shell-Variable, die den aktuellen Benutzer\*innennamen enthält.

Nach diesen Schritten:

- kennt der Server Ihren **öffentlichen Schlüssel**
- und akzeptiert Verbindungen, die mit dem passenden **privaten Schlüssel** signiert sind.

---

##### Schritt 8: SSH-Daemon optional härten

In `/etc/ssh/sshd_config` (als `root`):

```text
PubkeyAuthentication yes
PasswordAuthentication no        # optional: nur noch Schlüssel zulassen
ChallengeResponseAuthentication no
```

Was bewirken diese Einstellungen?

- `PubkeyAuthentication yes`
    - Aktiviert die Anmeldung per **öffentlichem Schlüssel** (Key-Auth).

- `PasswordAuthentication no` (optional)
    - Verbietet Anmeldung mit Passwort.
    - Danach können sich nur noch Benutzer\*innen mit einem gültigen Schlüssel anmelden.
    - Sehr sicher, aber Sie sollten vorher sicherstellen, dass Ihr Key-Setup funktioniert,  
      sonst können Sie sich selbst aussperren.

- `ChallengeResponseAuthentication no`
    - Deaktiviert alternative (passwortähnliche) Anmeldeverfahren, die nicht benötigt werden.

Änderungen übernehmen:

```bash
sudo systemctl reload sshd
```

- Lädt die Konfiguration neu, ohne laufende Verbindungen hart zu trennen.
- Bei Fehlern in der Konfiguration kann der Dienst evtl. nicht neu starten – daher mit Vorsicht ändern.

---

##### Troubleshooting

- **„Server refused our key“**
    - Rechte/Owner von `~/.ssh` und `authorized_keys` prüfen (`700` und `600`, Besitzer\*in = Benutzer\*in selbst).
    - Prüfen, ob der Key **vollständig** und in **einer Zeile** in `authorized_keys` steht.
    - Sicherstellen, dass Sie sich auch wirklich mit **dem\*der Benutzer\*in** verbinden, für den Sie den Key hinterlegt haben.

- **Key-Typ inkompatibel**
    - Sehr alte Server können evtl. kein Ed25519.
    - Dann einen neuen Schlüssel mit **RSA 3072/4096** erzeugen.

- **FileZilla akzeptiert Key nicht**
    - Unter Windows wollen viele Programme (inkl. FileZilla) das **PPK-Format** von PuTTY.
    - Wenn Sie einen OpenSSH-Key haben, können Sie ihn in PuTTYgen importieren und als `.ppk` speichern.

---

#### 4.5.9.2 PuTTY (SSH)

PuTTY ist der eigentliche **SSH-Client** unter Windows – damit bekommt man ein Terminal auf dem Server.

Wichtige Felder in der Sitzungskonfiguration:

1. **Host Name (or IP address)**
    - Der Name oder die IP des Servers (z. B. `server.example.com` oder `203.0.113.42`).

2. **Port** und **Connection type**
    - `Port`: in der Regel `22` (oder ein anderer, falls der SSH-Dienst umkonfiguriert wurde).
    - `Connection type`: **SSH**.

3. (Empfohlen) **Key-Auth aktivieren**

    - Unter **Connection → SSH → Auth → Credentials**:
        - bei **„Private key file for authentication“** Ihre `.ppk`-Datei auswählen  
          (z. B. `C:\Users\<you>\.ssh\id_ed25519.ppk`).
    - Optional:
        - Unter **Connection → Data** den Benutzer\*innennamen vorkonfigurieren (`Auto-login username`).

   Was passiert dabei?

    - Wenn Sie **Open** klicken:
        - PuTTY baut eine SSH-Verbindung zum Server auf,
        - sendet keine Passwort-Eingabe, sondern nutzt den **privaten Schlüssel**, um sich zu authentifizieren.
    - Falls Sie in PuTTYgen eine **Passphrase** gesetzt haben:
        - PuTTY fragt Sie zunächst nach dieser Passphrase (Schutz des privaten Schlüssels),
        - erst danach findet die eigentliche Anmeldung am Server statt.

   Vorteil:

    - Sie müssen sich kein langes Server-Passwort merken.
    - Der Schlüssel kann nicht durch simples „Brute-Forcing“ des Passwortfeldes erraten werden –  
      der Server akzeptiert sowieso nur Anfragen mit bekanntem Schlüssel.

4. **Session speichern**

    - Im linken Baum ganz oben auf **Session** klicken:
        - `Host Name`, `Port`, `Connection type`, ggf. `Saved Sessions`-Name eintragen (z. B. `kite-prod`).
        - **Save** klicken.
    - Beim nächsten Mal:
        - Auf den gespeicherten Eintrag doppelklicken → alle Einstellungen (Host, Benutzer\*in, Key) werden wiederverwendet.

---

#### 4.5.9.3 FileZilla (SFTP) mit Schlüssel

FileZilla nutzt für SFTP denselben SSH-Mechanismus – nur eben für **Dateiübertragungen** statt interaktiver Shell.

Wichtig ist hier vor allem die **Einbindung des Schlüssels**, nicht die eigentliche Übertragung (die wurde weiter oben bereits beschrieben).

1. **Site Manager öffnen**

    - `File → Site Manager → New Site`
    - Vorteil: Sie können Verbindungsprofile speichern (ähnlich wie Sessions in PuTTY).

2. **Protokoll und Host**

    - **Protocol**: `SFTP` (SSH File Transfer Protocol – also verschlüsselt über SSH)
    - **Host**: Name oder IP des Servers
    - **Port**: `22` (oder der konfigurierte SSH-Port)

3. **Login Type: „Key file“**

    - `Login Type`: `Key file` (oder in manchen Setups `Normal` + SSH-Agent)
    - **User**: der\*dieselbe Benutzer\*in wie für SSH (z. B. `user`)

4. **Key file auswählen**

    - Als **Key file** entweder:
        - direkt eine **PPK-Datei** (unter Windows häufig unterstützt),
        - oder (je nach FileZilla-Version/Plattform) eine **OpenSSH-Keydatei** im `PEM`-Format.
    - Wenn Sie bereits einen Schlüssel mit PuTTYgen erzeugt haben:
        - meist ist die `.ppk`-Datei der richtige Kandidat.
    - Wenn FileZilla Ihr Format nicht akzeptiert:
        - In **PuTTYgen** → `Conversions` →  
          entweder **„Import key“** (OpenSSH → PPK)  
          oder **„Export OpenSSH key“** (PPK → OpenSSH)  
          nutzen, um das passende Format für FileZilla zu erzeugen.

5. **Verbindung testen**

    - Im Site Manager **Connect** klicken.
    - Beim ersten Kontakt fragt FileZilla wie PuTTY nach dem Server-Fingerprint (Vertrauensfrage).
    - Wenn Ihr Schlüssel mit Passphrase geschützt ist:
        - fragt FileZilla Sie nach der **Key-Passphrase**, nicht nach dem Server-Passwort.

Ergebnis:

- Sie haben einen durchgängigen, schlüsselbasierten Zugang:
    - **PuTTY** für Terminal/SSH,
    - **FileZilla** für Dateiübertragungen via SFTP,
- beide nutzen denselben **privaten Schlüssel**, den Sie **PuTTYgen** erzeugt haben.


---

### 4.5.10 Deployment & Inbetriebnahme (systemd)


> Das bereits gebaute JAR (inkl. eingebundener `application.yml`) soll auf dem Server als **Linux-Dienst** laufen.  
> systemd startet den Dienst beim Booten, lädt die Variablen aus der `.env` und überwacht den Prozess.

---

#### 4.5.10.1 Dateien in Arbeitsverzeichnis kopieren

```bash
sudo cp /pfad/zu/Kite2Server.jar /opt/kite2server/
# (optional, falls nicht bereits vorhanden)
sudo cp /pfad/zu/application.yml /opt/kite2server/
sudo chown -R kite:kite /opt/kite2server
```

**Was wird hier gemacht – und warum?**

1. **JAR nach `/root` kopieren**

   ```bash
   sudo cp /pfad/zu/Kite2Server.jar /opt/kite2server/
   ```

    - `cp` = „copy“ – kopiert eine Datei.
    - Syntax: `cp QUELLE ZIEL`
        - **Quelle**: `/pfad/zu/Kite2Server.jar`  
          → Das ist das Build-Artefakt von Ihrem Entwicklungsrechner oder Build-System.
        - **Ziel**: `/opt/kite2server/`  
          → Das Verzeichnis, in dem das JAR auf dem Server liegen soll.

   Ergebnis:  
   Die Datei `Kite2Server.jar` liegt **auf dem Server** unter `/opt/kite2server/Kite2Server.jar`.

2. **(Optional) externe `application.yml` nach `/opt/kite2server` kopieren**

   ```bash
   sudo cp /pfad/zu/application.yml /opt/kite2server/
   ```

   **Wichtiges Detail zur Konfiguration:**

    - Die `application.yml` liegt bereits im JAR (aus `src/main/resources`), d. h. Spring Boot hat **immer** eine Konfiguration.
    - Wenn Sie **zusätzlich** eine `application.yml` **neben dem JAR** (also im selben Verzeichnis) ablegen, hat diese **höhere Priorität** als die im JAR eingebundene.
    - Sie können damit:
        - Standardwerte im JAR behalten,
        - aber produktive Einstellungen in einer **externen** Datei überschreiben.

   In diesem Schritt wird genau die Grundlage dafür gelegt:  
   Wenn `WorkingDirectory=/root` ist und `ExecStart=... -jar Kite2Server.jar`, dann liest Spring Boot die `application.yml` aus `/root` **zusätzlich** zur im JAR eingebauten – und bevorzugt die externe.

   > **Hinweis zur `.env`:**
   > - Die `.env` selbst wird **nicht vom JAR gelesen**, sondern vom **systemd-Service** (siehe unten).
   > - Spring Boot bekommt die Werte, weil systemd die Variablen ins **Umgebungs-Environment** des Java-Prozesses legt.  
       → In Ihrer (internen oder externen) `application.yml` müssen Sie dafür Platzhalter wie `${VARIABLENNAME:default}` verwenden.  
       → Spring Boot liest dann ENV-Werte, die systemd gesetzt hat.

3. **Besitzrechte auf `/root` anpassen**

   ```bash
   sudo chown -R kite:kite /root
   ```

    - `chown` = „change owner“ – ändert Besitzer\*in und Gruppe.
    - Syntax: `chown [OPTIONEN] BENUTZER:GRUPPE PFAD`
    - `-R` = „rekursiv“ – alle Unterordner und Dateien unter `/root` werden mit geändert.
    - `kite:kite`:
        - neue\*r **Besitzer\*in**: Benutzer\*in `kite`
        - neue **Gruppe**: `kite`
    - `/root` = Zielpfad.

   Hintergrund:

    - Der systemd-Dienst wird als Benutzer\*in `kite` ausgeführt (`User=kite`).
    - Wenn das JAR unter `/root` liegt, braucht Benutzer\*in `kite` dort **Leserechte**, sonst kann die Datei nicht gestartet werden.
    - Mit `chown -R kite:kite /root` wird sichergestellt, dass `kite` auf alle Dateien in `/root` zugreifen darf.

> **Hinweis:**  
> In vielen Umgebungen ist `/root` nur für `root` gedacht.  
> Sauberer (aber dann mit angepasster Dokumentation) wäre, ein eigenes Verzeichnis (z. B. `/opt/kite2server`) zu verwenden und dort nur die notwendigen Dateien `kite` zu übergeben.  
> Für die hier gezeigte Variante ist wichtig:
> - Entweder `WorkingDirectory=/root` und `ExecStart=... -jar Kite2Server.jar`,
> - oder es wird im `ExecStart` der **absoluten Pfad** `/opt/kite2server/Kite2Server.jar` angegeben (siehe nächster Abschnitt).

---

#### 4.5.10.2 systemd-Service anlegen: `/etc/systemd/system/kite2server.service`

```bash
sudo nano /etc/systemd/system/kite2server.service
```

```ini
[Unit]
Description=Kite2Server Backend
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
User=kite
WorkingDirectory=/opt/kite2server
EnvironmentFile=/opt/kite2server/kite2server.env
ExecStart=/usr/bin/java -jar Kite2Server.jar
SuccessExitStatus=143
Restart=on-failure
RestartSec=5s
# (Optional) Härtung:
NoNewPrivileges=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
```

**Allgemeine Idee:**

- Eine Datei unter `/etc/systemd/system/` beschreibt, **wie** Ihr Dienst gestartet wird:
    - als welche\*r Benutzer\*in,
    - in welchem Verzeichnis,
    - mit welchem Kommando,
    - mit welchen Umgebungsvariablen.

- systemd liest:
    - die `.service`-Datei,
    - startet später den Java-Prozess mit allen definierten Parametern,
    - sorgt für automatischen Neustart bei Fehlern.

---

##### [Unit] – Metadaten & Abhängigkeiten

```ini
[Unit]
Description=Kite2Server Backend
After=network-online.target postgresql.service
Wants=network-online.target
```

- `Description`
    - Freitext-Beschreibung, die z. B. bei `systemctl status` angezeigt wird.

- `After=network-online.target postgresql.service`
    - Dieser Dienst soll **erst nach** der Netzwerkkonfiguration (`network-online.target`) und dem PostgreSQL-Dienst starten.
    - Es steuert die **Startreihenfolge**:
        - Spring Boot versucht nicht schon zu starten, bevor Netzwerk + Datenbank bereit sind.

- `Wants=network-online.target`
    - systemd soll versuchen, `network-online.target` mit zu starten, wenn `kite2server` gestartet wird.
    - „Wants“ ist eine „lose“ Abhängigkeit (Fehlschlag ist nicht fatal), im Gegensatz zu „Requires“.

---

##### [Service] – Wie der Java-Prozess gestartet wird

```ini
[Service]
User=kite
WorkingDirectory=/opt/kite2server
EnvironmentFile=/opt/kite2server/kite2server.env
ExecStart=/usr/bin/java -jar Kite2Server.jar
SuccessExitStatus=143
Restart=on-failure
RestartSec=5s
NoNewPrivileges=true
ProtectSystem=full
ProtectHome=true
```

**User**

```ini
User=kite
```

- Der Dienst läuft nicht als `root`, sondern als Benutzer\*in `kite`.
- Sicherheitsvorteil: Ein Fehler in der Anwendung gefährdet nicht das ganze System, weil der Prozess nur die Rechte von `kite` hat.

**WorkingDirectory**

```ini
WorkingDirectory=/opt/kite2server
```

- Das ist das Verzeichnis, in dem der Java-Prozess gestartet wird.
- Wichtig: **Alle relativen Pfade** in `ExecStart` beziehen sich auf dieses Verzeichnis.
- Beispiel:
    - `ExecStart=/usr/bin/java -jar Kite2Server.jar`
    - Wenn `WorkingDirectory=/opt/kite2server` gesetzt ist, erwartet systemd das JAR unter `/opt/kite2server/Kite2Server.jar`.

**WICHTIG im Zusammenhang mit `/opt/kite2server/`:**

- Wenn das JAR unter `/opt/kite2server/` liegt (wie in 4.4.10.1 kopiert), muss entweder:
    - `WorkingDirectory=/opt/kite2server` gesetzt werden  
      → dann reicht `ExecStart=/usr/bin/java -jar Kite2Server.jar`
    - **oder** der Pfad in `ExecStart` angepasst werden:

      ```ini
      ExecStart=/usr/bin/java -jar /opt/kite2server/Kite2Server.jar
      ```

- Entscheidend ist:
    - Entweder „WorkingDirectory = Ordner des JAR“ **und** „JAR ohne Pfad“,
    - oder „WorkingDirectory egal“ **und** „JAR mit absolutem Pfad“.

**EnvironmentFile – Verbindung zur `.env`**

```ini
EnvironmentFile=/opt/kite2server/kite2server.env
```

- systemd liest diese Datei ein **bevor** `ExecStart` ausgeführt wird.
- Die Datei muss simple `KEY=VALUE`-Zeilen enthalten (keine Anführungszeichen, keine Leerzeichen um `=`).
- Jede Zeile wird zur **Umgebungsvariable** des später gestarteten Prozesses (Java-App).

**Wie kommt das bei Spring Boot an?**

1. Die Variablen aus der `.env` (z. B. `SPRING_DATASOURCE_URL`, `OPENAI_API_KEY`) werden von systemd als Environment gesetzt.
2. Die Java-Anwendung startet mit genau diesen Environment-Variablen.
3. Spring Boot hat einen Property-Resolver, der:
    - zuerst Umgebungsvariablen,
    - dann `application.yml` / `application.properties`
      auswertet.
4. In Ihrer `application.yml` (im JAR oder extern) verwenden Sie Platzhalter wie:

   ```yaml
   spring:
     datasource:
       url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/kite}
   ```

    - Spring Boot liest Konfigurationswerte im Rahmen der Externalized Configuration unter anderem aus **Umgebungsvariablen** und mappt SPRING_DATASOURCE_URL automatisch auf spring.datasource.url.
    - Wenn die Variable gesetzt ist (über die `.env`), wird dieser Wert genommen.
    - Ist sie nicht gesetzt, wird der Default nach dem Doppelpunkt (`jdbc:…`) verwendet.

**Wichtig:**  
Ob `application.yml` im JAR eingebunden ist oder zusätzlich als Datei daneben liegt, ändert nichts daran, wie die Platzhalter `${VAR:default}` funktionieren – sie beziehen sich immer auf Umgebungsvariablen, die z. B. durch `EnvironmentFile=` bereitgestellt werden.

Sie müssen also **nur** sicherstellen:

- `.env`-Datei existiert,
- `EnvironmentFile=…` verweist auf den richtigen Pfad,
- Ihre `application.yml` (im JAR) enthält Platzhalter mit `${ENV_NAME:default}`.

**ExecStart**

```ini
ExecStart=/usr/bin/java -jar Kite2Server.jar
```

- systemd startet diesen Befehl, wenn der Dienst aktiviert wird.
- Bestandteile:
    - `/usr/bin/java`: Pfad zur Java-Binary.
        - Wenn `java` im PATH liegt, können Sie theoretisch auch nur `java` schreiben, der absolute Pfad ist aber robuster.
    - `-jar`: sagt der JVM, dass eine ausführbare JAR-Datei gestartet werden soll.
    - `Kite2Server.jar`: Name des JARs; wird vom `WorkingDirectory` abhängig aufgelöst.

**Erinnerung:**  
Wenn Ihr JAR unter `/root` liegt, muss die Kombination passen:

- Variante A:

  ```ini
  WorkingDirectory=/root
  ExecStart=/usr/bin/java -jar Kite2Server.jar
  ```

- oder Variante B:

  ```ini
  WorkingDirectory=/irgendeinpfad
  ExecStart=/usr/bin/java -jar /opt/kite2server/Kite2Server.jar
  ```

**Restart-Logik**

```ini
SuccessExitStatus=143
Restart=on-failure
RestartSec=5s
```

- `SuccessExitStatus=143`
    - Normalerweise interpretiert systemd einen Exit-Code ≠ 0 als Fehler.
    - Viele Spring-Boot-Apps beenden sich beim „sauberen“ Stop per `SIGTERM` mit Code `143`.
    - Mit dieser Zeile wird `143` als **„erfolgreich beendet“** gewertet.

- `Restart=on-failure`
    - Wenn der Prozess mit einem Fehlercode endet, wird er automatisch neu gestartet.
    - Normale, saubere Stops (Exit 0 oder 143) führen **nicht** zu einem Neustart.

- `RestartSec=5s`
    - systemd wartet 5 Sekunden, bevor es den Dienst nach einem Fehler neu startet.
    - Verhindert Neustart-Schleifen im Millisekundentakt, falls etwas „dauerhaft kaputt“ ist.

**Optionale Härtung**

```ini
NoNewPrivileges=true
ProtectSystem=full
ProtectHome=true
```

- `NoNewPrivileges=true`
    - Der Prozess und alle Kindprozesse können keine zusätzlichen Privilegien mehr erlangen (z. B. via `setuid`).
    - Erhöht die Sicherheit, falls in der Anwendung eine Schwachstelle existiert.

- `ProtectSystem=full`
    - Verhindert Schreibzugriffe des Dienstes auf große Teile des Dateisystems.
    - Schreibzugriff bleibt nur auf explizit beschreibbare Pfade (z. B. `/var/log`, `WorkingDirectory`) möglich.

- `ProtectHome=true`
    - Verhindert (oder schränkt) Zugriffe auf Home-Verzeichnisse anderer Benutzer\*innen ein.
    - Schutz, damit ein kompromittierter Dienst nicht einfach in andere Home-Verzeichnisse schaut.

---

##### [Install] – Wie der Dienst in den Boot-Prozess eingebunden wird

```ini
[Install]
WantedBy=multi-user.target
```

- Sagt systemd:  
  „Wenn das System in den **multi-user**-Modus hochfährt, soll dieser Dienst mitgestartet werden.“
- Wird in Kombination mit `systemctl enable` verwendet.

---

#### Dienst aktivieren & starten

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kite2server.service
```

**Erklärung:**

- `sudo systemctl daemon-reload`
    - systemd liest seine Konfigurationsdateien standardmäßig nur beim Booten.
    - Wenn Sie eine neue `.service`-Datei erstellen oder eine bestehende geändert haben, müssen Sie mit `daemon-reload` den Konfigurationscache aktualisieren.
    - Ohne diesen Schritt erkennt systemd Ihre Änderungen nicht.

- `sudo systemctl enable --now kite2server.service`
    - `enable`:
        - legt interne Verknüpfungen an, damit `kite2server.service` beim Booten automatisch gestartet wird (gemäß `WantedBy`).
    - `--now`:
        - startet den Dienst **sofort**, ohne auf den nächsten Reboot zu warten.
    - Zusammengenommen:
        - Dienst wird jetzt gestartet
        - und auch beim nächsten Systemstart automatisch mit hochgefahren.

---

#### Logs prüfen

```bash
journalctl -u kite2server.service -f
```

**Was macht dieser Befehl?**

- `journalctl`
    - Werkzeug, um die systemd-Logs („Journal“) anzusehen.

- `-u kite2server.service`
    - Filtert alle Logeinträge auf die Einheit (`Unit`) `kite2server.service`.
    - Sie sehen nur Nachrichten, die von Ihrem Dienst (oder systemd für diesen Dienst) kommen.

- `-f`
    - „follow“ – ähnelt `tail -f`.
    - Neue Logzeilen werden fortlaufend angezeigt, solange der Befehl läuft.

**Wofür ist das nützlich?**

- Direkt nach dem Starten des Dienstes können Sie:
    - prüfen, ob der Dienst erfolgreich hochfährt,
    - Fehler bei DB-Verbindung, Konfiguration oder fehlenden Umgebungsvariablen sehen.
- Speziell für `.env`-Themen:
    - Wenn eine erwartete Umgebungsvariable nicht gesetzt ist, meldet Spring Boot oft beim Start Konfigurationsfehler.
    - Diese Meldungen tauchen hier im Log auf.


---

### 4.5.11 Laufzeitprüfung & Endpunkte

- Standardport (Beispiel): `8080` → `http://SERVER:8080/`
- API-Endpunkt (aus **Readme**): `POST /ai` mit **JSON**-Feld `prompt`
- Health-Check (falls vorhanden, alternativ eigener **Endpoint**): z. B. `/actuator/health`

---

### 4.5.12 Wartung & Betrieb

- **Konfiguration anpassen**: Variablen in `/opt/kite2server/kite2server.env` oder `application.yml` ändern →

  ```bash
  sudo systemctl restart kite2server.service
  ```
- **Update**: neue JAR nach `/opt/kite2server/` kopieren → **Service** neu starten.
- **Logs**: `journalctl -u kite2server.service -f`
- **Backup**: **DB**-Backups via `pg_dump` und sichere Ablage von `*.env`/`application.yml`.

---

### 4.5.13 Anhang: Schnelle Kurzanleitung

1. **Build lokal/Server**

   ```bash
   ./mvnw clean package -DskipTests
   ```

   → `target/Kite2Server.jar`
2. **Zielverzeichnis & Konfiguration**

   ```bash
   sudo mkdir -p /opt/kite2server
   sudo cp target/Kite2Server.jar /opt/kite2server/
   sudo cp src/main/resources/application.yml /opt/kite2server/   # optional
   sudo nano /opt/kite2server/kite2server.env                     # Variablen setzen
   ```
3. **SSH-Key einrichten (empfohlen)**
    - **PuTTYgen** verwenden (siehe [4.4.9 SSH-Zugriff & Dateiverwaltung: PuTTY & FileZilla](#449-ssh-zugriff--dateiverwaltung-putty--filezilla)) und **Public Key** in `~/.ssh/authorized_keys` hinterlegen.
4. **systemd-Service** anlegen (siehe oben) → aktivieren/starten:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now kite2server.service
   ```
5. **Logs verfolgen**

   ```bash
   journalctl -u kite2server.service -f
   ```

---

### 4.5.14 Platzhalter & Hinweise

- **Ersetzen Sie** alle **Platzhalter** (`GEHEIMES_PASSWORT`, `sk-...`, Hostnamen, Ports) durch die realen Werte.
- **Hosten Sie** die DB **lokal** oder **extern**; **passen Sie** die `SPRING_DATASOURCE_URL` entsprechend an.
- Für produktive Umgebungen sind **Reverse Proxy (TLS)**, **Secrets-Management**, **Log**-Rotation, **Monitoring (Prometheus/Grafana)**, **DB**-Backups einzuplanen.

---

## 4.6 An eine LLM-API anbinden (Beispiel: OpenAI ChatGPT)

### 4.6.1 API-Schlüssel erstellen

1. **Legen** Sie einen **Account** bei [OpenAI](https://platform.openai.com/) an.
2. **Gehen** Sie in Ihrem **Account** auf den Bereich **API Keys**:\
   https://platform.openai.com/api-keys
3. **Klicken** Sie auf **„Create new secret key“** und **kopieren** Sie den angezeigten Schlüssel an einen sicheren Ort.
    - Der Schlüssel wird **nur einmal** angezeigt.
    - Jede Person, die Zugriff auf diesen Schlüssel hat, kann in Ihrem Namen API-Anfragen senden – diese sind in der Regel kostenpflichtig.

---

### 4.6.2 API-Schlüssel sicher im Backend einbinden

Der **API-Key** darf **niemals direkt im Client** (z. B. **Browser** oder **Unity**-Code) stehen, da er dort leicht ausgelesen und missbraucht werden könnte. Stattdessen sollte er über ein **Backend** auf einem sicheren **Server** genutzt werden.

#### Schritt 1: .env-Datei anlegen

**Erstellen Sie** im Projektverzeichnis eine `.env`-Datei, um den Schlüssel und weitere Parameter zentral und sicher zu speichern:

```bash
cd /pfad/zu/Ihrem/projekt
touch .env
nano .env
```

Inhalt der `.env`-Datei:

```bash
OPENAI_API_KEY=[Ihr API-Key ohne die eckigen Klammern]
OPENAI_MODEL=gpt-4o
OPENAI_TEMPERATURE=0.5
OPENAI_MAX_TOKENS=2000
```

_(Ersetzen Sie `Ihr_api_key` durch den zuvor generierten Schlüssel)_

---

#### Schritt 2: .gitignore anpassen

Wenn Sie ein **Versionsverwaltungssystem** wie **Git** (z. B. über **GitHub** oder **GitLab**) nutzen, muss die `.env`-Datei unbedingt in der `.gitignore` stehen. So verhindern Sie, dass Ihr **API-Key** versehentlich im **Repository** veröffentlicht wird:

```bash
# .gitignore
.env
```

---

### 4.6.3 Backend neu deployen

Für die vollständige Anleitung zur Konfiguration eines Linux-Servers für das Hosting des Backends sowie zur Anpassung der Unity-App und des Spring-Boot-Backends (siehe [4.4.5 Linux-Server vorbereiten](#445-linux-server-vorbereiten-spring-boot--postgresql))

---

#### Schritt 1: Backend neu bauen

> Beispiel-IDE: _IntelliJ IDEA (JetBrains)_ \
> Alternativ sind auch andere **IDEs** mit **Maven**-Unterstützung möglich.

1. **Öffnen Sie** in **IntelliJ** das **Maven-Fenster** (**Symbol „m“** in der rechten **Toolbar**).
2. **Klappen Sie** folgende Struktur auf:

   ```nginx
   Kite2Server > Lifecycle
   ```
3. **Führen Sie** nacheinander folgende Schritte aus:
    - **clean**
    - **install**
4. Nach Abschluss befindet sich im Ordner

   ```
   target/
   ```

   eine neue Datei:

   ```
   Kite2Server.jar
   ```

> Falls der Ordner `target` noch nicht existiert, wird er automatisch erstellt.

---

#### Schritt 2: Verbindung mit dem Linux-Server herstellen

Für den Zugriff und Dateitransfer werden folgende Programme empfohlen:

| Zweck | Tool | Beschreibung |
|-------|------|--------------|
| SSH-Verbindung | **PuTTY** | Zugriff auf den Server via Konsole |
| Dateiübertragung | **FileZilla** | Hoch- und Herunterladen von Dateien |

Siehe hierzu [4.4.9 SSH-Zugriff & Dateiverwaltung: PuTTY & FileZilla](#449-ssh-zugriff-dateiverwaltung-putty-filezilla).

---

#### Schritt 3: Bestehendes Backend ersetzen

1. **Navigieren Sie** auf dem **Server** zum Speicherort der aktuellen `Kite2Server.jar` (standardmäßig unter `/opt/kite2server/`).
2. **Löschen Sie** die bestehende Datei:

   ```bash
   rm Kite2Server.jar
   ```
3. **Laden Sie** über **FileZilla** Ihre neu erstellte `Kite2Server.jar` an denselben Speicherort hoch.

> Der Pfad kann abweichen, solange die **Systemkonfiguration** entsprechend angepasst ist.

---

#### Schritt 4: Backend neu starten

1. **Finden Sie** den aktuell laufenden Prozess:

   ```bash
   pgrep -f Kite2Server
   ```

   Beispielausgabe:

   ```
   2036154
   ```
2. **Beenden Sie** diesen Prozess:

   ```bash
   kill [Prozessnummer]
   ```
3. Sollte das **Backend** nicht automatisch neu starten, **führen Sie** im Ordner der **.jar**-Datei folgenden Befehl aus:

   ```bash
   nohup java -jar Kite2Server.jar > logs.txt 2>&1 &
   ```

**Erklärung:**

- `nohup` → führt den Prozess unabhängig von der **SSH-Session** aus
- `> logs.txt` → schreibt **Log**-Ausgaben in die Datei _logs.txt_
- `2>&1 &` → leitet **Fehlerausgaben** um und startet im **Hintergrund**

---

## 4.7 Deployment der KITE-Webanwendung

Dieses Kapitel beschreibt den vollständigen Ablauf, um die **KITE-Webanwendung** (WebGL-Build aus Unity) **online bereitzustellen**.

Die Anwendung wird über ein **Versionsverwaltungssystem mit automatischer Bereitstellung (CI/CD)** veröffentlicht.

> **Was ist CI/CD?**\
> Es ist ein **automatisierter Prozess** (Continuous Integration / Continuous Delivery). Statt die Dateien manuell per FTP hochzuladen, senden Sie die Änderungen an das Versionsverwaltungssystem (z. B. per `git push`). Das CI/CD-System übernimmt dann selbstständig das Bauen und Veröffentlichen auf dem Ziel-Host. Dadurch kann das Team Änderungen schnell und reproduzierbar deployen, ohne manuelle Uploads.

> **Ziel:** Nach Abschluss dieses Prozesses ist die aktuelle Version der KITE-Webanwendung unter einer öffentlich zugänglichen URL erreichbar.

---

### 4.7.1 Voraussetzungen

Bevor Sie mit dem Deployment beginnen, sollten folgende Punkte erfüllt sein:

* Das **Deployment-Repository** ist lokal vorhanden (siehe [A.1 Repository klonen](#a1-repository-klonen)).
* Eine funktionsfähige **CI/CD-Pipeline** ist eingerichtet (z. B. für Ihren Hosting-Service wie Pages, Netlify, etc.).
* Die **Unity-Projektdateien** wurden erfolgreich gebaut (WebGL-Build).
* Sie verfügen über die notwendigen **Schreibrechte** im Repository.

> **Hinweis:**\
> Falls noch keine Pipeline vorhanden ist siehe [4.6.6 Deployment-Pipeline anlegen](#466-deployment-pipeline-anlegen-falls-nicht-vorhanden).

---

### 4.7.2 Ziel-Repository und Branch auswählen

Das Deployment erfolgt aus einem **eigenen Repository**, das die Webbuilds enthält. Wechseln Sie im Terminal in das Repository und wählen Sie den Ziel-Branch aus:

```bash
git checkout <branch_name>
```

Vor jedem Deployment sollten Sie sicherstellen, dass Sie auf dem aktuellen Stand sind:

```
git pull
```

> **Tipp:**\
> Nutzen Sie für Tests und Zwischenstände eigene Branches (z. B. `develop`), um das Live-System (`main`) stabil zu halten.

---

### 4.7.3 Unity-Projekt vorbereiten und Build erstellen

Der Build erzeugt die Dateien, die später im Browser ausgeführt werden.

Stellen Sie sicher, dass Ihr Projekt korrekt konfiguriert ist.

#### 4.7.3.1 Projektkonfiguration

- **Unity-Version**: `6000.2.7f2`
- **Target Platform**: **WebGL**

1. Öffnen Sie das Projekt in Unity.
2. Navigieren Sie zu `File` → `Build Profiles`.
3. Überprüfen Sie die Versionsnummer und passen Sie sie ggf. an: `MAJOR.MINOR.PATCH` (z. B. `1.3.0` → `1.3.1`). Achten Sie darauf, dass die Version konsistent zu vorherigen Releases ist.
4. Wählen Sie als Build-Ziel „WebGL“.
5. Starten Sie den Build mit **Build** oder **Build and Run**.

   > **Hinweis zum Build-Befehl:**
   > * **Build:** Erstellt die WebGL-Dateien im Zielordner und schließt den Vorgang ab. **Empfohlen für das Deployment.**
   > * **Build and Run:** Erstellt die WebGL-Dateien **und öffnet das Ergebnis sofort im Standard-Webbrowser**. Nur für schnelle, lokale Funktionstests nützlich.
6. **Speicherort:** Wurzelverzeichnis des Deployment-Repositorys.

<img alt="BuildProfiles" src="https://github.com/user-attachments/assets/203b28e2-08b5-4a1c-b435-fd2876b71314" width=75%/>

Nach Abschluss finden Sie im Zielverzeichnis alle Build-Dateien, die online bereitgestellt werden.

> **Hinweis:** Die Option „Code Optimization“ in den Build-Einstellungen beeinflusst Ladezeit und Größe der Anwendung.

---

#### 4.7.3.2 Struktur des Deployment-Repositorys

Nach dem erfolgreichen Build sollten sich folgende Dateien im Deployment-Repository befinden:

<img alt="KiteWeb_Repo" src="https://github.com/user-attachments/assets/c9a5ea66-1c43-41b3-a6c1-25a4491d3982" width=25% />

| Datei / Ordner | Beschreibung |
|----------------|--------------|
| `index.html` | Einstiegspunkt der Webanwendung |
| `Build/` | Enthält die kompilierten WebGL-Dateien |
| `StreamingAssets/` | Optionale Ressourcen (z. B. Audio-Dateien, Textdaten). |
| `.github/workflows/pages.yml` | Definition der Pipeline für das automatische Deployment (z. B. `.gitlab-ci.yml`, `.github/workflows/...`, etc.). |

> Wenn eine dieser Dateien fehlt, prüfen Sie, ob Unity den Build in das richtige Verzeichnis exportiert hat.

---

### 4.7.4 Deployment durchführen

Sobald der Build erfolgreich erstellt wurde und alle Dateien im Repository liegen, kann das Deployment gestartet werden.

1. Fügen Sie alle neuen und geänderten Dateien hinzu:

```bash
git add .
```

2. Erstellen Sie einen Commit:

```bash
git commit -m "Deploy neue Version 1.3.1"
```

3. Pushen Sie die Änderungen:

```bash
git push
```

Damit wird die Pipeline ausgelöst, die automatisch das Hosting aktualisiert.

> Tipp: Verwenden Sie sprechende Commit-Nachrichten („Deploy Beta-Version für Testumgebung“).

---

### 4.7.5 Deployment-Pipeline prüfen

Nach dem Push startet automatisch die CI/CD-Pipeline.

Diese führt die Befehle aus, die in der Konfigurationsdatei (`pages.yml`) definiert sind.

#### Typische Branch-Struktur

| Branch | Zweck | Beispiel-URL (Pages-Dienst) |
|--------|-------|-----------------------------|
| `main` | Live-Version (öffentlich) | `/` |
| `develop` | Vorschau oder Testversion | `/develop/` |
| `standalone` | Isolierte Variante | `/standalone/` |

#### Beispiel CI/CD-Konfiguration (Auszug, auf Pages-Dienst adaptiert)

```yaml
name: Deploy Web App to GitHub Pages

on:
  push:
    branches:
      # Löst den Workflow bei Push auf allen relevanten Branches aus
      - main
      - develop
      - standalone
      - lab01
  workflow_dispatch:

# Erlaubt GitHub Actions, den gh-pages Branch zu erstellen/aktualisieren
permissions:
  contents: write 
  pages: write # Kann für die peaceiris Action optional sein, aber ist sicherer
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      # 1. Öffentliche Artefaktstruktur erstellen
      - name: Create Public Artifact Folder
        run: |
          rm -rf public && mkdir public
          cp index.html public/
          # Kopiert das gesamte Build-Verzeichnis
          cp -r Build public/
          # Kopiert optional StreamingAssets (falls vorhanden)
          cp -r StreamingAssets public/StreamingAssets || true

      # 2. Bestimmen des Ziel-Unterordners
      - name: Determine Branch Subpath
        id: subpath
        run: |
          BRANCH_NAME="${{ github.ref_name }}"
          # Wenn der Branch nicht 'main' ist, setzen wir den Unterordner-Pfad
          if [[ "$BRANCH_NAME" != "main" ]]; then
            echo "SUB_PATH=$BRANCH_NAME" >> $GITHUB_ENV
          else
            echo "SUB_PATH=" >> $GITHUB_ENV
          fi
          
      # 3. Deployment in den gh-pages Branch (Peaceiris Action)
      # Diese Action pusht den Inhalt von 'public' in den 'gh-pages' Branch
      - name: Deploy to GitHub Pages (Peaceiris)
        uses: peaceiris/actions-gh-pages@v3
        with:
          # TOKEN ist notwendig, um in den gh-pages Branch zu pushen
          github_token: ${{ secrets.GITHUB_TOKEN }}
          # Der Ordner, den wir hochladen wollen (der generierte 'public' Ordner)
          publish_dir: ./public
          # Der Ziel-Branch von GitHub Pages (muss gh-pages sein)
          publish_branch: gh-pages
          # Das Zielverzeichnis INNERHALB des gh-pages Branches 
          # (z. B. /develop für Previews)
          destination_dir: ${{ env.SUB_PATH }}
```

#### Kurzerklärung des GitHub Actions Workflow

Dieses YAML-Skript definiert den **automatisierten Bereitstellungs-Workflow (CI/CD)** der Webanwendung auf GitHub Pages.

**Funktionsweise:**

1.  **Trigger:** Der Workflow startet automatisch bei jedem `git push` auf den Branches `main`, `develop`, `standalone` und `lab01`.
2.  **Artefakt-Erstellung (Schritt 1):** Die Befehle unter `# 1. Create Public Artifact Folder` kopieren die notwendigen WebGL-Build-Dateien (`index.html`, `Build/`, `StreamingAssets/`) in einen temporären Ordner namens `public/`.
3.  **Pfadbestimmung (Schritt 2):** Es wird geprüft, auf welchem Branch der Push stattfand. Für `main` ist der Zielpfad leer (Root-URL). Für alle anderen Branches wird der Branch-Name (`develop`, `standalone` etc.) als **Unterordnerpfad** (`SUB_PATH`) festgelegt.
4.  **Deployment (Schritt 3):** Die `peaceiris/actions-gh-pages` Action verwendet den vorbereiteten `public/` Ordner und pusht dessen Inhalt:
    * In den speziellen Branch **`gh-pages`** des Repositorys.
    * In das **Zielverzeichnis** (`destination_dir`), das entweder das Hauptverzeichnis (für `main`) oder den spezifischen Unterordner (z. B. `/develop`) ist.

**Ziel:** Die Anwendung wird nach dem Push unter der jeweiligen URL aktualisiert.

> **Achtung:** Wenn die Anwendung nicht erreichbar ist, prüfen Sie:
>
> - ob der Ziel-Branch korrekt ist (z. B. `main`, nicht `master`).
> - ob `index.html` im vom Hosting-Service erwarteten Verzeichnis liegt (oft `public/` oder `docs/`).
> - ob die Pipeline-Logs Fehler enthalten.

---

### 4.7.6 Deployment-Pipeline anlegen (falls nicht vorhanden)

Falls Ihr Repository noch keine CI/CD-Konfigurationsdatei (z. B. `.gitlab-ci.yml`, `.github/workflows/...`) besitzt, müssen Sie diese manuell hinzufügen.

1. Erstellen Sie im Wurzelverzeichnis die passende Konfigurationsdatei (`pages.yml`).
2. Fügen Sie den für Ihren Hosting-Service benötigten Inhalt (siehe [4.6.5 Deployment-Pipeline prüfen](#465-deployment-pipeline-pr%C3%BCfen)) ein.
3. **Wichtiger Hinweis zur Branch-Struktur:**
    * Die Workflow-Datei (`.github/workflows/pages.yml`) **muss** in jedem Branch vorhanden sein, für den ein automatisches Deployment ausgelöst werden soll.
    * Wenn der Workflow nur auf `main` liegt, wird er bei einem Push auf `develop` nicht erkannt und nicht gestartet. Führen Sie ggf. einen Merge von `main` nach `develop` durch.
4. Committen und pushen Sie die Datei:

> ```bash
> git add .github/
> git commit -m "Add deployment pipeline"
> git push
> ```

**Ergebnis:** Nach dem erfolgreichen Pipeline-Lauf sollte Ihre Anwendung automatisch unter der Projekt-URL erreichbar sein.

---

### 4.7.7 Fehlerbehebung

| Problem | Mögliche Ursache | Lösung |
|---------|------------------|--------|
| Seite lädt nicht | Falscher Pfad in der CI-Konfiguration | Prüfen, ob das Zielverzeichnis (`public/` oder ähnlich) korrekt erzeugt wird. |
| „404 Not Found“ | Keine `index.html` im Zielverzeichnis | Überprüfen, ob Unity-Build richtig exportiert wurde. |
| Pipeline schlägt fehl | Schreibfehler in der Konfiguration oder fehlende Rechte | Syntax prüfen, Berechtigungen im Versionsverwaltungssystem verifizieren. |
| Alte Version wird angezeigt | Browser-Cache oder CI-Cache | Browser-Cache leeren oder den CI-Job neu starten. |

---

### 4.7.8 Ergebnis

Nach erfolgreicher Ausführung der Pipeline ist die aktuelle Version der KITE-Webanwendung online verfügbar.

* Die Anwendung kann über die Projekt-URL im Browser geöffnet werden.
* Änderungen in Unity können jederzeit durch einen neuen Build und Commit aktualisiert werden.
* Das Deployment erfolgt damit **vollautomatisch** – ohne manuelles Hochladen oder Serverzugriff.

> **Fazit:** Durch die CI/CD-basierte Bereitstellung ist der Veröffentlichungsprozess reproduzierbar, versionskontrolliert und effizient.

---

# 5 Entwickler\*innen-Dokumentation (Weiterentwicklung & Anpassung)

Dieses Kapitel richtet sich an Personen, die die laufende Anwendung betreiben, warten und aktualisieren (Systembetreuung/Administration).

## 5.1 Novel-Erstellung mit Twine

### 5.1.1 Zweck des Kapitels

Dieses Kapitel bietet eine systematische Anleitung zur Konzeption und Umsetzung interaktiver Novels mit der Open-Source-Software Twine. Der Fokus liegt auf der Entwicklung von Inhalten, die (potenzielle) Gründerinnen dabei unterstützen, einen reflektierten und resilienten Umgang mit diskriminierenden Erfahrungen im Gründungsprozess zu fördern. Ziel ist es, die Teilnehmenden zu befähigen, Diskriminierung als strukturelles Phänomen zu erkennen, eigene Handlungsspielräume zu identifizieren und Strategien zu entwickeln, um belastende Situationen konstruktiv zu bewältigen und das eigene Gründungshandeln selbstbestimmt fortzusetzen. Grundlage für die Inhalte bilden empirisch belegte Gender Biases, wie sie etwa im beigefügten Dokument zu geschlechtsspezifischen Verzerrungen im Gründungskontext dargestellt sind.

---

### 5.1.2 Technische Rahmenbedingungen

Twine ist ein Open-Source-Tool zur Erstellung interaktiver, nichtlinearer Geschichten. Es kann als Webanwendung über twinery.org oder als Desktop-Version für Windows, macOS und Linux genutzt werden. Für die Projektarbeit empfiehlt sich die Desktop-Version, da sie eine lokale Datenspeicherung erlaubt.

Beim Format fiel die Wahl auf Harlowe. Es ist das Standard-Storyformat für Twine 2 und bietet eine einfache Syntax für Text, Variablen und Bedingungen, ohne HTML-, JavaScript- oder CSS-Kenntnisse zu erfordern.

---

### 5.1.3 Didaktisch-inhaltliche Konzeption

Die interaktiven Novels dienen der Sensibilisierung für strukturelle Ungleichheiten im Gründungskontext und fördern die Reflexionsfähigkeit der (potenziellen) Gründerinnen im Umgang mit diskriminierenden Erfahrungen. Sie sollen dazu beitragen, Resilienz, Selbstwirksamkeit und diskriminierungskritisches Bewusstsein zu stärken. Zentral ist die Ausrichtung an den Lebensrealitäten von Gründerinnen, die im Gründungsprozess mit geschlechtsspezifischen Barrieren konfrontiert sind. Hierbei werden auch intersektionale Dimensionen berücksichtigt, etwa die Überschneidung von Geschlecht mit Faktoren wie Alter, Behinderung oder sexueller Orientierung. Die Geschichten sollen auf diese Weise unterschiedliche Perspektiven abbilden und die Komplexität realer Gründungserfahrungen sichtbar machen. Trotz des Bemühens, intersektional zu schreiben, war es nicht möglich alle Vielfaltsdimensionen abzudecken, da über die Spielenden außer der Annahme, dass sie weiblich sind, keine weiteren Informationen vorliegen.

Die narrative Struktur folgt dem Prinzip des interaktiven Storytellings. Die Handlung ist in einzelne Passagen gegliedert, zwischen denen die Nutzer\*innen durch eigene Entscheidungen navigieren. Diese Entscheidungen führen zu unterschiedlichen Pfaden und Enden, wodurch die Auswirkungen individueller und struktureller Faktoren erlebbar werden. Informationen werden nicht nur vermittelt, denn darüber hinaus werden über narrative Identifikation und Interaktivität Lernprozesse und Reflexion angeregt.

Die Characters – z. B. Eltern, Vermieter, Journalistin – sprechen mit festgelegten Aussagen, während ausschließlich die Spielenden Entscheidungsmöglichkeiten erhalten. Dadurch wird für sie erfahrbar, wie unterschiedlich Kommunikationsstrategien wirken und welche mögliche Konsequenzen sie im sozialen Kontext haben können.

---

### 5.1.4 Integration von Gender Biases in die Storyline

Die Integration von Gender Biases bildet den inhaltlichen Kern der Novels. Sie übersetzt empirisch belegte Verzerrungen in konkrete, erfahrbare Situationen. Dadurch werden strukturelle Ungleichheiten sowohl benannt als auch im Gründungskontext erlebbar gemacht. Dies geschieht z. B. durch unterschiedliche Reaktionen von Gesprächspartner\*innen, ungleiche Bewertung identischer Leistungen oder subtile Formen der Abwertung.

#### 5.1.4.1 Auswahl und Systematisierung der Biases

Geschlechtsbezogene Biases im Gründungskontext wurden definiert und in Kategorien gegliedert. Diese sind in der App im Bereich „Wissensteil“ dokumentiert (siehe auch [**Anhang A.14**](#a14-wissensbasis) für den vollständigen Inhalt).

Tabelle 1: Übersicht der Kategorien und Biases

<table>
<tr>
<th>Kategorie</th>
<th>Bias</th>
</tr>
<tr>
<td>Strukturelle wirtschaftliche Barrieren</td>
<td>

Finanzierungszugang

Gender Pay Gap

Unterbewertung weiblich geführter Unternehmen

Risk Aversion Bias

Bestätigungsverzerrung (Confirmation Bias)
</td>
</tr>
<tr>
<td>Gesellschaftliche Erwartungen & soziale Normen</td>
<td>

Tokenism

Bias in der Wahrnehmung von Führungsfähigkeiten

Benevolenter Sexismus

Alter- und Generationen-Biases

Stereotype gegenüber Frauen in nicht-traditionellen Branchen
</td>
</tr>
<tr>
<td>Wahrnehmung & Führungsrollen</td>
<td>

Heteronormativität

Maternal Bias

Erwartungshaltung bezüglich Familienplanung

Work-Life-Balance-Erwartungen

Geschlechtsspezifische Stereotype
</td>
</tr>
<tr>
<td>Psychologische Barrieren & kommunikative Hindernisse</td>
<td>

Tightrope Bias

Mikroaggressionen

Leistungsattributions-Bias

Unbewusste Bias in der Kommunikation
</td>
</tr>
</table>

#### 5.1.4.2 Narratives Design der Bias-Integration

Biases werden idealerweise nicht isoliert, sondern in Beziehung zueinander erzählt. Eine Szene kann mehrere Biases gleichzeitig ansprechen. So könnte z. B. eine Gründerin in einem Pitch sowohl mit Finanzierungszweifeln (Bias „Finanzierungszugang“) als auch mit abwertenden Kommentaren zu ihrem Auftreten („Tightrope Bias“) konfrontiert werden.

**Empfohlene narrative Prinzipien:**

* **Realismus:** Situationen sollen glaubwürdig und berufsnah sein.
* **Ambiguität:** Die Szenen sollen Interpretationsspielräume lassen. Dadurch wird Reflexion gefördert, statt moralische Eindeutigkeit herzustellen.
* **Konsequenz:** Entscheidungen müssen erkennbar Einfluss auf den weiteren Verlauf haben. Z. B. auf Beziehungsebene (Vertrauen, Konflikt), Chancen (Investition, Kooperation) oder Selbstwahrnehmung des Characters.
* **Verflechtung:** Bias-Erfahrungen sollten Teil einer übergeordneten Erzählung bleiben und nicht als isolierte Episoden erscheinen.

---

### 5.1.5 Schreibweise und sprachliche Gestaltung

**Diskriminierungssensible Sprache**

In der Entwicklung diskriminierungssensibler Novels ist es nicht nur entscheidend, _was_ erzählt wird, sondern _wie_ erzählt wird. Die Sprache soll Vielfalt sichtbar machen, Zuschreibungen vermeiden und unterschiedliche Lebensrealitäten abbilden.

**Geschlechtersensible und inklusive Formulierungen**

Die geschlechtersensible Sprache ist ein zentraler Bestandteil diskriminierungskritischer Gestaltung. In den Novels wird sie durch gendergerechte Formen umgesetzt, um alle Geschlechter anzusprechen und Identität nicht binär zu denken.

Genutzte Schreibweisen:

* **Partizipformen:** „Studierende“, „Lehrende“, „Mitarbeitende“
* **Gendersternchen:** „Kund\*innen“, „Investor\*innen“, „Mentor\*innen“
* **Neutrale Alternativen:** „Ansprechperson“, „Leitung“, „Kundschaft“

**Umgang mit stereotype Aussagen**

In den Novels äußern die Characters stereotype Aussagen als Teil des jeweiligen Bias. Wichtig ist, dass diese Aussagen erkennbar im Kontext der Novel problematisiert oder gebrochen werden. Das heißt, wenn das Gegenüber eine stereotype Aussage tätigt, muss den Spielenden die Möglichkeit gegeben werden, darauf zu reagieren. So werden diskriminierende Denkmuster nicht unkommentiert reproduziert, sondern analysierbar gemacht.

Beispiel, um mit stereotype Aussagen umzugehen, indem unterschiedliche Reaktionsmöglichkeiten angeboten werden:

> Vermieter: „Ja, das ist kein Problem. Die Vertragsgestaltung ist dann etwas komplexer. Vielleicht mögen Sie zur Abstimmung dann noch jemanden mitbringen, zum Beispiel Ihren Mann?“
>
> Antwort A: „Schön zu hören, dass das kein Problem darstellt. Für meine Kundschaft ist Barrierefreiheit nämlich ein wichtiger Punkt.“
>
> Antwort B: „Wieso sollte ich meinen Mann mitbringen?“
>
> Antwort C: „Vielen Dank für das Angebot. Für geschäftliche Entscheidungen bin ich eigenverantwortlich.“

---

### 5.1.6 Aufbau einer Novel

Eine Novel ist in klar abgegrenzte Passagen gegliedert, die die Handlung Schritt für Schritt vorantragen. Der Einstieg erfolgt über eine Startpassage, die den Kontext der jeweiligen Novel und die Rolle der Spielenden setzt.

<img width="242" height="174" alt="Startpassage" src="https://github.com/user-attachments/assets/c47cde7e-0f62-49e6-a495-c76880f22dfb" />

_Abbildung 1: Beispiel einer Startpassage in Twine_

Von dort führen Links in thematisch fokussierte Szenen.

> Am Beispiel der Novel „Büro anmieten“ sind dies etwa Szenen zu Mietkonditionen, Barrierefreiheit, Netzwerken oder zu Situationen, in denen geschlechtsspezifische Stereotype, Mikroaggressionen oder Alterszuschreibungen vorkommen.

Die Aussagen der Characters – z. B. Eltern, Vermieter, Journalistin – sind determiniert, sodass diese keine Antwortmöglichkeiten haben. Ausschließlich die Spielenden erhalten Auswahloptionen und steuern dadurch aktiv den Gesprächsverlauf.

Die Dialogstruktur folgt konsequent dem Muster „Aussage des Characters → Reaktion der Spielenden → Konsequenz“. Wiederkehrende Antwortstile (z. B. annehmend, strukturierend, ablehnend, unterhaltend) halten die Interaktionslogik konsistent, ohne Entscheidungen zu moralisieren. Jede Option öffnet eine folgerichtige nächste Passage, verschiebt Tonlage und Beziehungsebene und kann längerfristige Effekte auslösen, etwa verändertes Vertrauen, Irritation oder Eskalation. Sichtbar wird das in verschiedenen Endzuständen, die nicht als Belohnung oder Strafe zu lesen sind, sondern als verschiedene Resultate einer situativen Kommunikation unter asymmetrischen Bedingungen (z. B. Macht- oder Abhängigkeitsverhältnissen).

Biases sind in den Szenen kenntlich gemacht und erzählerisch gerahmt. Die Markierung erfolgt inhaltlich über die Szenentexte und formal über Tags beziehungsweise Hinweise wie „\>\>RelevanterBias:Mikroaggressionen\<\<“, etwa für Mikroaggressionen. Durch diese Kennzeichnung bleibt für Autor\*innen und Evaluierende nachvollziehbar, welches Muster gerade verhandelt wird. Wo stereotype Aussagen auftreten, werden sie nicht stehen gelassen, sondern durch mögliche Reaktionen für die Spielenden eingeordnet.

Technisch bleibt die Geschichte wartbar durch eine saubere Benennung der Passagen, thematische Bündelung und wiederkehrende Bausteine. Szenen, die denselben Bias in Variationen aufgreifen, sind zu Ketten verbunden, die unterschiedliche Eskalationsgrade abbilden, etwa von irritierender Bemerkung über Rechtfertigungsdruck bis zur offenen Abwertung. Entscheidungen leiten nicht nur sichtbar in die nächste Passage, sondern sammeln implizit Erfahrungsstände, die später im Verlauf aufgegriffen werden können, z. B. wenn Professionalität bezweifelt, Hilfe angeboten oder „Frauenpower“ als Kompliment gerahmt wird. So entsteht eine zusammenhängende Dramaturgie statt einer Ansammlung isolierter Episoden.

Die Novel zeigt Wege und Wirkungen, nicht das eine „richtige“ Verhalten. Auf dieser Basis lassen sich weitere Szenen modular ergänzen, Mehrfachdiskriminierungen abbilden oder alternative Schauplätze (Pitch, Mentoring, Kund\*innengespräch) andocken, ohne Brüche in Logik und Ton zu erzeugen.

> **Hinweis:**
> Achten Sie darauf, dass der **Titel der Novel maximal zwei Zeilen in der Kachel**, die in dem Novel-Auswahlraum zu sehen sind, füllen. Dadurch sind das „Lesezeichen“ rechts oben an der Kachel und der „Counter“ mittig unten in der Kachel weiterhin gut zu sehen. Das „Lesezeichen“ erscheint durch das Anklicken des „Merken“-Buttons. Der „Counter“ erscheint, wenn die jeweilige Novel durchgespielt wurde.

<img alt="Kachel" src="https://github.com/user-attachments/assets/47f54a05-648b-499d-9ccc-90e2df2fc2a6" width=45% />

---

### 5.1.7 Syntax-Dokumentation für Visual-Novel-Twee-Dateien

Diese Richtlinie beschreibt, wie eine Novel-Datei aufgebaut sein muss, damit der Validator sie als gültig akzeptiert. Im Fokus steht die korrekte Syntax und worauf beim Schreiben konkret zu achten ist.

Aufbau einer Passage, bestehend aus mehreren Events:

```
:: PassageName
[optionale Sound-Blöcke am Anfang]
[Textführendes-Keyword]
[Text]
[optional weitere Blöcke, getrennt durch Separatoren: >>--<<]
[Links und/oder End-Keyword]
```

Beispiel:

```
:: BeispielPassage
>>Sound|Paper<<
>>--<<
>>Character1|Neutral<<
Sprechen Sie am besten mit Ihrem Mann darüber, damit Sie auch wirklich alles überblicken.
>>--<<
>>Character2|Smiling<<
Ich denke auch, dass das eine gute Idee ist.
>>--<<
>>Bias|BenevolentSexism<<

[[Ich habe mir das bereits gründlich überlegt.->GründlichÜberlegt]]
[[Das ist eine gute Idee.->GuteIdee]]
```

#### 5.1.7.1 Grundaufbau der Twee-Datei einer Novel

- Die Novel liegt als eine Textdatei im Twee-Format vor.
- Sie besteht aus mehreren Passagen.
- Eine Passage beinhaltet mindestens ein Event.
- Jede Passage beginnt mit einem Header in der Form:

```
:: PassageName \[optionale Tags\] {optionale JSON-Metadaten}
```

Direkt unter dem Header folgen die Zeilen des Events. Events können Keywords, Separatoren, Links oder Text sein.

Es gibt zwei Pflichtpassagen:

1. `:: StoryTitle`
2. `:: StoryData`

Die Reihenfolge ist wichtig:

- `:: StoryTitle` steht im Dokument vor `:: StoryData`.

#### 5.1.7.2 StoryTitle und StoryData

**StoryTitle**

Es muss eine Passage mit exakt diesem Namen existieren:

```
:: StoryTitle
```

Unter `:: StoryTitle` muss mindestens eine nicht-leere Textzeile stehen.

Beispiel:

```
:: StoryTitle 
Ich bin der Titel der Novel
```

**StoryData**

Es muss eine Passage mit exakt diesem Namen existieren:

```
:: StoryData 
{
  "start": "Start"
}
```

Der Inhalt von `:: StoryData` ist ein JSON-Objekt (mindestens so weit, dass das Feld `"start"` gelesen werden kann).

Wichtige Anforderungen:

Im JSON steht ein Feld:

```
"start": "Start"
```

- Der dort angegebene Name muss als Passage im Dokument existieren.
- Diese Passage ist die Startpassage der Novel.

#### 5.1.7.3 Passage-Namen

Jede Passage hat einen eindeutigen Namen. Ein Name darf im gesamten Dokument nur einmal als Header vorkommen. Groß-/Kleinschreibung ist relevant, Links (siehe [5.1.7.4.3 Link-Events](#51743-link-events)) müssen denselben Namen referenzieren wie der Header.

Beispiele für Passage-Namen:

```
:: Start
:: Szene1
:: EntscheidungNachBegrüßung
```

#### 5.1.7.4 Events innerhalb einer Passage

Eine Passage besteht aus mindestens einem Event. Das können Keywords, Separatoren, Links oder Text sein.

##### 5.1.7.4.1 Keyword-Events

Form: `>>...<<` (doppelte Spitze-Klammern außen)

Beispiele:

- `>>Info<<`
- `>>Player<<`
- `>>Character1|Neutral<<`
- `>>Bias|ConfirmationBias<<`
- `>>Sound|[Paper]<<`
- `>>End<<`

##### 5.1.7.4.2 Separator-Event

Form: `>>--<<`

##### 5.1.7.4.3 Link-Events

Eine Link-Eventsverweist auf die nächste Passage und muss zwingend am Ende jeder Passage gesetzt werden, wenn die Novel hier nicht enden soll. Falls doch, muss `>>End<<` verwendet werden (siehe [5.1.7.7 Ende von Passagen](#5177-ende-von-passagen)).

Links können mit oder ohne einem Text angegeben werden. Ohne Text wird verwendet, wenn automatisch nach dieser Passage eine andere Passage getriggert werden soll. Mit Text wird verwendet, wenn der\*die Spieler\*in eine Entscheidung treffen soll. Dann werden mehrere Links nacheinander angegeben und der Text entspricht den Antwortmöglichkeiten.

Link-Events im Format:

* `[[PassageName]]`
* `[[Angezeigter Text->PassageName]]`

##### 5.1.7.4.4 Text-Events

Text-Events sind nicht-leere Zeilen, die kein Keyword, kein Separator, kein Link sind. Text-Events müssen immer auf ein Textführendes-Keyword (`>>Info<<`, `>>Player<<`, `>>CharacterN<<`) folgen und genau eine Zeile lang sein. Hier steht der eigentliche Erzähl-/Dialogtext.

Beispiel:

```
>>Character1|Neutral<<            (Keyword)
Willkommen! Hier ist die Szene.   (Text)
[[Weiter->NächstePassage]]        (Link)
```

#### 5.1.7.5 Erlaubte Keywords und ihre Parameter

Eine vollständige Liste aller verfügbaren Keywords, einschließlich Basis-Keywords, Sounds, Biases und Character-Aktionen, finden Sie unter [**A.5 Keywords**](#a5-keywords).

##### 5.1.7.5.1 Textführende-Keywords (Block-Start)

Diese Keywords stehen am Anfang von Dialog-/Infoblöcken:

`>>Info<<` Allgemeiner Erzähltext oder Beschreibung. Das Geschriebene wird in der App in mittigen Textboxen platziert.

`>>Player<<` Text, der aus Sicht der spielenden Person gesprochen wird. Das Geschriebene wird in der App in rechts ausgerichteten Textboxen platziert.

`>>CharacterN|Expression<<` Gesichtsausdruck des Character N. Je nach eingefügter Expression, verändert sich der Gesichtsausdruck von Character N. Das Geschriebene wird in der App in links ausgerichteten Textboxen platziert.

* `N` = beliebige positive Ganzzahl (1,2,3, …) abhängig davon, wie viele Gesprächsgegenüber es geben soll.
* `Expression` = Gesichtsausdruck aus `FacialExpressions.txt`
* Syntax: `CharacterN|Expression` (Pipe ist Pflicht)

Beispiele:

- `>>Character1|Neutral<<`
- `>>Character2|Angry<<`

##### 5.1.7.5.2 Effekt-Keywords

**Bias-Keyword**

Ein Bias-Keyword wird verwendet, um einen Bias in einer Passage zu markieren, was später für die Auswertung und den gespeicherten Dialog wichtig ist.

- `>>Bias|BiasName<<`
- `BiasName` muss in `Biases.txt` stehen

Beispiel:

```
>>Bias|ConfirmationBias<<
```

**Sound-Keyword**

Ein Sound-Keyword spielt einen vordefinierten Sound ab.

- `>>Sound|SoundName<<`
- `SoundName` muss in `Sounds.txt` stehen.

Beispiel:

```
>>Sound|WaterPouring<<
```

##### 5.1.7.5.3 End-Keyword

`>>End<<` markiert das Ende eines Novelpfades.Nach dieser Zeile darf kein weiterer Inhalt (Text, Link, weiteres Keyword) mehr stehen.

#### 5.1.7.6 Aufbau einer Passage

**Beginn einer Passage**

Für jede Passage (außer `:: StoryTitle` und `:: StoryData`) gilt:

Eine Passage darf mit einem oder mehreren Sound-Keyword beginnen:

```
>>Sound|Paper<<
>>--<<
(dann geht es weiter)
```

Danach muss als erste sinnvolle Zeile (d. h. nach ggf. leeren Zeilen) ein gültiges Textführendes-Keyword stehen:

`>>Info<<` oder `>>Player<<` oder `>>CharacterN|Expression<<` oder `>>End<<` (Passage, welche sofort endet)

Empfehlung:

- Für Einstiegs-/Erklärpassagen: mit `>>Info<<` beginnen.
- Für Dialogpassagen: mit `>>Character1|…<<` beginnen.
- Für die Startpassage: klar erkennbaren Einstieg wählen, z. B.:

```
:: Start
>>Info<<
Dies ist der Kontext der Novel.
```

**Text nach Textführenden-Keywords**

Für `>>Info<<`, `>>Player<<` und `>>CharacterN|Expression<<` gilt:

Die erste nicht-leere Zeile unter diesem Keyword muss Text sein.

Wenn direkt nach dem Keyword ein Separator oder Link folgen soll, muss zuerst mindestens eine Textzeile eingefügt werden.

**Separatoren**

Der Separator `>>--<<` wird genutzt, um mehrere Keywords in einer Passage zu nutzen.

So kann innerhalb einer Passage von einer Textzeile zum nächsten gewechselt werden.

Mehrere Characters sprechen in einer Passage:

```
>>Character1|Neutral<<
Text von Character 1 …

>>--<<
>>Character2|Neutral<<
Text von Character 2 …
```

Ein Character ändert in einer Passage den Gesichtsausdruck:

```
>>Character1|Neutral<<
Text von Character 1 …

>>--<<
>>Character1|Amazed<<
Text von Character 2 …
```

Mehrere unterschiedliche Keyword-Arten in einer Passage:

```
>>Sound|Paper<<

>>--<<
>>Character1|Neutral<<
Text von Character 1 …

>>--<<
>>Bias|TightropeBias<<
>>--<<
>>Bias|BenevolentSexism<<
```

**Wichtige Regeln:**

Zwischen Separator und Keyword darf kein anderer Inhalt sein (nur Leerzeilen, bzw. der Text eines Textführenden-Keywords).

**Links in der Passage**

Generelles Muster:

Links stehen immer am Ende einer Passage, wenn kein End-Keyword verwendet wird:

```
>>Character1|Neutral<<
Was möchtest du tun?

[[Zur Tür->DoorPassage]]
[[Weitergehen->WegWeiter]]
```

Sollen nach einer Textzeile noch weitere Keywords folgen, müssen Links nach dieser Textzeile stehen.

Beispiel:

```
>>Character1|Neutral<<
Was möchtest du tun?

>>--<<
>>Player<<
Ich entscheide mich für …

[[Option 1->Szene1]]
[[Option 2->Szene2]]
```

> **Hinweise**
> - `PassageName` muss exakt einer existierenden Passage entsprechen.
> - Der Teil vor `->` ist Anzeige-Text; die Zielpassage wird in dem rechten Teil definiert.
> - Links bilden einen gerichteten Graphen von Passagen.
> - Zyklen (A → B → C → A) sind syntaktisch zulässig.
> - Inhaltlich sollte klar sein, ob Schleifen gewollt sind (z. B. „Endlos-Räume“) oder aus Versehen entstehen.

#### 5.1.7.7 Ende von Passagen

**Verwendung von \>\>End\<\<**

`>>End<<` markiert das Ende einer Passage. \
Typischer Einsatz:

```
:: Ending
>>Info<<
Dies ist das Ende.

>>--<<
>>End<<
```

**Wichtig:**

Nach `>>End<<` darf kein weiterer Inhalt mehr folgen.

**Terminalität von Passagen**

Für jede Passage (außer `:: StoryTitle` und `:: StoryData`) gilt:

Es muss mindestens einen ausgehenden Link geben oder ein `>>End<<` enthalten sein.

Das bedeutet:

- Passagen dürfen nicht „im Nichts enden“, ohne Link oder `>>End<<`.
- Eine Novel braucht mindestens eine Passage, das `>>End<<` enthält, damit es einen richtigen Abschluss gibt.

#### 5.1.7.8 Checkliste

Beim Erstellen/Überprüfen einer Novel ist auf Folgendes zu achten:

1. StoryTitle / StoryData

- `:: StoryTitle` vorhanden, mit mindestens einer Textzeile.
- `:: StoryData` vorhanden, Inhalt ist JSON.
- JSON enthält `"start": "PassageName"`.
- Referenzierte Startpassage existiert.

2. Reihenfolge

- `:: StoryTitle` steht im Dokument vor `::StoryData`.

3. Passage-Namen

- Jede Passage-Name ist eindeutig.

4. Passage-Beginn

- Nach optionalen Sound-Blöcken beginnt die Passage mit einem Textführenden-Keyword (`>>Info<<`/`>>Player<<`/`>>CharacterN|Expression<<` oder direkt `>>End<<`).

5. Textzeile

- Direkt nach `>>Info<<`/`>>Player<<`/`>>CharacterN|Expression<<` kommt genau eine Textzeile.
- Kein Separator, Link oder anderes Keyword unmittelbar darunter, sondern Text.

6. Separatoren

- Zwischen Keywords steht `>>--<<`.

7. Ende/Links

- Jede Passage (außer `:: StoryTitle`/`:: StoryData`) hat entweder mindestens einen Link oder ein `>>End<<`.
- Mindestens eine Passage der Novel enthält `>>End<<`.
- Nach `>>End<<` steht keine weitere Zeile mit Inhalt.

8. Links

- Nur folgende Formen: `[[Passage]]` oder `[[Text->Passage]]`.
- Alle Ziele existieren als Passage.
- Links stehen am Ende der Passage.

9. Expressions, Biases, Sounds

- `CharacterN|Expression`: Expression in `FacialExpressions.txt`.
- `N` durch eine positive Ganzzahl ersetzt.
- `Bias|Name`: Name in `Biases.txt`.
- `Sound|Name`: Name in `Sounds.txt`.
- Pipes sind überall korrekt gesetzt.

Wenn all diese Punkte erfüllt sind, sollte die Syntax der Novel stimmen.

---

### 5.1.8 Qualitätssicherung und Evaluation

Die Qualitätssicherung der Novels umfasst sowohl technische als auch inhaltlich-sprachliche Aspekte. Ziel ist, dass die Geschichten nicht nur technisch funktionieren, sondern glaubwürdig, sprachlich zugänglich und inhaltlich fundiert sind.

#### 5.1.8.1 Sprachliche und narrative Qualität

Damit die Dialoge lebendig, verständlich und realitätsnah wirken, wurde besonderes Augenmerk auf Tonfall und Sprachrhythmus gelegt. Die Sprache soll authentisch sein: klar, direkt und anschlussfähig. Um sicherzustellen, dass die Texte nicht zu formal, theoretisch oder steril klingen, wurde eine externe Redaktionsberatung hinzugezogen. Diese unterstützte dabei, den Sprachstil an mündliche Kommunikationssituationen anzupassen, ohne dabei die diskriminierungssensible Haltung oder fachliche Präzision aufzugeben.

Die Redaktion achtete insbesondere auf:

- Überprüfung der Dialoge auf ihre „Natürlichkeit“ und inhaltliche Plausibilität
- Glaubwürdige emotionale Nuancen in Reaktionen der Characters
- Konsistente Ansprache und einheitliche Erzählperspektive
- Verständlichkeit auch für Personen ohne Vorwissen über Biases oder Gründungsthemen

#### 5.1.8.2 Inhaltliche Validierung

Damit die dargestellten Situationen reale Dynamiken widerspiegeln, wurden die Szenarien in enger Zusammenarbeit mit der bundesweiten Gründerinnenagentur (bga) und mit Gründerinnen entwickelt und iterativ abgestimmt. So wurde sichergestellt, dass die Dialoge und geschilderten Interaktionen typische Erfahrungen von Gründerinnen realistisch abbilden.

Im Rahmen der Zusammenarbeit wurden exemplarische Fallgeschichten und Erfahrungsberichte herangezogen, typische Kommunikationssituationen im Gründungskontext identifiziert (z. B. Gespräche mit Banken, Investor\*innen, Vermieter\*innen) und die Relevanz einzelner Bias-Kategorien empirisch geprüft.

Die Rückmeldungen der bga flossen direkt in die Textüberarbeitung ein – etwa in der Gewichtung bestimmter Themen (z. B. Alterszuschreibungen, Zweifel an Kompetenz, paternalistische Unterstützungsangebote) oder in der Formulierung der Reaktionsoptionen.

#### 5.1.8.3 Überarbeitung und Evaluation

Die Überarbeitung erfolgte iterativ: Nach jedem Testlauf wurden Rückmeldungen dokumentiert, bewertet und eingearbeitet. Entscheidungen zur Überarbeitung wurden transparent festgehalten, um die Weiterentwicklung der Stories nachvollziehbar zu machen. Dabei galt das Prinzip, didaktische Klarheit, narrative Kohärenz und eine diskriminierungssensible Haltung in Balance zu halten. Ziel der Evaluation war nicht, „richtige“ Antworten zu ermitteln, sondern zu verstehen, wie die Spielenden die Situationen wahrnehmen und welche Reflexionsprozesse ausgelöst werden.

---

## 5.2 Eine Visual Novel importieren

### 5.2.1 Benötigte Dateien

Folgende Dateien müssen vorhanden sein:

- **Meta-File:** `visual_novel_meta_data.txt`
- **Twee-File:** `visual_novel_event_list.txt`

Diese beiden Dateien müssen **in einem gemeinsamen Unterordner** innerhalb des folgenden Verzeichnisses liegen:

```
Assets/_novels_twee
```

Beispiel:

```
Assets/_novels_twee/Eltern/
├── visual_novel_meta_data.txt
└── visual_novel_event_list.txt
```

In diesem Verzeichnis befindet sich auch die Datei:

- `list_of_novels.txt`

Dort muss die zu importierende Novel nach folgendem Schema eingetragen werden:

```txt
"_novels_twee\\Eltern",
```

> **Hinweis:** Achten Sie auf doppelte Backslashes `\\` und das abschließende Komma am Ende des Eintrags. Diese Eintragung teilt dem System mit, dass eine weitere Novel im angegebenen Unterordner importiert werden soll.

---

#### Erstellung der Dateien

- Die Datei `visual_novel_event_list.txt` wird in **Twinery** erstellt.\
  Sie enthält die eigentliche Geschichte – also alle Dialoge, Verzweigungen und Entscheidungen der Novel – in der von Twinery exportierten Textstruktur.
- Die Datei `visual_novel_meta_data.txt` beschreibt ergänzende Informationen zur Novel, die für die Darstellung und Funktion innerhalb von KITE relevant sind (z. B. Titel, Farben, Characters, Beschreibungstext).

---

#### Aufbau der visual_novel_meta_data.txt

Diese Datei ist im **JSON-Format** aufgebaut und sollte folgendem Schema entsprechen:

```json
{
  "idNumberOfNovel": 2,
  "titleOfNovel": "Eltern informieren",
  "descriptionOfNovel":
  "Du hast dich entschieden, ein Unternehmen zu gründen, "
  "und teilst das nun deinen Eltern mit.",
  "contextForPrompt":
  "Es ist das Gespräch einer Gründerin, mit ihrer Mutter. "
  "Sie hat sich gründlich informiert und hat sich entschlossen, "
  "ein Unternehmen zu gründen. Sie ruft nun ihre Eltern an, "
  "um ihnen von dem Gründungsvorhaben zu berichten.",
  "startTalkingPartnerExpression": "NeutralRelaxed",
  "talkingPartner01": "Vater",
  "talkingPartner02": "Mutter",
  "talkingPartner03": "",
  "isKiteNovel": true,
  "novelColor": "#25650E",
  "novelFrameColor": "#4C9A30"
}
```

> **Tipp:**\
> Achten Sie darauf, dass beide Dateien im selben Unterordner liegen, da das System die Zuordnung zwischen meta_data und event_list automatisch anhand des Verzeichnisnamens vornimmt.\
> Änderungen an der Struktur oder an Dateinamen können dazu führen, dass die Novel nicht erkannt oder fehlerhaft geladen wird.

---

### 5.2.2 Import in Unity starten

<img alt="TestRunner" src="https://github.com/user-attachments/assets/2ae39251-70c9-4be6-926c-4a9d3a5b3f27" width=95%/>

<img alt="ImportNovel" src="https://github.com/user-attachments/assets/ff23ea0c-6f03-44d4-88f6-1bbfcb8c4979" width=45% />

1. Öffnen Sie Unity.
2. Gehen Sie zu:\
   `Window > General > Test Runner`
3. Wählen Sie den Reiter `PlayMode`.
4. Starten Sie den Import mit dem Test **`ImportNovel`**.

---

### 5.2.3 Ergebnis

Nach erfolgreichem Import befindet sich die Novel in folgender Datei:

```
Assets/StreamingAssets/novels.json
```

Sie kann nun innerhalb der Anwendung aufgerufen und verwendet werden.

> **Hinweis:**
>
> - Wenn die Novel **neue Gesprächspartner\*innen (Characters)** enthält, müssen diese zusätzlich unter folgendem Pfad eingetragen werden: `Assets/StreamingAssets/CharacterMapping`.\
    Dadurch wird sichergestellt, dass alle Characters korrekt erkannt und mit ihrem entsprechenden Sprite-Set geladen werden.

---

### 5.2.4 Löschen einer Novel aus der novels.json

Sollte versehentlich eine Novel in Unity importiert worden sein oder es wird beschlossen eine bestehende Novel zu entfernen, gibt es auch dafür eine Methode im Test Runner.

Hierfür muss die Datei "list_of_novels_to_remove_from_json.txt" vorhanden sein.

Diese verwendet ein Json-Format: { "visualNovels": ["[zu entfernende Novel 1], [zu entfernende Novel 2], [zu entfernende Novel ...]"] }

Hier müssen die genauen Titel der Novels angegeben werden, welche entfernt werden sollen. Es spielt dabei keine Rolle, ob nacheinander die jeweiligen Novels entfernt werden oder alle Novels auf einmal.

Im Test Runner → PlayMode die Methode "RemoveNovelListedInFileFromNovelsJson" aufrufen.

<img alt="RemoveNovel" src="https://github.com/user-attachments/assets/4c0a1c82-4965-4a59-80ed-f08e8fcc7bec" width=45%/>

Danach wurden die entsprechenden Novels aus der novels.json entfernt und werden in der Unity-App nicht länger angezeigt.

> **Hinweis**\
> Details zum Aufbau der beiden Quelldateien finden Sie in den [Spezifikationen der Visual Novels](#a4-spezifikationen-der-visual-novels).

---

## 5.3 Neuen Character erstellen und hinzufügen

### 5.3.1 Überblick: Aufbau des Character-Prefabs

<img alt="Character_Vorlage" src="https://github.com/user-attachments/assets/d8e37bdc-b3bd-4a3d-8041-51def6c60f3d" width=25%/>

Ein Character-Prefab besteht aus mehreren Bild-Assets (PNGs) und Unity-Komponenten, die zusammen die visuelle Darstellung und Funktionalität ermöglichen.\
Dieses Kapitel beschreibt die benötigten Elemente, ihre Struktur und Abhängigkeiten. Ziel ist es, die Prefabs konsistent zu halten und zukünftige Anpassungen durch andere Teams zu erleichtern.

Wichtig ist, dass:

- alle grafischen Assets vorhanden und korrekt benannt sind,
- die Prefab-Struktur im Unity-Hierarchie- und Inspector-Fenster nachvollziehbar bleibt,
- Abhängigkeiten (z. B. zwischen **Animator** und **FaceImage**) klar dokumentiert sind.

---

#### 5.3.1.1 Vorlage-Prefab

Zur Erstellung neuer Characters wird empfohlen, das bestehende **VorlageCharacterPrefab** zu duplizieren und anzupassen.\
Dieses befindet sich unter folgendem Pfad:

`Assets/_Prefabs/CharacterPrefabs/VorlageCharacterPrefab.prefab`

> **Tipp:**\
> Erstellen Sie eine Kopie dieser Vorlage (Rechtsklick → Duplicate) und benennen Sie sie entsprechend des neuen Characters um, z. B. `CharacterPrefabSozialarbeiter.prefab` oder `CharacterPrefabPersonalreferentin.prefab`.\
> So bleiben alle benötigten Komponenten und Referenzen korrekt erhalten.

---

#### 5.3.1.2 Grafische Assets (Images)

Alle Bilddateien (z. B. Haut, Haare, Kleidung, Accessoires) für Characters liegen zentral unter folgendem Pfad:

`Assets/_Images_Character`

Wenn neue Grafiken hinzugefügt werden sollen, müssen diese **ebenfalls in diesem Ordner** an der **entsprechenden Stelle innerhalb der bestehenden Struktur** abgelegt werden. So bleiben die Referenzen übersichtlich und die Wiederverwendung zwischen verschiedenen Characters ist gewährleistet.

> **Hinweis:**\
> Achten Sie darauf, dass neue PNGs dieselbe Auflösung, Perspektive und Ausrichtung haben wie die bestehenden Assets. Dadurch bleiben Animationen, Positionen und der Gesamteindruck im Spiel konsistent.

---

### 5.3.2 Benötigte Komponenten

<img alt="Character_Vorlage_Inspector_Overview" src="https://github.com/user-attachments/assets/88c1f7b8-971c-4758-9cd9-6a16eeac9198" width=45% />

_Abb. 5.2.1: Übersicht der Unity-Komponenten im Character-Prefab (Inspector)._

<img alt="Character_Vorlage_Hierarchy" src="https://github.com/user-attachments/assets/49c6b5f4-8671-4f0f-a054-151b665f34c1" width=45%/>

_Abb. 5.2.2: Struktur des `VorlageCharacterPrefab` im Hierarchie-Fenster._

---

#### Haut (Skin)

<img width="410" height="1386" alt="Character_Vorlage_Inspector_CharacterController" src="https://github.com/user-attachments/assets/b616cae9-8d86-4cfd-9d13-a6134a8fbbb9" />

- **Pflichtbestandteil**
- Vier Hautfarbgruppen: `a`, `b`, `c`, `d`
- Namensschema:

```
XXX_1_a, XXX_1_b, XXX_1_c, XXX_1_d
```

**Beispiele:**

```
SkinTone_1_a.png
SkinTone_2_b.png
SkinTone_3_c.png
SkinTone_4_d.png
```

---

#### Brillen (Glasses) (optional)

- PNGs mit Transparenz
- Klare Bezeichnungen empfohlen (z. B. `Glasses_Round.png`, `Glasses_Square.png`)
- Keine feste Namenskonvention notwendig

---

#### Haare (Hair)

- Pflichtbestandteil
- PNGs mit Transparenz
- Einheitliche Perspektive und Position
- Sinnvolle Bezeichnungen für unterschiedliche Stile (z. B. `Hair_Long.png`, `Hair_Short.png`)

---

#### Kleidung (Clothes)

- Pflichtbestandteil
- PNGs mit Transparenz
- Einheitliche Benennung empfohlen, z. B.:

```
Bank_Outfit_1.png
Bank_Outfit_2.png
Bank_Outfit_3.png
```

---

#### Hände (Hand) (optional, abhängig von Hautfarbe)

- Müssen farblich zur gewählten Hautfarbe passen
- Gruppierung nach Hautfarbe:

| Hautfarbe | Ordner / Reiter |
|-----------|-----------------|
| `a` | HandColorA |
| `b` | HandColorB |
| `c` | HandColorC |
| `d` | HandColorD |

- Namensschema innerhalb der Gruppen: z. B. `Hand_1_a.png`, `Hand_2_a.png`, ...

---

#### Weitere Accessoires (optional)

Neben den Standardkomponenten (Haut, Kleidung, Haare etc.) können zusätzliche **Accessoires** hinzugefügt werden, um Characters individuell zu gestalten (z. B. **Headset**, **Tasse**, **Schal**, **Schmuck**).

- Accessoires müssen **manuell in die Hierarchie des Character-Prefabs** eingefügt werden.
- Sie verhalten sich wie **statische Bild-Elemente** (PNG mit Transparenz).

**Empfohlene Platzierung innerhalb der Hierarchie:**

| Accessoire | Empfohlener Parent | Beispiel |
|------------|--------------------|----------|
| Headset | unter `HairImage` | `HairImage/Accessory_Headset` |
| Tasse | unter `HandImage` | `HandImage/Accessory_Cup` |
| Schal / Schmuck | unter `ClothesImage` | `ClothesImage/Accessory_Scarf` |

**Beispielstruktur:**

```
CharacterPrefab
├── BodyImage
├── FaceImage
├── HairImage
│ └── Accessory_Headset
├── ClothesImage
│ └── Accessory_Scarf
├── HandImage
│ └── Accessory_Cup
```

> **Tipp:**\
> Für Accessoires mit eigener Animation (z. B. dampfende Tasse) kann die Struktur aus [**5.3.4 Aktivierbare Dekorationen**](#534-aktivierbare-dekorationen) übernommen werden.

---

### 5.3.3 Checkliste

| Komponente | Pflicht | Namensschema | Ordnerstruktur |
|------------|---------|--------------|----------------|
| Haut | Ja | `XXX_1_a` usw. | Ja |
| Brillen | Nein | frei wählbar | Nein |
| Haare | Ja | frei wählbar | Nein |
| Kleidung | Ja | frei wählbar | Nein |
| Hände | Nein | `Hand_1.png` usw. | Ja (nach Hautfarbe) |
| Accessoires | Nein | frei wählbar | Nein |

---

### 5.3.4 Animator (abhängig von FaceImage)

<img alt="Character_Vorlage_Inspector_Animator" src="https://github.com/user-attachments/assets/418c1c4b-405b-427e-9423-13ed1a818d4f" width=50% />

- **Pflichtbestandteil**
- Abhängig von den verwendeten Augenbrauen-Grafiken (FaceImage)
- Zwei Varianten:
    - Dicke Augenbrauen
    - Dünne Augenbrauen
- Der passende Animator muss im Prefab im Feld **Animator Controller** eingetragen werden

---

### 5.3.5 Finalisierung und Überprüfung des Prefabs

Nachdem alle grafischen Assets ausgetauscht und die Komponenten gemäß den vorherigen Abschnitten konfiguriert wurden, ist dies der letzte Schritt, um die Korrektheit und Funktionalität des `CharacterPrefab` sicherzustellen.

**Überprüfungs-Checkliste:**

1. **Referenzen prüfen:** Sind alle `Image`-Komponenten (Haut, Haare, Kleidung etc.) in der Hierarchie mit den korrekten Sprite-Assets verknüpft?
2. **Animator-Zuweisung:** Ist der korrekte `Animator Controller` (passend zu den Augenbrauen-Grafiken) im `Animator`-Feld des Prefabs zugewiesen?
3. **Visueller Test:** Ziehen Sie das fertige `CharacterPrefab` testweise aus dem Projektordner in eine leere Szene. Wird der Character korrekt ohne fehlende Grafiken oder Fehler in der Konsole angezeigt?

**Nächste Schritte:**

Wenn das `CharacterPrefab` alle Prüfungen besteht, ist es als eigenständiger Baustein fertig. Es kann nun im nächsten Schritt in ein `NovelImagePrefab` (dem visuellen Container für die Szene) integriert werden, wie in [5.3 Neuen Character erstellen und hinzufügen](#53-erstellen-eines-neuen-hintergrundes-novel-image) beschrieben.

---

## 5.4 Erstellen eines neuen Hintergrundes (Novel Image)

<img alt="VorlageNovelImagesPrefab" src="https://github.com/user-attachments/assets/ec0078e8-657c-481a-8465-95c4a31654ea" width=25% />

_Abb. 5.3.1: `VorlageNovelImagesPrefab` in der Unity-Szene._

Das **NovelImage-Prefab** bildet die visuelle Szene einer Novel.\
Es enthält die Hintergrundgrafik sowie optionale **Dekorationen** (statisch oder animiert) und **CharacterContainer**, in denen die Character-Prefabs platziert werden.

Ziel ist eine konsistente und modulare Struktur, damit neue Szenen leicht ergänzt oder bestehende erweitert werden können.

---

### 5.4.1 Aufbau & Hierarchie

<img alt="VorlageNovelImagesPrefab_Hierarchy" src="https://github.com/user-attachments/assets/f939cf0a-99ed-45fc-9257-b2875879deca" width=45% />

_Abb. 5.3.1.1: Beispielstruktur eines `NovelImage-Prefabs` im Unity-Hierarchie-Fenster._

Das `NovelImage` besteht typischerweise aus folgenden Komponenten:

- Hintergrundgrafik (`Image`)
- Einem oder mehreren **CharacterContainern**
- Optionalen **Deko-Containern** (z. B. Lampen, Pflanzen)
- Dem Steuer-Skript `NovelImageController`

---

#### 5.4.1.1 Vorlage-Prefab

Zur Erstellung neuer Szenen wird empfohlen, das bestehende **VorlageNovelImagesPrefab** zu duplizieren und anzupassen.\
Dieses befindet sich unter folgendem Pfad:

`Assets/_Prefabs/NovelImagePrefabs/VorlageNovelImagesPrefab.prefab`

> **Tipp:**\
> Duplizieren Sie dieses Prefab (Rechtsklick → Duplicate) und benennen Sie es passend um, z. B.\
> `SozialarbeiterNovelImagesPrefab` oder `PersonalreferentinNovelImagesPrefab`.

Damit stellen Sie sicher, dass alle notwendigen Komponenten (z. B. CharacterContainer, Decorations, Controller) korrekt angelegt und verknüpft sind.

---

#### 5.4.1.2 Grafische Assets (Images)

Alle Hintergrund- und Dekorationsgrafiken, die in einem NovelImage verwendet werden, liegen zentral unter folgendem Pfad:

`Assets/_Images`

Wenn neue Bilder (z. B. Räume, Möbel, Lichtquellen) hinzugefügt werden, müssen diese **ebenfalls in diesem Ordner** an der **entsprechenden Stelle innerhalb der bestehenden Struktur** abgelegt werden. Dadurch bleiben die Referenzen konsistent und die Prefabs lassen sich einfacher pflegen.

> **Hinweis:**\
> Verwenden Sie einheitliche Dateiformate (PNG mit Transparenz, falls erforderlich) und benennen Sie neue Dateien eindeutig, z. B.\
> `Office_Background_01.png`, `CafeTable.png`, `Lamp_Deco_01.png`.

---

#### 5.4.1.3 Character Container

- Für jeden Character, der in der Szene sichtbar sein soll, wird ein eigener **CharacterContainer** verwendet.
- **Anleitung:** Um einen Character in der Szene zu platzieren, ziehen Sie das entsprechende `CharacterPrefab` (erstellt nach ([5.2 Eine Visual Novel importieren](#52-neuen-character-erstellen-und-hinzuf%C3%BCgen)) aus dem Projektordner direkt in das `CharacterContainer`-GameObject innerhalb der Hierarchie Ihres neuen `NovelImagePrefab`.
- Die Container werden anschließend im `NovelImageController` referenziert, damit dieser die Characters steuern kann.

---

### 5.4.2 Statische Dekorationen

Statische Dekorationen sind **rein visuelle Elemente** des Hintergrunds, die keine Interaktion oder Bewegung enthalten (z. B. Möbel, Poster, Gegenstände im Raum).

<img alt="StatischeDecoration" src="https://github.com/user-attachments/assets/1183c6f2-532d-4a5c-b913-a5f06b51c15c" width=75% />

#### 5.4.2.1 Vorgehen: Neue statische Dekoration erstellen

1. Erstellen Sie ein neues GameObject im NovelImage (z. B. `DecoCabinet`).
2. Fügen sie die `Image`-Komponente hinzu.
3. Weisen Sie das PNG zu.
4. (Optional) Speichern Sie das Prefab.

> **Hinweis:** Statische Dekorationen benötigen kein Skript.

---

### 5.4.3 Der NovelImageController

Der `NovelImageController` ist das Gehirn **innerhalb eines jeden `NovelImagePrefab`**. Er dient als lokale Verwaltungseinheit, die alle interaktiven Elemente (Characters und Dekorationen) dieser spezifischen Szene steuert. Dadurch wird der globale `PlayNovelSceneController` entlastet, der nur wissen muss, welches `NovelImagePrefab` er laden soll, aber nicht, wie dessen interne Details funktionieren.

<img alt="VorlageNovelImagesPrefab_Inspector_NovelImageController" src="https://github.com/user-attachments/assets/f6300266-3b0b-4d48-9d16-272448ab101b" width=45% />

- Er verwaltet alle Characters und Dekorationen über Referenzen in seinen Arrays (`characters[]`, `decorations[]`).
- Er erkennt Klick- oder Touch-Events auf die ihm bekannten Container.
- Er ruft automatisch die Interaktionslogik des verknüpften Prefabs auf (z. B. `PlayInteraction()` bei Dekorationen).

---

### 5.4.4 Aktivierbare Dekorationen

Aktivierbare Dekorationen sind `interaktive oder animierte Dekoobjekte`, z. B. Lampen, Pflanzen oder Tassen.

Sie können sich **in Aufbau und Verhalten** unterscheiden.

Es gibt zwei Haupttypen:

| Typ | Beispiel | Aufbau | Steuerung |
|-----|----------|--------|-----------|
| **Frame-basierte (Container-basierte)** | Pflanzen, Tassen | Separater Container mit Image | Prefab wird über `NovelImageController` in Container geladen |
| **Zustandsbasierte (direkt platzierte)** | Lampen | Direkt im `NovelImage`, ohne Container | Prefab wird direkt im `NovelImage` referenziert |

---

#### 5.4.4.1 Aufbau der aktivierbaren Dekorationen

##### (a) Container-/Frame-basierte Dekorationen (z. B. Pflanzen, Tassen)

<img alt="ContainerbasierteDekoration" src="https://github.com/user-attachments/assets/df6724bd-ab2c-4ae6-8473-98ddfe7168f9" width=75% />

<img alt="ContainerbasierteDekoration_Image" src="https://github.com/user-attachments/assets/3ae004bc-6d59-401d-88f0-57bbae89dca2" width=75% />

Diese Variante nutzt einen **separaten Container** als anklickbare Fläche.\
Das eigentliche Prefab wird erst **vom `NovelImageController` in diesen Container geladen**.

**Container-Objekt**

- Enthält eine `AspectRatioFitter`-Komponente (Ratio: „Height Controls Width“)
- Dient als **anklickbare Fläche** im UI

**Child-Objekt im Container** (Image)

- Zeigt das Standard-Sprite an, solange keine Animation aktiv ist

**Prefab-Objekt (z. B. `DecoPlantPrefab`)**

- Enthält:
    - `Image`-Komponente
    - `PlantInteraction`-Skript (implementiert `IDecorationInteraction`)
- Wird über den Controller mit dem Container verknüpft
- Steuert Animation, Sound und visuelle Effekte

---

##### (b) Zustandsbasierte Dekorationen (z. B. Lampen)

<img alt="ZustandsbasierteDekoration" src="https://github.com/user-attachments/assets/a915bc66-4fd8-44df-9391-0eb24181a410" width=75% />

**Prefab-Objekt (z. B. `DecoLampPrefab`)**

- Liegt direkt im `NovelImage`
- Enthält:
    - `Image`
    - `AspectRatioFitter` (Ratio: „Width Controls Height“)
    - `LampInteraction`-Skript (implementiert `IDecorationInteraction`)
- Wird im `NovelImageController` **bei Prefab und Container auf dasselbe Objekt gesetzt**
- Verwaltet eigenständig den Zustand (z. B. „an“/„aus“) und spielt passende Sounds ab

---

> **Zusammenfassung:**
>
> - **Container-/Frame-basiert** → Prefab wird im Controller an Container gebunden (z. B. Pflanzen, Tassen)
> - **Zustandsbasiert** → Prefab liegt im NovelImage und ist gleichzeitig Container (z. B. Lampen)

---

### 5.4.5 Schnittstelle: IDecorationInteraction

Alle interaktiven Deko-Prefabs implementieren die Schnittstelle `IDecorationInteraction`:

```csharp
public interface IDecorationInteraction
{
    IEnumerator PlayInteraction(RectTransform container);
}
```

- Einheitliche Schnittstelle für alle Deko-Objekte
- Der `NovelImageController` ruft `PlayInteraction()` automatisch auf, sobald eine Interaktion erkannt wird

---

### 5.4.6 Beispielimplementierungen

#### 5.4.6.1 Frame-basierte Dekoration (z. B. Pflanzen)

<img alt="DecoPlantPrefab" src="https://github.com/user-attachments/assets/f2668e64-17c8-49ed-ac7d-4835404f83ea" width=75% />

- **Prefab**: `DecoPlantPrefab`
- **Animation**: Sprite-Array (`animationFrames`)
- **Sound**: optional
- **Logik**: Animation wird frameweise abgespielt, am Ende wird die Startgrafik wiederhergestellt

**Beispielskript:** `PlantInteraction.cs`

```csharp
public class PlantInteraction : MonoBehaviour, IDecorationInteraction
{
    [SerializeField] private AudioClip sound;
    [SerializeField] private Sprite[] animationFrames;

    public IEnumerator PlayInteraction(RectTransform container)
    {
        if (sound && !TextToSpeechManager.Instance.IsTextToSpeechActivated())
            GlobalVolumeManager.Instance.PlaySound(sound);

        GameObject instance = container.transform.childCount > 0
            ? container.transform.GetChild(0).gameObject
            : Instantiate(gameObject, container.transform);

        Image image = instance.GetComponent<Image>();
        if (image == null) yield break;

        for (int i = 1; i < animationFrames.Length; i++)
        {
            image.sprite = animationFrames[i];
            yield return new WaitForSeconds(0.5f);
        }

        image.sprite = animationFrames[0];
    }
}
```

---

#### 5.4.6.2 Zustandsbasierte Dekoration (z. B. Lampen)
<img alt="DecoLampPrefab" src="https://github.com/user-attachments/assets/6ca83efc-c558-4130-a620-618b1f97208c" width=75% />

- **Prefab**: `DecoLampPrefab`
- **Animation**: Umschalten zwischen zwei Zuständen (`lampOn` / `lampOff`)
- **Sound**: `soundOn` / `soundOff`
- **Logik**: Schaltet Status um, aktualisiert Sprite und spielt den passenden Sound

**Beispielskript**: `LampInteraction`.cs

```csharp
public class LampInteraction : MonoBehaviour, IDecorationInteraction
{
    [SerializeField] private AudioClip soundOn;
    [SerializeField] private AudioClip soundOff;
    [SerializeField] private Sprite lampOn;
    [SerializeField] private Sprite lampOff;
        
    private bool _decoLampeStatus;
    
    public IEnumerator PlayInteraction(RectTransform container)
    {
        AudioClip clip = _decoLampeStatus ? soundOn : soundOff;
        if (!TextToSpeechManager.Instance.IsTextToSpeechActivated() && clip)
        {
                GlobalVolumeManager.Instance.PlaySound(clip);
        }

        Image image = gameObject.GetComponent<Image>();
        image.sprite = _decoLampeStatus ? lampOff : lampOn;
        _decoLampeStatus = !_decoLampeStatus;

        yield return new WaitForSeconds(0.5f);
    }
}
```

---

### 5.4.7 Verwendung im NovelImageController

1. Öffnen Sie das `NovelImage` in der Szene.
2. Wählen Sie den `NovelImageController` aus.
3. Fügen Sie unter **Decorations** einen neuen Eintrag hinzu:
    - **prefab**: z. B. `DecoPlantPrefab` oder `DecoLampPrefab`
    - **container**: z. B. `DecoPlantContainer` oder `DecoLampPrefab`
4. Im Play-Modus:
    - Klicks oder Touches auf den Container starten automatisch `PlayInteraction()`
    - Animation, Sound oder Sprite-Wechsel werden ausgeführt

---

## 5.5 Logische Integration und Verwendung des Characters

Nachdem die visuellen Assets (`CharacterPrefab` in [5.2.1](#521-%C3%BCberblick-aufbau-des-character-prefabs) und `NovelImagePrefab` in [5.3](#53-erstellen-eines-neuen-hintergrundes-novel-image)) erstellt wurden, müssen sie in der Anwendung logisch verankert werden, damit sie in einer Novel verwendet werden können.

Dieser Prozess besteht aus vier Schritten, die den **Character-Namen** als zentralen Schlüssel verwenden.

### 5.5.1 Definition der Character-ID

Jeder Character benötigt eine eindeutige numerische ID für die interne Story-Logik.

1.  Öffnen Sie die Datei `Assets/StreamingAssets/CharacterMapping.txt`.
2.  Fügen Sie eine neue Zeile für den neuen Character hinzu. Wähle eine ID, die noch nicht vergeben ist.
    *   **Format:** `CharacterName: ID`
    *   **Beispiel:** `Sozialarbeiter: 13`

> **Achtung:** Der hier definierte `CharacterName` ist der „Master-Name“, der in allen folgenden Schritten exakt gleich verwendet werden muss.

### 5.5.2 Deklaration in den Novel-Metadaten

Jede Novel muss explizit deklarieren, welche Characters in ihr auftreten, indem sie einem der `talkingPartner`-Felder zugewiesen werden.

1.  Öffnen Sie die `visual_novel_meta_data.txt` der entsprechenden Novel (z. B. unter `Assets/_novels_twee/Eltern/`).
2.  Fügen Sie den `CharacterName` aus Schritt 1 einem der verfügbaren` talkingPartnerXX`-Felder hinzu.

**Beispiel:**
```json
{
  "idNumberOfNovel": 123,
  "titleOfNovel": "Titel",
  "descriptionOfNovel": "Beschreibungstext unter der Novel in dem Novel-Auswahlraum.",
  "contextForPrompt": "Kontextbeschreibung für den Feedback-Prompt.",
  "startTalkingPartnerExpression": "NeutralRelaxed",
  "talkingPartner01": "Sozialarbeiter",
  "talkingPartner02": "",
  "talkingPartner03": "",
  "isKiteNovel": true,
  "novelColor": "#25650E"
}
```

### 5.5.3 Zuweisung der visuellen Szene

Dieser Schritt verknüpft den logischen Character mit seiner visuellen Darstellung (`NovelImagePrefab`).

1.  Öffnen Sie die `PlayNovelScene` und wählen Sie den `PlayNovelSceneController`.
2.  Fügen Sie in der Liste **„Novel Visual Mappings“** einen neuen Eintrag hinzu:
    *   **Character-Name**: Der `CharacterName` aus Schritt 1 (z. B. `Sozialarbeiter`).
    *   **Prefab**: Das zugehörige `NovelImagePrefab` (z. B. `SozialarbeiterNovelImagesPrefab`).

> Nachdem alle Registrierungen abgeschlossen sind, kann der Character im Twee-Skript verwendet werden.

---

## 5.6 Rechtliche Texte bearbeiten

Im Ordner `Assets/Resources` befinden sich folgende Dateien:

- `LegalNotice.txt` – Impressum
- `PrivacyPolicy.txt` – Datenschutzerklärung
- `TermsOfUse.txt` – Nutzungsbedingungen

### 5.6.1 Bearbeitung

1. Öffnen Sie die gewünschte Datei in einem Editor Ihrer Wahl (z. B. VS Code, Notepad++).
2. Nehmen Sie die erforderlichen Änderungen am Textinhalt vor.
3. **Achten Sie unbedingt darauf, die bestehende Formatierung beizubehalten** (Absätze, Sonderzeichen, Zeilenumbrüche).
4. **Spiegelen Sie jede Änderung zusätzlich in der Projektdokumentation**, damit die Texte in der Anwendung und der Dokumentation stets konsistent sind.
5. Starten Sie die Unity-Anwendung und prüfen Sie, ob die Änderungen korrekt angezeigt werden.

> **Hinweise**
> - Änderungen an diesen Dateien wirken sich direkt auf die Darstellung in der Anwendung aus.\
> - Bitte beachten Sie, dass die Dokumentation stets den finalen Stand der Rechtstexte widerspiegeln muss.

---

### 5.6.2 Hinweise zur Zeichencodierung und Textdarstellung

- Verwenden Sie nach Möglichkeit Editoren, die UTF-8 unterstützen, um Sonderzeichen korrekt anzuzeigen.
- Testen Sie die Darstellung der Texte in der Unity-Anwendung nach jeder Änderung, um Formatierungsfehler frühzeitig zu erkennen.

---

## 5.7 Biases bearbeiten/aktualisieren

Die **Biases** der Anwendung werden zentral in der Datei `KnowledgeBase.json` verwaltet. Diese Datei enthält eine Liste von Einträgen, die jeweils ein Bias-Keyword, eine Kategorie, eine Überschrift (Deutsche Übersetzung) und ausführliche Beschreibungen definieren. Den vollständigen Inhalt der `KnowledgeBase.json` finden Sie zu Referenzzwecken in [**Anhang A.14**](#a14-wissensbasis).

---

### 5.7.1 Aufbau eines Bias-Eintrags

Ein Beispiel aus der `KnowledgeBase.json`:

```json
{
  "type": ">>Bias|AccessToFinancing<<",
  "category": "Strukturelle wirtschaftliche Barrieren",
  "headline": "Zugang zu Finanzierung",
  "bias": "Schwierigkeiten von Frauen, Kapital für ihre Unternehmen zu beschaffen.",
  "preview": "Kapital ist der Schlüssel zum Unternehmenswachstum, doch Gründerinnen erhalten deutlich " +
             "weniger Zugang zu Finanzierung als ihre männlichen Kollegen. Nur 2 % des gesamten " +
             "Wagniskapitals in Deutschland fließen in rein weibliche Teams – eine markante Diskrepanz.",
  "description": "Studien zeigen, dass Investorinnen und Investoren Frauen oft als risikoaverser " +
                 "wahrnehmen und ihre Geschäftsmodelle kritischer hinterfragen. Während männliche Gründer " +
                 "häufiger zu Wachstumsstrategien befragt werden, müssen Frauen verstärkt ihre " +
                 "Risikominimierung erklären. Das führt dazu, dass sie seltener an große " +
                 "Finanzierungsrunden kommen und langsamer skalieren können " +
                 "(<color=LINK_COLOR><link=\"https://www.ey.com/de_de/newsroom/2024/02/startup-barometer-gruenderinnen\">Quelle</link></color>).\\n\\n" +
                 "In unseren Stories zeigt sich dieser Bias, wenn ein Familienmitglied skeptisch fragt, " +
                 "ob genügend Kapital vorhanden ist, um das Unternehmen langfristig zu finanzieren. " +
                 "Während männlichen Gründern oft automatisch zugetraut wird, die Finanzierung bereits " +
                 "gesichert zu haben, müssen Frauen erst beweisen, dass sie Kapital beschaffen können."
}
```

---

### 5.7.2 Erklärung der Felder

- `type` - Bias-Keyword (siehe [A.5 Keywords](#a5-keywords)), **muss exakt mit den in der Novel verwendeten Keywords übereinstimmen** (inkl. Groß-/Kleinschreibung).
- `category` - Kapitel der Biases, nach denen diese in der Wissenbasis geordnet werden sollen.
- `headline` - Deutsche Bezeichnung des Bias, sichtbar in der Wissenbasis.
- `bias` - Kurzbeschreibung des Bias in einem Satz.
- `preview` - Kurze Einleitung für Nutzer\*innen.
- `description` - Ausführliche Beschreibung, inkl. Quellen, Studienhinweise und Story-Beispiele. Links können über Unity Rich Text eingebunden werden:

```
<color=LINK_COLOR><link="https://...">Quelle</link></color>
```

---

### 5.7.3 Bias hinzufügen oder ändern

1. Öffnen Sie die Datei `Assets\Resources\KnowledgeBase.json`.
2. Fügen Sie einen neuen Eintrag im gleichen Schema wie oben hinzu **oder** passen Sie einen bestehenden an.
    - Achten Sie darauf, dass `type` genau dem Keyword in der Novel entspricht.
    - Halten Sie sich an die vorhandene Struktur (geschweifte Klammern, Kommata, keine doppelten Keys).
3. Speichern Sie die Datei.
4. Deployen Sie die Anwendung neu, damit die Änderung wirksam wird.

---

### 5.7.4 Hinweise zur Verknüpfungen zwischen Novel und Wissensbasis

- Das Feld `type` ist das Bindeglied zwischen Novel und `KnowledgeBase.json`.
- Kategorien (`category`) dienen nur der Gruppierung und können beliebig erweitert werden.
- Quellen in `description` können in Unity Rich Text eingebettet werden.

---

## 5.8 Sounds hinzufügen

Die Sounds in den Novels werden in der Datei `SoundMapping.txt` verwaltet. Diese Datei ordnet jedem Sound eine eindeutige **SOUND_ID** zu, die in der Anwendung referenziert wird.

---

### 5.8.1 Ablage der Sound-Dateien

1. Alle Sound-Dateien müssen in `Assets/Resources/_AudioResources` gespeichert werden.
2. **Dateiformat:** nur `.wav`. Andere Formate werden nicht automatisch erkannt.
3. **Dateinamen:** keine Sonderzeichen oder Leerzeichen, nur alphanumerische Zeichen und Unterstriche.

---

### 5.8.2 Format in SoundMapping.txt

Ein Eintrag hat das Format:

```
Dateiname:SOUND_ID
```

- `Dateiname` - Name der Sound-Datei im `_AudioResources`-Ordner.
- `SOUND_ID` - fortlaufende ID.

**Beispiel:**

```
WaterPouring:0
```

---

### 5.8.3 Sound hinzufügen

1. Kopieren Sie die `.wav`-Datei in `Assets/Resources/_AudioResources`.
2. Öffnen Sie `SoundMapping.txt` in einem Editor.
3. Fügen Sie einen neuen Eintrag im oben beschriebenen Format hinzu.
4. Speicheren Sie die Datei.
5. Deployen Sie die Anwendung neu, damit der neue Sound geladen wird.
6. Optional: Testen Sie den Sound in Unity über die Play-Funktion, um sicherzustellen, dass er korrekt abgespielt wird.

> **Hinweise:**
> - Jede `SOUND_ID` muss einzigartig sein.
> - Änderungen wirken sich **direkt auf die Anwendung** aus.

---

## 5.9 Face Expressions / Animationen hinzufügen

Die **Gesichtsanimationen** sind im Projekt nach der **Art der Augenbrauen** getrennt. Jede Art besitzt ihren eigenen **Animator** und die dazugehörigen `.anim`-Dateien.

---

### 5.9.1 Verzeichnisstruktur

```
Assets/_Animations/FacialExpressions/
 ├── Fine/
 │    ├── FacialExpressions_Fine_Animator.controller
 │    ├── Fine_*.anim
 └── Strong/
      ├── FacialExpressions_Strong_Animator.controller
      ├── Strong_*.anim
```

- `Fine/` -\> alle Animationen mit feinen Augenbrauen
- `Strong/` -\> alle Animationen mit starken Augenbrauen
- Jeder Ordner enthält **einen Animator** und alle zugehörigen Gesichtsanimationen.

---

### 5.9.2 Namenskonvention

**Schema:**

```
{BrowType}_{Expression}[_Variation]
```

| Element | Beschreibung |
|---------|--------------|
| **BrowType** | `Fine` oder `Strong` |
| **Expression** | Gesichtsausdruck (z. B. `Happy`, `Amazed`, `Angry`) |
| **Variation** | Erweiterung für animierte Variante (`Speaking`) |

---

### 5.9.3 Typen von Animationen

| Typ | Beispiel | Beschreibung |
|-----|----------|--------------|
| **Statische Expression** | `Fine_Amazed` | Einmalige Veränderung des Gesichtsausdrucks. Kein Bewegungsablauf. |
| **Animierte Expression (Variation)** | `Fine_Amazed_Speaking` | Enthält aktive Bewegungen (Mundbewegung beim Sprechen, Springen, ...). Dauer: 2 Minuten, alle 20 Frames verändert sich der Mund. |

| Statische Expression | Animierte Expression |
|----------------------|----------------------|
| <img alt="StatischeGesichtsausdrücke" src="https://github.com/user-attachments/assets/69d23d2e-5f38-41d4-ba26-14fe38a39715" /> | <img alt="AnimierteGesichtsausdrücke" src="https://github.com/user-attachments/assets/b2d9688d-130e-47e0-be50-18ce7a992190" /> |

---

### 5.9.4 Blinking (unabhängige Augenbewegungen)

Blinzeln wird **getrennt von den Facial Expressions** gesteuert:

```
Assets/Blinking/
├── Blinking_Animator.controller
├── Blinking.anim
├── Eyes_Open.anim

Assets/_Scripts/Controller/
 └── BlinkingController.cs  ← Steuerungsskript
```

- `BlinkingController.cs` wird als **Komponente auf dem EyeImage** des Characters hinzugefügt.
- Der Animator (`Blinking_Animator`) steuert die Übergänge zwischen Eyes_Open und Blinking und liegt ebenfalls auf dem EyeImage des Characters.
- Das Skript sorgt dafür, dass Blinzeln automatisch ausgelöst wird (z. B. zufällige Intervalle, Dauer).
- Blinzeln läuft **parallel zu Facial Expressions** und ist unabhängig von Fine/Strong.

---

### 5.9.5 Neue Animation erstellen

1. **Passendes GameObject wählen**
    - Im _Project-Fenster:_ wählen Sie den Character mit dem passenden Animator aus (`FacialExpressions_Fine_Animator`, `FacialExpressions_Strong_Animator`).
2. **Animation-Fenster öffnen**
    - Menü: **Window → Animation → Animation**.
    - Wenn das Fenster geöffnet ist, rückt es in den Fokus.
3. **Neuen Clip erstellen**
    - Wählen Sie im **Animation-Tab** im Dropdown-Menü **Create New Clip** aus.
    - Vergeben Sie den Namen nach dem festgelegten Schema:
        - z. B. `Fine_Angry` oder `Fine_Angry_Speaking`).
4. **Animation aufnehmen**
    - Im **Animation-Editor** können Sie Keyframes hinzufügen (z. B. Position, Rotation, Sprite-Wechsel).
    - Aktivieren Sie die **rote Record-Taste**, um automatisch Keyframes aufzuzeichnen, während Sie Werte ändern.
5. **Animator-Zuordnung prüfen**
    - Vergewissern Sie sich, dass der Clip mit dem richtigen **Animator** (Fine oder Strong) verbunden ist.
    - Ziehen Sie den neuen Clip ggf. manuell in das **Animator-Fenster**, um einen neuen State zu erstellen.

---

### 5.9.6 Tipp

- Verwenden Sie das Namensschema konsequent (`Fine_Expression` / `Fine_Expression_Speaking`), damit alle Clips automatisch erkennbar und konsistent bleiben.
- Für **statische Expressions** nur einen Keyframe verwenden.
- Für **animierte Varianten** (`_Speaking`) mehrere Keyframes anlegen, z. B. Mundbewegungen.

---

> **Hinweis:**
>
> - Wenn **neue Gesichtsausdrücke** erstellt werden, müssen diese zusätzlich im folgenden Verzeichnis eingetragen werden: \> \> `  >   Assets/StreamingAssets/FaceExpressionMapping     >`\> \> Dadurch wird sichergestellt, dass neue Expressions vom Spiel korrekt erkannt und den entsprechenden Charakteren zugeordnet werden.

---

## 5.10 Neue Character-Illustrationen in einem Grafikprogramm erstellen

Dieses Kapitel beschreibt die Erstellung und Bereitstellung der Character-Illustrationen der KITE-Anwendung. Es ergänzt die technischen Kapitel zu Characters, Ziel ist eine konsistente Gestaltung über alle Visual Novels hinweg, die sich in neue Instanzen übertragen lässt.

Die Character-Illustrationen visualisieren die Gesprächspartner\*innen in den Visual Novels. Sie sind modular aufgebaut, damit viele unterschiedliche Characters entstehen können, ohne dass jeder Character komplett neu gezeichnet werden muss. Gleichzeitig soll der modulare Aufbau helfen, Stereotype zu vermeiden und Variation zu ermöglichen. Die technische Integration erfolgt über das Character-Prefab (siehe [5.2 Eine Visual Novel importieren](#52-eine-visual-novel-importieren)).

---

### 5.10.1 Welche Tools eignen sich zur Erstellung der Illustrationen?

Die Illustrationen werden in Unity als PNG-Dateien mit Transparenz eingebunden. Grundsätzlich kann daher jede App genutzt werden, die PNGs mit Transparenz und ausreichender Auflösung exportieren kann – z. B. auch Adobe Photoshop. Empfohlen wird jedoch die Erstellung in einem Vektorprogramm, da Vektorgrafiken verlustfrei skalierbar sind. Das erleichtert die spätere Wiederverwendung für Druckmaterialien oder alternative Bildschirmformate.

Bevorzugte Programme

- Adobe Illustrator (.ai)
- Adobe Fresco (iPad)
- Adobe Illustrator für iPad
- Procreate

---

### 5.10.2 Dateigrößen und Formate für Characters

- Arbeitsfläche: 1000 px Breite × 2800 px Höhe, 72 dpi
- Exportformat: PNG mit Transparenz
- Ebenennamen: keine Umlaute, keine Leerzeichen

> **Hinweis zum PNG-Export:** Alle Elemente müssen immer mit der vollständigen Arbeitsfläche und umgebender Transparenz exportiert werden. Dadurch haben alle Dateien identische Pixelmaße und können später in Unity exakt übereinandergelegt und ausgerichtet werden.

---

### 5.10.3 Modularer Aufbau: Varianten und Kombinationsregeln

Die Characters einer Novel werden aus modularen Teilen zusammengesetzt. So können aus wenigen Grundbausteinen viele verschiedene Personen entstehen.

---

### 5.10.4 Module einer Character-Illustration

- 2 Kopfformen (breit/schmal)
- 4 Hauttöne (a, b, c, d)
- mehrere Frisuren pro Novel
- mehrere Kleidungsvarianten pro Novel
- Accessoires (optional)

---

### 5.10.5 Regeln zur Character-Gestaltung für eine Novel

Jede Novel soll eine sichtbare Vielfalt enthalten. Dafür gelten folgende Mindestvorgaben:

- mind. 4 unterschiedliche Personen pro Novel
- beide Kopfformen müssen vorkommen
- alle vier Hauttöne müssen vorkommen
- Mimik-Sets (z. B. Augenbrauen fein/stark) sind nicht geschlechtsspezifisch
- sichtbare Unterschiede zwischen allen Figuren
- Stereotype vermeiden (z. B. geschlechtsbezogene Zuweisungen über Augenbrauenformen)

> **Hinweis zu zufälligen Kombinationen:** Das System kombiniert die einzelnen Bausteine der Characters zum Teil automatisch und per Zufall. Deshalb müssen alle Varianten eines Characters vollständig vorliegen, insbesondere:

- Hände (in allen vier Hauttönen)
- Accessoires
- Haare und Kleidung passend für beide Kopfformen

---

### 5.10.6 Wie baue ich einen neuen Character auf?

Ein Character besteht aus klar strukturierten Ebenen, die nacheinander übereinandergelegt werden. Die Erstellung erfolgt in einem Zeichenprogramm; für Unity wird jede Ebene als PNG exportiert.

Typische Ebenenstruktur (Reihenfolge von hinten nach vorn)

**\[Head\] Kopf**

- zwei vorhandene Kopfformen (je 4 Hauttöne)
- dienen nur der Gestaltungswahl
- Export nicht nötig, da diese Assets bereits in Unity vorhanden sind

**\[Face\] Mimik-Set**

- besteht aus Augenbrauen und Mund
- zwei Varianten verfügbar: feine/starke Augenbrauen
- nicht geschlechtsspezifisch
- Export nur nötig, wenn ein komplett neuer Gesichtsausdruck entworfen wird

**\[Eyes\] Augen**

- dienen nur der visuellen Orientierung
- Blinkanimation wird automatisch erzeugt
- kein Export erforderlich, außer bei neuen Augenformen

**\[Hair\] Haare**

- mehrere Frisuren pro Novel
- Export erforderlich
- wichtig: jede Frisur muss mit beiden Kopfformen funktionieren


**\[Clothes\] Kleidung**

- mehrere Varianten pro Novel
- Export erforderlich
- Oberkörper meist sichtbar, Beine in einigen Szenen ebenfalls → ausreichend lang gestalten (durch Animationen im Code kann sich der Bildausschnitt ändern!)

**\[Hands\] Hände**

- nur wenn im Bild sichtbar
- immer in allen vier Hauttönen exportieren
- Hände liegen über der Kleidung, daher:
- sauberer Abschluss
- Kleidung wechselt automatisiert, damit die Hände immer dazu passen:
- keine Teile der Kleidung auf derselben Ebene

**\[Accessories\] Accessoires (optional)**

- z. B. Brille, Headset
- oberste Ebene
- können mit Händen kombiniert exportiert werden, wenn eine Interaktion dargestellt wird (Beispiel: Tasse in der Investor-Novel)

> Hinweis: Wenn für eine Novel kurzärmelige Kleidung gestaltet wird, muss dies für alle Character-Varianten dieser Novel einheitlich umgesetzt werden. Nur so ist gewährleistet, dass die zugehörigen Hände und Arme in allen Kombinationen korrekt anschließen.

---

### 5.10.7 Generelle gestalterische Richtlinien für Illustrationen

Diese Richtlinien dienen der einheitlichen Darstellung über alle Novels hinweg.

**Strichstärke**

- einheitliche Kontur für Character: 5 px/pt
- nicht dynamisch, keine Druckempfindlichkeit
- in allen Dateien identisch

**Farbgebung**

- flächige Farben (keine Verläufe)
- Schatten: Schwarze Flächen mit 10 % Deckkraft, Ebenenmodus: Multiplizieren
- ausreichende Kontraste
- Konturen für Personen immer schwarz
- Objektkonturen:
    * keine Konturen bei entfernten Objekten
    * dunklere Variante der Füllfarbe für nähere Objekte
    * nie schwarz (damit Figuren sich klar vom Hintergrund unterscheiden)

---

### 5.10.8 Workflow-Beispiele

Workflow in Adobe Illustrator

- Vorlagedatei öffnen → 1000 × 2800 px
- Ebenenstruktur verwenden
- Illustrationsmodule hinzufügen/ändern
- Konturstärke prüfen
- „Für Web speichern“ oder PNG-Export
- Transparenz aktivieren
- sRGB auswählen
- Einzelne Elemente exportieren (andere Ebenen ausblenden)

Workflow in einem iPad-Zeichenprogramm

- Canvas auf 1000 × 2800 px einstellen
- Vorlagen-Illustrationen als Ebenen importieren.
- Ebenen konsistent benennen
- PNG mit Transparenz exportieren
- Datei optional in Illustrator prüfen
- Dateinamen an die Konvention anpassen

> **Allgemeiner wichtiger Hinweis:** Auch beim Export aus iPad-Apps muss immer die komplette Arbeitsfläche mit transparenter Umgebung exportiert werden, damit jede PNG-Ebene dieselben Maße hat.

---

### 5.10.9 Bereitgestellte Beispieldateien

Für Adobe Illustrator:
- KITE_Character_Example.ai
- KITE_Eyes.ai
- KITE_Faces.ai

Für eine Zeichen-App:
- KITE_Character_Accessoires.png
- KITE_Character_Hands.png
- KITE_Character_Clothes.png
- KITE_Character_Hair.png
- KITE_Character_Eyes.png
- KITE_Character_Face.png
- KITE_Character_Head1.png
- KITE_Character_Head2.png

<img width="493" height="600" alt="grafik" src="https://github.com/user-attachments/assets/42055efd-8360-42f8-955f-0ab7fbfd6541" />

_Abbildung: Adobe Illustrator Beispieldatei, Kopfform 2, Hautfarbe c für Kopf und Hände, starke Augenbrauen._

---

## 5.11 UI-Elemente und Designvorgaben

Dieser Abschnitt definiert die grundlegenden visuellen Gestaltungsrichtlinien für die KITE-Anwendung. Ziel ist es, ein konsistentes, zugängliches und ansprechendes Benutzer\*innenerlebnis sicherzustellen.

### 5.11.1 Typografie

Eine einheitliche Typografie ist entscheidend für die Lesbarkeit und die visuelle Hierarchie der Anwendung.

#### Hauptschriftart

Als primäre Schriftart wird **Lato** in verschiedenen Schnitten verwendet. Die Verwendung von SDF (Signed Distance Field) Assets sorgt für eine scharfe und skalierbare Textdarstellung in der Unity-Umgebung.

- **Verwendete Schriftschnitte:**
    - `Lato-Regular SDF`
    - `Lato-Bold SDF`
    - `Lato-Italic SDF`

Download:\
https://fonts.google.com/specimen/Lato

#### Schriftgrößen

Die Schriftgrößen sind hierarchisch strukturiert. Die angegebenen Werte sind die Standardgrößen, die in der Anwendung verwendet werden.

| Element | Schriftgröße (Standard) | Hinweise |  |
|---------|-------------------------|----------|--|
| Überschriften | 50px | z. B. Haupttitel | Großbuchstaben, zentriert, fett |
| Sub-Headlines | 45px | z. B. Titel in der Wissensbasis | Gemischte Schreibweise, zentriert, fett |
| Zwischenüberschriften | 35px | z. B. in Akkordeon-Menü oder als Abschnittsüberschrift | Gemischte Schreibweise, linksbündig, fett |
| Text (Fließtext) | 35px | z. B. Dialoge, Wissensbasis, Feedback | linksbündig, regular |
| Buttons | 30px | Alle rechteckigen Buttons | Großbuchstaben, zentriert, fett |
| Buttons | 38px | Novel-Kacheln | zentriert, fett |
| Buttons | 4038px | Archiv-Dropdown| linksbündig, fett |

> **Hinweis:** Die Größe des Fließtextes kann von den Nutzer\*innen in den Einstellungen angepasst werden, wie in [3.7.2 Schriftgröße anpassen](#372-schriftgr%C3%B6%C3%9Fe-anpassen) beschrieben.
>
> Bitte den fetten Schnitt der Schrift verwenden, und nicht über den Button des Textemenüs in Unity künstlich fetten.

<img width="337" height="600" alt="grafik" src="https://github.com/user-attachments/assets/3532b398-950b-4a03-bef2-4bd2a7002fd4" />

---

### 5.11.2 Farben

#### **Grundfarben**

<table>
<tr>
<th>Name</th>
<th>

**Funktion**
</th>
<th>Hexcode</th>
</tr>
<tr>
<td>Nachtblau</td>
<td>

Primäre Textfarbe (Überschriften, Fließtext)

Footermenü
</td>
<td>#0D1A2D</td>
</tr>
<tr>
<td>Dunkelblau</td>
<td>Buttonflächen</td>
<td>#14305D</td>
</tr>
<tr>
<td>Hellorange</td>
<td>Hervorhebungen, Hintergründe</td>
<td>#F5944E</td>
</tr>
<tr>
<td>Dunkelorange</td>
<td>Interaktionssignale (Counter, Lesezeichen)</td>
<td>#D04C03</td>
</tr>
<tr>
<td>Weiß</td>
<td>Text auf dunklen Flächen</td>
<td>#FFFFFF</td>
</tr>
</table>

#### **Novel-spezifische Farben**

Jede Novel besitzt eine **eigene definierte Farbidentität**.\
Diese Farbe wird verwendet für:

* Novel-Kachel im Novel-Auswahlraum
* Buttons innerhalb der Novel
* Popup-Hintergründe
* Markierungen wie Lesezeichen/Counter

| Name | Funktion | Hexcode |
|------|----------|---------|
| Grasgrün | Eltern informieren, Fläche | #25650E |
| Grasgrün hell | Eltern informieren, Kontur | #4C9A30 |
| Petrol | Honorar verhandeln, Fläche | #11454A |
| Petrol hell | Honorar verhandeln, Kontur | #27727F |
| Herbstgrün | Investor überzeugen, Fläche | #35481A |
| Herbstgrün hell | Investor überzeugen, Kontur | #3D8229 |
| Nachtblau | Kredit beantragen, Fläche | #0E1A2D |
| Nachtblau hell | Kredit beantragen, Kontur | #234169 |
| Violett | Mit Notarin telefonieren, Fläche | #2C144D |
| Violett hell | Mit Notarin telefonieren, Kontur | #63458D |
| Pflaume | Interview abklären, Fläche | #4E2350 |
| Pflaume hell | Interview abklären, Kontur | #7E3B81 |
| Beere | Büro anmieten, Fläche | #640342 |
| Beere hell | Büro anmieten, Kontur | #A52779 |
| Rot | Mehr zu KITE, Fläche | #AA1C02 |
| Dunkelorange | Mehr zu KITE, Kontur | #D04C03 |

<img width="482" height="1032" alt="grafik" src="https://github.com/user-attachments/assets/70c2ff47-2073-43ac-aaeb-760616a1e93b" />

#### **Hintergrundverläufe**

Für einige Szenen wie Wissen, Archiv oder Einstellungen gibt es helle Verläufe als Hintergrund. Für den Start-/Ladebildschirm gibt es einen dunkelblauen Verlauf als Hintergrund:

* hellblauer linearer Verlauf (#DDEDFF zu #EFF5ED)
* dunkelblauer linearer Verlauf (#0D1A2D zu #14305D)

> #### **Hinweise**
>
> * Orange niemals als Farbe für Mengentext verwenden, nur für Links oder Hervorhebungen.
> * Negative Textdarstellung (hell auf dunkel) nur bei ausreichender Schriftgröße und Zeilenabstand.

### 5.11.3 Icons und Grafiken

#### **Icons für Rubriken im Footer-Menü im Novel-Auswahlraum**

* Icons + Beschriftung
* **Aktiv:** Weiß
* **Inaktiv:** Weiß mit 70 % Transparenz (wirken durch dunklen Hinterund dadurch grau)
* flächiger Stil, keine Konturen

<img width="374" height="57" alt="Bildschirmfoto" src="https://github.com/user-attachments/assets/ad497cd1-181e-48c9-b836-da613e562f37" />

#### Header-Grafiken für Rubriken

Diese sind vergrößerte Versionen der Icons, die als dekoratives Element ausgearbeitet wurden und zur visuellen Orientierung dienen.

* nach rechts oben leicht Versetzte Kontur, Farbgebung: #79004F
* Radiale Verlaufsfläche, Farbgebung: #D04C03-#F5944E

| Rubrik | Header-Grafik |
|--------|--------------|
| Spiel-Archiv | <img width="88" height="88" alt="Spiel-Archiv" src="https://github.com/user-attachments/assets/5b634c80-0d43-4d3a-bafa-2eb471264401" /> |
| Gemerkte Novels | <img width="89" height="89" alt="Icon-Favoriten" src="https://github.com/user-attachments/assets/39637418-b822-44a9-b086-f5920d0978d8" /> |
| Weiterführende Links | <img width="90" height="90" alt="Icon-Linkliste" src="https://github.com/user-attachments/assets/4207f198-9f56-4973-8cd9-649428b9a0a3" /> |
| Wissen | <img width="83" height="83" alt="Icon-Wissen" src="https://github.com/user-attachments/assets/cb10c18f-aab2-490c-b580-adc287cdd026" /> |
| Rechtliche Informationen | <img width="84" height="84" alt="legal-icon-big" src="https://github.com/user-attachments/assets/2f384c2d-5563-4a01-9318-a94eebb72bc0" /> |
| Einstellungen | <img width="93" height="93" alt="Icon-Settings" src="https://github.com/user-attachments/assets/3d3e94aa-757d-412e-9381-7ff4b683b81c" /> |

### 5.11.4 Panorama erstellen für Novel-Auswahlraum

Der Novel-Auswahlraum ist der zentrale Navigations-Hub der Anwendung.\
Die technische Umsetzung findet sich in **[6.4 Die `FoundersBubbleScene`: Der Novel-Auswahlraum](#64-die-foundersbubblescene-der-novel-auswahlraum)**.

Panorama und Gebäudestruktur sind unabhängig editierbar und ermöglichen eine deutliche Anpassung von Stil, Atmosphäre und thematischem Kontext der App. Panorama und Mittelebene müssen gleich groß sein. Je nach Menge der Novels im Novel-Auswahlraum braucht es ein längeres Panorama.

#### **Panorama-Hintergrund**

* breite Landschafts- oder Raumdarstellung
* Pixelmaße 5400×1920 px

#### **Mittelebene: futuristische Gitterstruktur**

* halbtransparent
* erzeugt Raumtiefe
* trennt Panorama und UI-Bereich visuell
* Pixelmaße 5400×1920 px

| <img width="900" height="320" alt="Panorama_5400_x_1920_gesamt" src="https://github.com/user-attachments/assets/38aa59bb-9774-4a40-a291-21297a1d4630" /> |
|--------------------------------------------------------------------------------------------------------------|
| <img width="900" height="320" alt="Panorama_Landschaft_bearbeitet" src="https://github.com/user-attachments/assets/a2870d15-37d5-4e97-a37b-d6542259b8c1" /> |

#### **UI-Ebene: Kachel-Buttons**

* horizontale Scroll-Leiste
* jede Novel besitzt eine eindeutige **Farbidentität**
* Popup-Farben entsprechen derselben Novel-Farbe
* Novel-Titel zentriert, max. zwei Zeilen
* ausreichend Platz für Lesezeichen-Symbol und Counter

#### **Interaktionselemente**

* **Lesezeichen:** dunkelorange
* **Counter:** dunkelorange

#### **Scroll-Verhalten**

* weiches Abfedern am Ende des Scroll-Bereichs
* klare visuelle Orientierung

### 5.11.5 Hintergründe für Novels erstellen

* Maße für Novel-Hintergründe: 1720 × 3728 px
* Einfache Verläufe mit räumlicher Wirkung, ergänzt mit Details wie Regalen, Fenstern, oder Pflanzen.
* Nicht zu detailreich, damit der Fokus auf dem Character bleibt und die Dialoge gut lesbar bleiben.

<table>
<tr>
<th>

<img width="277" height="600" alt="Hintergrund_Novel" src="https://github.com/user-attachments/assets/59daa1ee-f8cb-4843-aa89-cb54ec602720" />
</th>
<th>

<img width="277" height="600" alt="Büro" src="https://github.com/user-attachments/assets/a6a043cf-00d0-4872-845f-e516d853a07b" />
</th>
<td>

<img width="277" height="600" alt="Wand und Fenster" src="https://github.com/user-attachments/assets/56892006-a6c4-4fb7-a884-3f85e0205070" />
</td>
</tr>
<tr>
<th></th>
<th></th>
<td></td>
</tr>
</table>

### 5.11.6 Hintergrund der `FoundersBubbleScene` tauschen

Der Hintergrund im Novel-Auswahlraum (der `FoundersBubbleScene`) besteht aus zwei Ebenen, die für einen Parallax-Effekt sorgen: dem Panorama-Hintergrund und einer Gitter-Mittelebene. Beide können ausgetauscht werden, um das visuelle Thema der Anwendung zu ändern.

**Vorgehen in Unity:**

1. **Szene öffnen:** Navigieren Sie im **Project-Fenster** zu **Assets/_Scenes/** und öffnen Sie die Szene `FounderBubbleScene`.
2. **Hintergrund-Objekte finden:** Suchen Sie in der **Hierarchy** der Szene die folgenden GameObjects:
    * Für das Panorama: `Canvas > ParallaxLayer > PanoramaLayerParent > PanoramaLayer`
    * Für die Gitter-Ebene: `Canvas > ParallaxLayer > MiddleLayerParent > MiddleLayer`
3. **Bilder austauschen:**
    * Wählen Sie das `PanoramaLayer`-Objekt aus. Ziehen Sie im **Inspector**-Fenster Ihr neues Panoramabild (als Sprite) in das Feld `Source Image` der `Image`-Komponente.
    * Wählen Sie das **MiddleLayer**-Objekt aus. Tauschen Sie hier ebenfalls das Bild im `Source Image`-Feld aus.
4. **Speichern:** Speichern Sie die Szene (`File > Save`) und das Projekt (`File > Save Project`).

> **Wichtiger Hinweis:** Achten Sie darauf, dass die neuen Bilder die korrekten Dimensionen haben, um Skalierungs- und Parallax-Probleme zu vermeiden. Die empfohlenen Maße (standardmäßig 5400×1920 px) finden Sie in [5.11.4 Panorama erstellen für Novel-Auswahlraum](#5114-panorama-erstellen-f%C3%BCr-novel-auswahlraum).

### 5.11.7 Button-Grafiken und 9-Slicing

Ein 9-Sliced Sprite ist eine 2D-Grafik, die in Unity in ein 3x3-Gitter unterteilt wird. Diese Technik löst das Problem, dass Bilder mit Ecken oder Rändern beim Skalieren unschön gestreckt werden.

#### Was ist ein 9-Sliced Sprite?

Ein 9-Sliced Sprite ist eine 2D-Grafik, die in Unity in ein 3x3-Gitter unterteilt wird. Diese Technik löst das Problem, dass Bilder mit Ecken oder Rändern beim Skalieren unschön gestreckt werden.

Die neun Bereiche verhalten sich dabei wie folgt:
* **Die 4 Ecken:** Bleiben immer in ihrer Originalgröße erhalten.
* **Die 4 Kanten:** Werden nur in eine Richtung gestreckt (oben/unten horizontal, links/rechts vertikal).
* **Die Mitte:** Wird in beide Richtungen gestreckt, um die Fläche zu füllen.
  Das Ergebnis ist ein UI-Element, dessen Ecken immer perfekt scharf bleiben, egal wie groß es ist. In Unity kann diese Aufteilung im Sprite Editor eingesehen und bearbeitet werden, wo sie durch grüne Linien visualisiert wird.

1. **Button mit Rand (`Button(big).png`)** \
   Diese Grafik wird für Buttons verwendet, die nur einen sichtbaren Rand, aber keine eigene Hintergrundfüllung haben.
    * **Speicherort:** `Assets/_Images/Buttons/Button(big).png`
    * **Technische Umsetzung:** Als **9-Sliced Sprite** sorgt diese Technik dafür, dass beim Skalieren des Buttons nur die geraden Kanten des Rahmens gestreckt werden, während die abgerundeten Ecken ihre Form perfekt beibehalten.

2. **Gefüllte Fläche (`roundedarea.png`)** \
   Für Buttons oder Panels, die eine farbige Füllung mit abgerundeten Ecken benötigen, wird diese Grafik verwendet.
    * **Speicherort:** `Assets/_Images/UI/roundedarea.png`
    * **Technische Umsetzung:** Auch hier stellt das **9-Slicing** sicher, dass die Ecken bei jeder Größe scharf bleiben und nur die Kanten sowie die Mitte der Fläche zur Skalierung gestreckt werden.

---

# 6 Architektur und Implementierungsdetails

## 6.1 Erklärung des Scroll-Mechanismus in dem Novel-Auswahlraum

### 6.1.1 Grundlegendes Konzept

Der Novel-Auswahlraum verwendet einen **horizontalen ScrollRect** (`novelButtonsScrollRect`), in dem die Visual-Novel-Buttons in einer Reihe angeordnet sind. Die Buttons sind in einem **Zickzack-Muster** (zigzag) positioniert, um visuell interessanter zu wirken.

### 6.1.2 Hauptkomponenten des Scroll-Systems

#### 1. Layout-Setup

- Die Novel-Buttons werden in einem Container (`novelButtonsContainer`) platziert
- Ein `HorizontalLayoutGroup` organisiert die Buttons horizontal
- Dynamisches Padding sorgt dafür, dass der erste und letzte Button zentriert werden können
- Jeder Button wird mit einem `Positioner`-Component im Zickzack-Layout angeordnet (`yOffsetForZigzag = 100`)

#### 2. Automatisches Initial-Scrolling

Beim Start der Szene gibt es eine **automatische Scroll-Animation** (`PerformInitialScrolling()`):

- **Bei ungerader Button-Anzahl**: Scrollt zur mittleren Position, dann links, dann rechts, dann zurück zur Mitte
- **Bei gerader Button-Anzahl**: Scrollt zwischen den beiden mittleren Buttons hin und her
- Diese Animation dauert 1,5 Sekunden pro Scroll-Bewegung
- Die Animation kann durch **Benutzer\*innen-Eingaben unterbrochen** werden (Tastatur, Maus, Touch)

#### 3. Snap-to-Button Funktion

Wenn ein Novel-Button angeklickt wird (`OnNovelButton()`):

```csharp
// Der Kern-Mechanismus:
SnapToButton(buttonRect)
```

Dies bewirkt:

- **Berechnung der Zielposition**: Der angeklickte Button wird horizontal zentriert
- **Sanfte Animation**: Über `SmoothScrollToPosition()` wird eine Lerp-Animation durchgeführt
- **Dauer**: Standard 0,3 Sekunden (`scrollDuration`)
- **Skalierung**: Der angeklickte Button wird auf 110% vergrößert (Scale 1.1)

#### 4. Scroll-Positionsberechnung

Der wichtigste Teil der Berechnung:

```csharp
float buttonCenterXInContent = buttonRect.anchoredPosition.x;
float targetContentX = buttonCenterXInContent - (viewportWidth / 2);
float normalizedPosition = targetContentX / maxScrollableWidth;
```

- Die Position wird als **normalisierter Wert** (0-1) berechnet
- 0 = ganz links, 1 = ganz rechts
- Der Button wird genau in der Mitte des Viewports positioniert

#### 5. Benutzer\*innen-Unterbrechung

Das System erkennt Benutzer\*innen-Eingaben während des automatischen Scrollens: - Tastatureingaben (`Input.anyKey`) - Mausklicks (`Input.GetMouseButton`) - Touch-Eingaben (`Input.touchCount`)

Bei Erkennung wird das automatische Scrolling sofort gestoppt.

### 6.1.3 Visuelle Effekte

- **Ausgewählter Button**: Wird auf 110% vergrößert
- **Vorheriger Button**: Wird auf 100% zurückgesetzt
- **Padding**: Stellt sicher, dass Rand-Buttons vollständig zentriert werden können

### 6.1.4 Zusammenfassung

Das Scroll-System kombiniert:

1. Automatisches animiertes Initial-Scrolling beim Start
2. Manuelle Snap-to-Center-Funktion beim Klick auf Buttons
3. Sanfte Animationen mit konfigurierbarer Geschwindigkeit
4. Benutzer\*innen-Unterbrechung für bessere UX
5. Visuelles Feedback durch Skalierung

Das Ergebnis ist ein flüssiges, intuitives Scroll-Erlebnis, bei dem immer ein Button im Fokus steht.

---

## 6.2 Wie funktioniert das Spielen einer Visual Novel?

### 6.2.1 Übersicht

Das Spielen einer Visual Novel in KITE basiert auf einem **Event-System**, bei dem die Geschichte als Sequenz von Events abgespielt wird. Der `PlayNovelSceneController` ist der zentrale Controller, der den gesamten Ablauf steuert.

### 6.2.2 Hauptkomponenten

#### 1. VisualNovel – Die Datenstruktur

Eine `VisualNovel` enthält:
- **Metadaten**: ID, Titel, Beschreibung, Farben
- **novelEvents**: Liste aller Novel-Events
- **GlobalVariables**: Variablen für Entscheidungen und Spielzustand
- **playedPath**: Der von der spielenden Person gewählte Pfad durch die Novel
- **characters**: Liste der beteiligten Characters

#### 2. VisualNovelEvent - Einzelne Novel-Schritte

Jedes Event hat:
- **id**: Eindeutiger Identifier
- **nextId**: ID des nächsten Events
- **eventType**: Art des Events (siehe unten)
- **text**: Dialog-Text - **character**: Sprechender Character
- **waitForUserConfirmation**: Wartet auf Benutzer\*innen-Tap
- Weitere Attribute für Animationen, Audio, Character-Ausdrücke, etc.

#### 3. Event-Typen

Die Novels unterstützen verschiedene Event-Typen:

```csharp
- SetBackgroundEvent          // Hintergrund wechseln
- CharacterJoinEvent          // Character betritt Szene
- CharacterExitEvent          // Character verlässt Szene
- ShowMessageEvent            // Dialog anzeigen
- AddChoiceEvent              // Entscheidungsoption hinzufügen
- ShowChoicesEvent            // Auswahlmenü anzeigen
- EndNovelEvent               // Novel beenden
- PlaySoundEvent              // Sound abspielen
- PlayAnimationEvent          // Animation abspielen
- GptPromptEvent              // KI-Interaktion (GPT)
- SavePersistentEvent         // Spielstand speichern
- MarkBiasEvent               // Bias markieren (für Analyse)
- SaveVariableEvent           // Variable speichern
- AddFeedbackEvent            // Feedback hinzufügen
```

### 6.2.3 Der Spielablauf

#### Initialisierung (`Start()` / `Initialize()`)

1. **Audio laden**: Alle Audio-Clips für die Novel werden geladen
2. **Novel-Events laden**: Events werden in ein Dictionary geladen
3. **Character-Mappings**: Verbindung zwischen Character-Namen und Prefabs
4. **UI Setup**: Buttons, Viewport, Scroll-Views werden konfiguriert
5. **Save-Game-Check**: Prüft, ob ein gespeicherter Spielstand existiert

#### Event-Abspielen (`PlayNextEvent()`)

Der zentrale Game-Loop funktioniert so:

```csharp
1. Nächstes Event laden (basierend auf nextEventToPlay)
2. Event-Typ bestimmen
3. Entsprechende Handler-Methode aufrufen:
   - HandlePlaySoundEvent()
   - HandlePlayAnimationEvent()
   - HandleGptPromptEvent()
   - HandleSavePersistentEvent()
   - etc.
4. Event-History aktualisieren
5. Auf Bestätigung warten (wenn waitForUserConfirmation = true)
```

#### Benutzer\*innen-Interaktion (`OnConfirm()`)

Wenn der\*die Spieler\*in auf den Bildschirm tippt:

1. **Text-to-Speech abbrechen** (falls aktiv)
2. **Touch-Events verarbeiten** (z. B. auf Bilder tippen)
3. **Typing-Animation überspringen** (falls gerade Text getippt wird)
4. **Nächstes Event starten** (wenn bereit)

#### Auswahlmöglichkeiten

Bei Entscheidungen:

1. `AddChoiceEvent` sammelt Optionen
2. `ShowChoicesEvent` zeigt die Auswahl an
3. Spieler\*in wählt eine Option
4. `SetNextEvent(id)` setzt das nächste Event basierend auf der Wahl
5. Novel verzweigt entsprechend

#### Speichern & Laden

**Speichern** (`SavePersistentEvent`):

- Aktuelle Event-ID
- Spieler\*in-Pfad (playThroughHistory)
- Character-Zustände (Aussehen, Ausdrücke)
- Globale Variablen
- GUI-Zustand (Chat-Nachrichten)

**Laden** (`ResumeFromSavedState()`):

- Save-Game wird geladen
- Event wird wiederhergestellt
- GUI wird rekonstruiert
- Characters werden wiederhergestellt
- Spiel läuft ab dem gespeicherten Punkt weiter

#### Chat-Darstellung

Die Dialoge werden als **Chat-Nachrichten** dargestellt:

- `ConversationContentGuiController` verwaltet die Chat-Bubbles
- `ChatScrollView` scrollt automatisch nach unten
- **Typewriter-Effekt**: Text wird buchstabenweise angezeigt
- Text-to-Speech liest Dialoge vor (optional)

#### Characters & Visuals

- **NovelImageController**: Verwaltet Character-Sprites
- **Character-Ausdrücke**: Verschiedene Gesichtsausdrücke (faceSpriteId)
- **Animationen**: Characters können animiert werden
- **Hintergründe**: Wechselnde Hintergrundszenen

### 6.2.4 Zusammenfassung des Ablaufs

```
1. Novel wird geladen
   ↓
2. Erstes Event wird gestartet
   ↓
3. Event wird verarbeitet (z. B. Dialog anzeigen)
   ↓
4. Warten auf Benutzer\*in-Bestätigung
   ↓
5. Spieler\*in tippt → OnConfirm()
   ↓
6. Nächstes Event wird geladen
   ↓
7. Zurück zu Schritt 3 (Loop)
   ↓
8. EndNovelEvent → Novel beendet
```

### 6.2.5 Besondere Features

#### KI-Integration (GPT-Events)

- GPT generiert Antworten basierend auf Prompts
- Antworten werden in die Novel integriert

#### Bias-Tracking (MarkBiasEvent)

- Diskriminierende Muster werden markiert
- Für spätere Analyse und Feedback

#### Feedback-System

- Am Ende gibt es Feedback zu Entscheidungen
- Reflexion über diskriminierende Interaktionen

---

## 6.3 Wie funktioniert das Speichern und Laden?

Das Speichern und Laden in der Visual Novel ist so konzipiert, dass der\*die Spieler\*in jederzeit eine Pause einlegen und nahtlos an derselben Stelle weiterspielen kann. Der Prozess wird durch den `PlayNovelSceneController` gesteuert und nutzt eine dedizierte Datenstruktur namens `NovelSaveData`.

### 6.3.1 Der Speicherprozess

#### Auslöser des Speicherns

Das Speichern wird nicht manuell von der spielenden Person, sondern **event-basiert** durch ein `SavePersistentEvent` in der Novel-Sequenz ausgelöst. Der\*die Entwickler\*in der Novel legt also fest, an welchen Stellen ein Speicherpunkt sinnvoll ist (z. B. nach wichtigen Entscheidungen oder am Ende eines Kapitels).

#### Was wird gespeichert?

Wenn ein `SavePersistentEvent` auftritt, wird die Methode `HandleSavePersistentEvent` aufgerufen. Diese sammelt den gesamten aktuellen Zustand der Novel und fasst ihn in einem `NovelSaveData`-Objekt zusammen. Dieses Objekt enthält alle Informationen, die zur vollständigen Wiederherstellung des Spiels notwendig sind:

- **Aktueller Spielpunkt**: Die ID des nächsten Events (`currentEventId`), das abgespielt werden würde.
- **Dialog- und Event-Verlauf**:
    - `playThroughHistory`: Die komplette bisherige Dialoghistorie (wer was gesagt hat).
    - `eventHistory`: Eine Liste aller bereits ausgeführten Events.
- **Zustand von Entscheidungen**:
    - `optionsId`: Die IDs der letzten angezeigten Auswahlmöglichkeiten.
    - `optionCount`: Die Anzahl der Optionen bei der letzten Auswahl.
- **Visueller Zustand der Characters**:
    - `CharacterPrefabData`: Der komplette Look der Characters, inklusive gewählter Kleidung, Frisur, Hautfarbe etc.
    - `CharacterExpressions`: Der aktuelle Gesichtsausdruck jedes Characters (z. B. fröhlich, wütend).
- **Globale Variablen**: Alle Variablen, die während des Spiels gesetzt wurden, um den Novel-Fortschritt und getroffene Entscheidungen zu verfolgen.

Dieses `NovelSaveData`-Objekt wird anschließend über den `SaveLoadManager` serialisiert und auf dem Gerät der spielenden Person gespeichert.

### 6.3.2 Der Ladevorgang

#### Prüfung beim Start

1. **Save-Game-Check**: Wenn eine Novel gestartet wird, ruft die `Initialize()`-Methode die Funktion `CheckForSavegame()` auf.
2. **Prüfung**: Diese prüft mittels `GameManager.Instance.HasSavedProgress(novelId)`, ob für die aktuelle Novel-ID bereits ein Spielstand existiert.
3. **Dialogbox**: Falls ja, wird eine Dialogbox (`HintForSavegameMessageBox`) angezeigt, die die spielende Person fragt, ob sie vom letzten Speicherpunkt fortsetzen möchte.

#### Wiederherstellung des Spielzustands (`ResumeFromSavedState`)

Wenn der\*die Spieler\*in zustimmt, wird die Methode `ResumeFromSavedState` ausgeführt, die den Ladevorgang einleitet:

1. **Laden der Daten**: Der `SaveLoadManager.Load(novelId)` lädt das `NovelSaveData`-Objekt aus dem Speicher.
2. **Wiederherstellung des Zustands**:
    - Der `nextEventToPlay` wird auf die gespeicherte `currentEventId` gesetzt.
    - Die Verläufe (`playThroughHistory`, `eventHistory`) und die Zustände der Entscheidungen werden aus den geladenen Daten wiederhergestellt.
    - **GUI-Rekonstruktion**: Die Methode `conversationContent.ReconstructGuiContent()` baut die gesamte Chat-Oberfläche aus der `playThroughHistory` neu auf, sodass der bisherige Dialog wieder sichtbar ist.
    - **Characters wiederherstellen**: Die Characters werden mit ihrem gespeicherten Aussehen (`ApplyCharacterData`) und Gesichtsausdruck (`RestoreCharacterExpressions`) neu in die Szene geladen.
    - Alle UI-Elemente werden reaktiviert.
3. **Fortsetzen des Spiels**: Schließlich wird `StartCoroutine(PlayNextEvent())` aufgerufen, und die Novel läuft exakt ab dem Punkt weiter, an dem sie gespeichert wurde.

### 6.3.3 Neustart der Novel

Wenn der\*die Spieler\*in sich entscheidet, die Novel neu zu starten (`RestartNovel`), wird der `SaveLoadManager` angewiesen, den zur Novel gehörenden Spielstand (`SaveLoadManager.DeleteNovelSaveData(...)`) zu löschen. Danach wird die Novel vom allerersten Event gestartet, als ob sie zum ersten Mal gespielt würde.

### 6.3.4 Zusammenfassung des Ablaufs

```
Spieler\*in startet eine Novel
   ↓
CheckForSavegame() prüft, ob ein Save-Game existiert
   │
   ├─ JA: Frage "Fortsetzen?"
   │   ├─ JA: ResumeFromSavedState() → Lade Daten, stelle Szene & UI wieder her
   │   └─ NEIN: RestartNovel() → Lösche Save-Game, starte von vorn
   │
   └─ NEIN: Starte von vorn
       ↓
Spiel läuft, bis ein SavePersistentEvent kommt
   ↓
HandleSavePersistentEvent() → Sammle aktuellen Zustand (Event-ID, History, Characters, Vars)
   ↓
SaveLoadManager speichert das NovelSaveData-Objekt
```

Dieses System stellt sicher, dass der Spielfortschritt robust gesichert wird und der\*die Spieler\*in ein unterbrechungsfreies Erlebnis hat.

---

## 6.4 Die `FoundersBubbleScene`: Der Novel-Auswahlraum

Der Novel-Auswahlraum heißt im Code `FoundersBubbleScene` und ist die Hauptszene der Anwendung, von der aus die Nutzer\*innen alle zentralen Inhalte erreichen. Sie dient als interaktiver Startbildschirm nach der Einführungs-Novel und ermöglicht den Zugriff auf alle Visual Novels, die Wissensbasis, das Archiv und weitere Funktionen.

### 6.4.1 Verantwortlichkeiten des `FounderBubbleSceneController`

Der `FounderBubbleSceneController` ist das Herzstück dieser Szene und steuert die gesamte Logik:

1.  **Laden der Novels:**
    *   Beim Start der Szene liest der Controller die Datei `Assets/_novels_twee/list_of_novels.txt`.
    *   Für jeden Eintrag in dieser Liste lädt er die zugehörigen Metadaten aus der `novels.json` (die beim Importprozess erstellt wurde).

2.  **Instanziierung der Novel-Buttons:**
    *   Für jede geladene Novel wird dynamisch ein Button-Prefab (`NovelButtonPrefab`) im horizontalen Scroll-Container (`novelButtonsContainer`) erstellt.
    *   Der Controller füllt jeden Button mit den spezifischen Informationen aus den Metadaten:
        *   **Titel:** Der Name der Novel.
        *   **Farbschema:** Die Hintergrundfarbe des Buttons (`novelColor`) und des Rahmens (`novelFrameColor`) werden gesetzt, um jeder Novel ein eigenes visuelles Thema zu geben.
        *   **Klick-Event:** Dem Button wird eine Funktion zugewiesen, die beim Anklicken die entsprechende Novel startet.

3.  **Steuerung des Scroll-Verhaltens:**
    *   Der Controller orchestriert den komplexen Scroll- und „Snap-to-Button“-Mechanismus, der in 6.1 Erklärung des Scroll-Mechanismus in dem Novel-Auswahlraum detailliert beschrieben ist. Er sorgt für die initiale Scroll-Animation und das Zentrieren des ausgewählten Buttons.

### 6.4.2 Aufbau der UI-Komponenten

Die Szene ist modular aus wiederverwendbaren UI-Prefabs aufgebaut.

*   **Header-Prefab:**
    *   **Zweck:** Beinhaltet die globale, übergeordnete Navigation, die von fast jeder Szene aus erreichbar ist.
    *   **Struktur:** Enthält in der Regel zwei Haupt-Buttons:
        *   **Einstellungs-Button (Zahnrad):** Öffnet das Einstellungsmenü für Barrierefreiheit (Schriftgröße, Audio).
        *   **Rechtsinformations-Button (Paragraph):** Führt zur Szene mit Impressum, Datenschutz und Nutzungsbedingungen.
    *   **Erweiterung:** Um einen neuen Button hinzuzufügen, muss das Header-Prefab bearbeitet und ein neuer UI-Button mit entsprechender Logik im zugehörigen `HeaderController`-Skript verankert werden.

*   **Footer-Prefab:**
    *   **Zweck:** Bietet den Schnellzugriff auf die Kerninhalte der App.
    *   **Struktur:** Besteht aus einer Button-Leiste mit Icons für:
        *   **Archiv:** Zeigt abgeschlossene Novels und deren Feedbacks.
        *   **Wissen:** Öffnet die Wissensbasis mit Erklärungen zu den Biases.
        *   **Gemerkt:** Zeigt eine Liste der von der spielenden Person favorisierten Novels.
        *   **Links:** Führt zu einer Seite mit weiterführenden externen Ressourcen.
    *   **Erweiterung:** Ein neuer Menüpunkt kann durch Duplizieren eines bestehenden Buttons im Footer-Prefab und Anpassung von Icon, Text und der `OnClick()`-Funktion im `FooterController` hinzugefügt werden.

---

## 6.5 Die `MainMenuScene`: Der Einstiegspunkt der Anwendung

Die `MainMenuScene` ist die erste Szene, die ein\*e Nutzer\*in beim ersten Start der Anwendung sieht. Ihre Hauptaufgabe ist die Anzeige der rechtlichen Hinweise und das Einholen der Zustimmung, bevor die eigentliche Anwendung zugänglich gemacht wird.

### 6.5.1 Verantwortlichkeiten des `MainMenuSceneController`

Der `MainMenuSceneController` steuert den gesamten Onboarding-Prozess:

1.  **Laden der Rechtstexte:**
    *   Der Controller lädt die Inhalte für die Nutzungsbedingungen und die Datenschutzerklärung aus den Textdateien im `Assets/Resources`-Ordner (`TermsOfUse.txt`, `PrivacyPolicy.txt`).
    *   Diese Texte werden in den dafür vorgesehenen UI-Textfeldern der Szene angezeigt.

2.  **Verwaltung der Zustimmung:**
    *   Der „Start“-Button ist initial deaktiviert.
    *   Der Controller überwacht die Checkboxen für die Zustimmung zu den Nutzungsbedingungen und der Datenschutzerklärung.
    *   Erst wenn beide Checkboxen aktiviert sind, wird der „Start“-Button freigeschaltet.

### 6.5.2 Aufbau der Szene

Die Szene ist einfach gehalten und fokussiert sich auf die rechtlichen Aspekte:

*   **Hintergrundgrafik:** Zeigt das Logo und die visuelle Identität der App.
*   **UI-Panel:** Ein zentrales Panel enthält:
    *   **ScrollView für Rechtstexte:** Zwei separate, scrollbare Textfelder für die Anzeige der Nutzungsbedingungen und der Datenschutzerklärung.
    *   **Checkboxen:** Zwei UI-Checkboxen für die explizite Zustimmung.
    *   **Start-Button:** Der Button, der den Übergang zur nächsten Szene auslöst.

Dieses Design stellt sicher, dass die rechtlichen Anforderungen erfüllt werden, bevor der\*die Nutzer\*in mit den Inhalten der App interagiert.

---

## 6.6 Die `FeedbackScene`: Darstellung der Analyse

Die `FeedbackScene` hat die alleinige Aufgabe, das nach Abschluss einer Visual Novel generierte Feedback anzuzeigen. Sie ist als Endpunkt des Spieldurchlaufs konzipiert und dient der Reflexion.

### 6.6.1 Verantwortlichkeiten des `FeedbackSceneController`

Der `FeedbackSceneController` ist für die Entgegennahme, das Anfordern und die Darstellung der Feedback-Daten zuständig:

1.  **Empfangen und Anfordern der Feedback-Daten:**
    *   Beim Start der Szene holt sich der Controller das `VisualNovel`-Objekt der gerade beendeten Novel vom `PlayManager`.
    *   Er prüft, ob in diesem Objekt bereits ein Feedback-Text (`novelToPlay.feedback`) existiert.
    *   **Falls kein Feedback vorhanden ist:** Der `FeedbackSceneController` übernimmt die Verantwortung, das Feedback selbst anzufordern. Er instanziiert einen `GetCompletionServerCall`, sendet den Spieldialog an das Backend und zeigt währenddessen eine Ladeanimation an.
    *   **Falls bereits Feedback vorhanden ist** (z. B. wenn die Szene aus dem Archiv aufgerufen wird): Der Controller überspringt die Server-Anfrage und geht direkt zur Anzeige über.

2.  **Rendern des Feedbacks:**
    *   Sobald das Feedback verfügbar ist (entweder sofort oder nach erfolgreicher Server-Antwort), nimmt der Controller den Text und weist ihn einer `TextMeshPro`-Textkomponente zu, die sich innerhalb eines `ScrollView`-UI-Elements befindet.
    *   Nach erfolgreichem Laden des Feedbacks vom Server wird die Ladeanimation ausgeblendet und der finale Text angezeigt.

3.  **Steuerung der Navigation:**
    *   Die Szene enthält einen „Zurück zur Bubble“-Button.
    *   Der `FeedbackSceneController` behandelt den Klick auf diesen Button und löst den Ladevorgang der `FoundersBubbleScene` aus, sodass der\*die Nutzer\*in eine neue Novel auswählen kann.

### 6.6.2 Aufbau der Szene

Die Szene ist bewusst minimalistisch gestaltet, um den Fokus vollständig auf den Feedback-Text zu lenken:

*   **UI-Panel:** Ein großes Panel, das den größten Teil des Bildschirms einnimmt.
*   **ScrollView:** Ermöglicht das Scrollen durch den Feedback-Text.
    *   **TextMeshPro-Textfeld:** Das UI-Element, das den eigentlichen Text anzeigt. Es ist für Rich-Text-Formatierungen (z. B. Fettungen, Farben) konfiguriert, um wichtige Teile des Feedbacks hervorheben zu können.
*   **Navigations-Button:** Ein einzelner Button am unteren Rand des Panels, um zur `FoundersBubbleScene` zurückzukehren.

---

# Anlage

## A.1 Repository klonen

### Voraussetzungen

* Git ist installiert und verfügbar (siehe [4.0 Voraussetzungen & Installationen](#40-voraussetzungen--installationen)).
* Zugriff auf das Git-Repository (öffentlich oder mit Account + Berechtigungen).

---

### Repository-URL kopieren

1. Gehen Sie auf GitHub zum gewünschten Repository.
2. Klicken Sie auf **„Clone“**.
3. Wählen Sie **HTTPS** oder **SSH**.

---

### Repository klonen

Öffnen Sie ein Terminal und navigieren Sie in den Zielordner:

```bash
cd /pfad/zum/ordner
```

Dann klonen:

**HTTPS:**

```bash
git clone https://github.com/username/repo.git
```

**SSH:**

```bash
git clone git@github.com:username/repo.git
```

### In das Repository wechseln

```bash
cd repo
```

> `repo` = Name des geklonten Ordners

---

### Überprüfen der Remote-URL

```bash
git remote -v
```

* Zeigt die URL für `origin` an (Quelle des Repositorys)

---

### Branches ansehen und wechseln

Alle Branches anzeigen:

```bash
git branch -a
```

Zu einem Branch wechseln:

```bash
git checkout branchname
```

---

### Branch-Übersicht und Hinweise zum Deployment

* **Main** – produktiver Stand für Deployment
* **Develop** – Integrationsstand für Tests/Staging
* **Standalone** – dedizierte Variation/Distribution

**Wichtig:**\
Beim Deployment immer auf den **richtigen Branch** achten!\
Änderungen an Inhalten müssen an allen referenzierten Stellen (Menüs, Archiv, Favoriten, Mapping) vollständig eingetragen sein.

---

Jetzt haben Sie das Repository lokal und können Änderungen vornehmen, commits erstellen und (falls Sie Schreibrechte haben) pushen.

---

## A.2 Entwicklungsumgebung und verwendete Tools

### Überblick

Die Entwicklungsumgebung besteht aus mehreren spezialisierten Tools, die unterschiedliche Teile des Projekts abdecken. Während **Unity und Rider** primär für die App-Entwicklung eingesetzt werden, dienen **IntelliJ IDEA** und **PuTTY/FileZilla** der Arbeit am Backend. **Twinery** wird zur Erstellung und Pflege der Novels (Visual Novels) verwendet.

| Bereich | Tool | Zweck |
| :--- | :--- | :--- |
| Versionsverwaltung | **Git** | Code-Hosting, Merge Requests, CI |
| App-Entwicklung | **Unity, Rider** | C#-Entwicklung |
| Backend | **IntelliJ IDEA** | Java-Entwicklung, API-Server |
| Novel-Design | **Twinery** | Erstellen von Narrativen |
| Serverzugriff | **PuTTY, FileZilla** | SSH/SFTP-Verbindungen zum Backend |
| Webfrontend | **VS Code** | Bearbeitung von `index.html` und GitHub Pages |

---

### Installation & Setup

#### Git

- **Zweck**: Versionsverwaltung, Issue-Tracking, Merge Requests
- **Installation**: **Git** ist notwendig, um das **Repository** lokal zu klonen und Änderungen zu verwalten
    - **Windows**: Download des Installers via [https://git-scm.com/downloads](https://git-scm.com/downloads)

**Git konfigurieren:**

```bash
git config --global user.name "Vorname Nachname"
git config --global user.email "name@beispiel.de"
```

**Repository klonen:** Siehe [**A.1 Repository klonen**](#a1-repository-klonen).

---

#### Unity

- **Zweck**: Engine für die App-Entwicklung
- **Download**: https://unity.com/download
- **Empfohlene Version**: _6000.2.7f2_
- **Installation**:
    1. Unity Hub installieren
    2. Passende Editor-Version hinzufügen
    3. Projektordner (`/UnityProject/`) öffnen

> **Hinweis**: Für Builds auf Android oder iOS müssen entsprechende Plattformmodule nachinstalliert werden (Unity Hub → \> Installs → Add Modules).

---

#### Rider (JetBrains)

- **Zweck**: Hauptentwicklungsumgebung für C# (Unity-Projekte)
- **Download**: https://www.jetbrains.com/rider/
- **Lizenz**: EDU / JetBrains-Account erforderlich
- **Setup**:
    1. Unity öffnen → Projekt auswählen
    2. Unter `Edit > Preferences > External Tools` **Rider** als Editor auswählen
    3. Projekt in Rider öffnen
    4. Plugin-Empfehlung: _Unity Support, Git Integration_

---

#### IntelliJ IDEA

- **Zweck**: Backend-Entwicklung (Java)
- **Download**: https://www.jetbrains.com/idea/
- **Setup**:
    1. Repository mit Backend-Code klonen
    2. Projekt in IntelliJ öffnen
    3. SDK auswählen (z. B. Java 17)
    4. Build-Tool prüfen (Maven oder Gradle)

---

#### Visual Studio Code

- **Verwendung**: `index.html` öffnen → Änderungen speichern → über GitHub Pages bereitstellen
- **Download**: https://code.visualstudio.com/
- **Installation**:
    - **Windows**: Download des Installers von der offiziellen Webseite.

---

#### Twinery

- **Zweck**: Erstellung interaktiver Novels (Twee-Dateien)
- **Download**: https://twinery.org/
- **Verwendung**:
    1. Browser-Version oder Desktop-App starten
    2. Neues Novel-Projekt anlegen
    3. Novel-Logik und Dialoge als Passagen erstellen
    4. Über das Menü „Build → Export As Twee“ \
       → Es wird eine Datei im Format .twee erzeugt (z. B. Eltern.twee)

Ablage unter `Assets/_novels_twee/[NovelName]/`

---

#### PuTTY

- **Zweck**: SSH-Verbindung zum Backend-Server
- **Download**: https://www.putty.org/
- **Verwendung**:
    - Hostname: `server.[domain].de`
    - Port: `22`
    - Verbindungstyp: `SSH`
    - Login-Daten über Admin
    - Nach Login können z. B. Logfiles eingesehen oder Backend-Dienste neu gestartet werden.

---

#### FileZilla

- **Zweck**: Dateiübertragung auf den Server (SFTP)
- **Download**: https://filezilla-project.org/
- **Verbindung**:
    - **Protokoll**: `SFTP - SSH File Transfer Protocol`
    - **Host**: `server.[domain].de`
    - **Port**: `22`
    - Zugangsdaten wie bei PuTTY

---

## A.3 Servereinrichtung und Konfigurierung von Backend und App

### Systemvorbereitung und Installation

#### Paketquellen aktualisieren & Sicherheitsupdates einspielen

```bash
sudo apt update && sudo apt upgrade -y
```

---

#### Benötigte Pakete installieren: Java, PostgreSQL

```bash
sudo apt install -y openjdk-17-jdk postgresql
```

> Optional: Eine Firewall kann bei Bedarf eingerichtet werden.

---

#### PostgreSQL einrichten

> Dieser Schritt ist nur erforderlich, wenn Feedbacks in einer Datenbank gespeichert werden sollen. Andernfalls kann dieser Abschnitt übersprungen werden.

1. Wechseln Sie in die PostgreSQL-Shell:

```bash
sudo -u postgres psql
```

2. Datenbank und Benutzer\*in anlegen (Namen und Passwort an die Werte in der `application.yaml` oder `.env`-Datei anpassen):

```sql
CREATE DATABASE appdb ENCODING 'UTF8';
CREATE USER appuser WITH ENCRYPTED PASSWORD 'starkes-passwort';
GRANT ALL PRIVILEGES ON DATABASE appdb TO appuser;
\q
```

---

#### Konfiguration über Umgebungsvariablen

1. Eine `.env`-Datei an:

```bash
sudo nano /etc/app/app.env
```

2. Sensible Daten eintragen, die nicht im Code hinterlegt werden sollen, z. B.:
    - `OPENAI_API_KEY`
    - Datenbank-Zugangsdaten

---

#### Backend als systemd-Service einrichten

Ein systemd-Service stellt sicher, dass das Backend automatisch neu startet, falls es beendet oder gecrasht wird.

> Details zur Erstellung des Service-Files folgen im nächsten Schritt.

---

## A.4 Spezifikationen der Visual Novels

### Formatvorgaben für Visual Novels (Twee + Meta)

Zur Generierung einer Visual Novel werden **zwei Dateien im selben Ordner** benötigt:

- **Meta-File:** `visual_novel_meta_data.txt`
- **Twee-File:** `visual_novel_event_list.txt`

---

### Meta-File – Spezifikation (visual_novel_meta_data.txt)

- Format: **JSON**
- Alle Werte müssen als **Strings in Anführungszeichen** angegeben werden, außer:
    - `idNumberOfNovel` (Zahl)
    - `isKiteNovel` (Boolean)

**Beispielstruktur:**

```json
{
  "idNumberOfNovel": 123,
  "titleOfNovel": "Titel",
  "descriptionOfNovel": "Beschreibungstext unter der Novel in dem Novel-Auswahlraum.",
  "contextForPrompt": "Kontextbeschreibung für den Feedback-Prompt.",
  "startTalkingPartnerExpression": "NeutralRelaxed",
  "talkingPartner01": "Name1",
  "talkingPartner02": "Name2",
  "talkingPartner03": "Name3",
  "isKiteNovel": true,
  "novelColor": "#25650E"
}
```

---

### Twee-File – Spezifikation (visual_novel_event_list.txt)

- **Keine Unterstriche** `_` in Passage-Bezeichnungen verwenden, da Twinery diese als lokale Variablen interpretieren kann.
- Jede Passage muss **mindestens ein Keyword** enthalten.
- **Mehrere Keywords** innerhalb einer Passage sind möglich – sie werden mit `>>--<<` getrennt.
- **\[Text\]** steht für den anzuzeigenden Text innerhalb der Passage.

#### Unterstützte Keywords

| Keyword | Beschreibung |
|---------|--------------|
| `>>Info<<[Text]` | Einleitungstext zu Beginn (zentriert angezeigt) |
| `>>Player<<[Text]` | Text der spielenden Person |
| `>>End<<` | **Beendet die Novel** (Speichert Dialog, sendet Feedback) |
| `>>Sound\|Soundname<<` | Vordefinierte Sounds abspielen |
| `>>Bias\|Biasname<<` | Bias angeben (wird beim Feedback angezeigt) |
| `>>Character1\|FaceExpression<<` | Emotion für Character 1 anzeigen |
| `>>Character2\|FaceExpression<<` | Emotion für Character 2 anzeigen |

> =\> [Alle verfügbaren Keywords hier nachsehen](#a5-keywords)

#### Beispiel für einen Passage-Abschnitt

```twee
::Passage_Start
>>Info<<Willkommen zur Gründungs-Novel!
>>--<<
>>Character1|NeutralRelaxed<<Hallo, wie geht es dir?
[[Weiter|Passage_Frage]]
```

---

### Export aus Twinery

- Export-Format: **Harlowe 3.3.9**
- Twinery-Version: **mindestens 2.10.0**
- Beim Export bleiben alle **Passage-Namen und Übergänge** unverändert erhalten.

---

## A.5 Keywords

### Basis-Keywords

| Keyword | Beschreibung |
|---------|--------------|
| `>>Info<<` | Kontext- oder Einführungstext |
| `>>Player<<` | Text, den der\*die Spieler\*in spricht |
| `>>End<<` | Beendet die Novel und löst das Speichern sowie die Feedback-Übermittlung aus. Dieses Keyword **muss zwingend** am Ende jedes Novel-Pfades stehen |

---

### Sounds

Sounds werden mit der Syntax `>>Sound|...<<` eingebunden.

Verfügbare Optionen:

- `>>Sound|TelephoneCall<<`
- `>>Sound|Paper<<`
- `>>Sound|WaterPouring<<`

---

### Biases

Biases werden mit der Syntax `>>Bias|...<<` eingebunden und markieren bestimmte Barrieren oder Stereotype, die im Feedback-Prozess hervorgehoben werden.

#### Strukturelle wirtschaftliche Barrieren

- `>>Bias|AccessToFinancing<<`
- `>>Bias|GenderPayGap<<`
- `>>Bias|UndervaluationFemaleManagedCompany<<`
- `>>Bias|RiskAversionBias<<`
- `>>Bias|ConfirmationBias<<`

#### Gesellschaftliche Erwartungen & soziale Normen

- `>>Bias|Tokenism<<`
- `>>Bias|BiasInThePerceptionOfLeadershipSkills<<`
- `>>Bias|BenevolentSexism<<`
- `>>Bias|AgeAndGenerationsBiases<<`
- `>>Bias|StereotypesAboutWomenInNonTraditionalIndustries<<`

#### Wahrnehmung & Führungsrollen

- `>>Bias|Heteronormativity<<`
- `>>Bias|BiasesAgainstWomenWithChildren<<`
- `>>Bias|ExpectationsRegardingFamilyPlanning<<`
- `>>Bias|WorkLifeBalanceExpectations<<`
- `>>Bias|GenderSpecificStereotypes<<`

#### Psychologische Barrieren & kommunikative Hindernisse

- `>>Bias|TightropeBias<<`
- `>>Bias|Microaggression<<`
- `>>Bias|PerformanceAttributionBias<<`
- `>>Bias|UnconsciousBiasInCommunication<<`

---

### Character Actions

**Syntax:**

```twee
>>Character[index (1 oder 2)]|FaceExpression<<
```

Beispiel:

```twee
>>Character1|Critical<<
```

#### Mögliche Werte für FaceExpression

- `Amazed`
- `Critical`
- `Defeated`
- `Dissatisfied`
- `Laughing`
- `Neutral`
- `NeutralRelaxed`
- `Proud`
- `Questioning`
- `Rejecting`
- `Scared`
- `Smiling`
- `SmilingBig`

---

## A.6 Vorgeneriertes Feedback für bestehende Novels

### Ziel

Für eine bestehende Visual Novel kann Feedback vorgeneriert und anschließend in die Unity-App integriert werden.  
Die Generierung erfolgt im Projekt **StandAloneKITE2**, danach werden die Ergebnisse in das Unity-Projekt (Standalone-Branch) übernommen.

---

### Überblick über den Gesamtprozess

#### 1. Feedback im Projekt **StandAloneKITE2** generieren

- Alle relevanten Pfade der Novel werden aus dem Dialoggraphen bestimmt.
- Für diese Pfade erzeugt ein LLM automatisch Feedback.
- Ergebnisse werden in **pathOutput.txt** und **response.txt** gespeichert.

#### 2. Feedback in das Unity-Projekt übernehmen

- Die Datei **response.txt** wird in das Unity-Repo kopiert.
- Sie wird in das Format überführt, das die Unity-App erwartet (**generated_feedback.txt**).

---

### Funktionsweise der Feedback-Generierung

#### Pfadermittlung

- Das Programm streamt alle möglichen Pfade durch die Novel aus dem Dialoggraphen. Für die Analyse zählen jedoch nur Passagen:
    - direkt vor einer Bias-Passage,
    - direkt nach einer Bias-Passage,
    - oder Passagen, die die Bias-Passage selbst enthalten.
- Dadurch entstehen **Bias-relevante Sub-Pfade**. Passagen ohne Bias dienen nur der Struktur und beeinflussen nicht das Feedback.

#### ID-Vergabe & Deduplizierung

Die Pfade werden anhand ihrer **Bias-/Antwort-Kombinationen** (Pfad-Signatur) dedupliziert:

- Keine ID pro vollständigem Graph-Pfad.
- Eine ID pro einzigartiger Signatur aus Bias-Passagen und Spieler\*innen-Entscheidungen.
- Neue Signaturen führen zu:
    - neuer ID,
    - neuem Eintrag in `pathOutput.txt`,
    - neuem Feedback in `response.txt`.

---

### Ausgabedateien

#### `pathOutput.txt`

- Enthält die Bias-relevanten Teilpfade.
- Ein Eintrag pro eindeutiger Pfad-Signatur.

#### `response.txt`

- Enthält das generierte LLM-Feedback.
- Blöcke nach folgendem Schema:
    - `###<ID>`
    - ...Feedback...
    - "#$%"

---

### Resume-Mechanismus (Wiederaufnahme nach Abbruch)

#### 1. Analyse vorhandener Daten
- Höchster Index aus `response.txt` wird ermittelt (Markierungen der Form `### <n>` → `GetNextIndexFromResponse`).
- Alle bekannten Signaturen werden eingelesen (`LoadExistingListSignaturesFromResponse`).

#### 2. Startpunkt bestimmen
- Nächster Index = höchster gefundener Index + 1.
- Bereits bekannte Signaturen werden übersprungen.

#### 3. Fortsetzen der Generierung
- `pathOutput.txt` wird neu eingelesen.
- Nur neue Signaturen werden an das LLM geschickt.

#### Einschränkung: Endlosschleifen

Der Dialoggraph darf keine Zyklen enthalten. Es existiert keine automatische Erkennung von Endlosschleifen.

---

### Einrichtung im Projekt StandAloneKITE2

#### 1. LLM im `TweePathCalculator` festlegen

In der Klasse `TweePathCalculator` muss das **LLM** angegeben werden, das für die Generierung des Feedbacks verwendet wird.

```csharp
private const string ModelName = "gpt-4o";

private static readonly HttpClient http  = new HttpClient
{
    BaseAddress = new Uri("https://api.openai.com/")
};

private const string ChatEndpoint = "v1/chat/completions";
```

Die vollständige URL für die Anfragen an das LLM setzt sich wie folgt zusammen:

- `BaseAddress` → Basis-URL des Anbieters (z. B. `https://api.openai.com/`)
- `ChatEndpoint` → Pfad zum konkreten Chat-/Completions-Endpunkt (z. B. `v1/chat/completions`)

**Beispiele für Anpassungen:**

- **Anderer Anbieter / eigene API-Gateway-URL:**

```csharp
private static readonly HttpClient http  = new HttpClient
{
    BaseAddress = new Uri("https://mein-llm-provider.example.com/")
};
```

- **Anderer Endpunkt-Pfad auf gleicher Basis-URL:**

```csharp
private const string ChatEndpoint = "v2/custom-chat-endpoint";
```

#### 2. API-Key als Umgebungsvariable setzen

Damit das LLM angesprochen werden kann, muss ein gültiger API-Key als **Umgebungsvariable** hinterlegt werden:

- **Name der Umgebungsvariable:** `API_KEY`
- **Wert:** API-Key des verwendeten LLM-Anbieters

Der `TweePathCalculator` liest diese Variable zur Laufzeit aus, z. B.:

```csharp
private static readonly string apiKey = Environment.GetEnvironmentVariable("API_KEY");
```

Ohne korrekt gesetzte Umgebungsvariable kann keine Anfrage an das LLM gestellt werden.

Unter Windows gibt es zwei gängige Wege, die Umgebungsvariable `API_KEY` zu setzen, die vom `TweePathCalculator` ausgelesen wird:

```csharp
private static readonly string apiKey = Environment.GetEnvironmentVariable("API_KEY");
```

##### 1. Dauerhaft über die Systemeinstellungen (empfohlen)

1. Windows-Taste drücken und nach „Umgebungsvariablen“ suchen.
2. „Umgebungsvariablen für dieses Konto bearbeiten“ oder  
   „Systemumgebungsvariablen bearbeiten“ → Button „Umgebungsvariablen…“ auswählen.
3. Im Bereich „Benutzervariablen“ (oder „Systemvariablen“, falls global):
    - „Neu…“ klicken.
    - Name: `API_KEY`
    - Wert: `<Ihr_API_Key>` (z. B. `sk-1234...`)
4. Mit „OK“ bestätigen.
5. Terminals/IDEs neu starten.

##### 2. Temporär in einer Shell (nur für aktuelle Sitzung)

- PowerShell:

```powershell
$env:API_KEY = "<Ihr_API_Key>"
```

- Eingabeaufforderung (cmd.exe):

```cmd
set API_KEY=<Ihr_API_Key>
```

---

#### 3. Eingabedateien & Dateipfade konfigurieren

Für jede Novel wird ein Ordner benötigt, der mindestens die folgenden Dateien enthält:

- `visual_novel_meta_data.txt`
- `visual_novel_event_list.txt`

In `TweePathCalculator` werden die Pfade wie folgt angegeben:

```csharp
private const string MetadataFilePath    = @"..\..\..\{folderName}\visual_novel_meta_data.txt";
private const string EventListFilePath   = @"..\..\..\{folderName}\visual_novel_event_list.txt";
private const string OutputFilePath      = @"..\..\..\{folderName}\pathOutput.txt";
private const string ResponseFilePath    = @"..\..\..\{folderName}\response.txt";
```

`{folderName}` steht für den Ordnernamen der Novel.

---

**Zusammenfassung der Dateien:**

- `visual_novel_meta_data.txt`  
  Metadaten zur Novel, inkl. Mapping von Characters zu Sprecher\*innen und ggf. Kontextinformationen für den Prompt.

- `visual_novel_event_list.txt`  
  Dialogknoten & Verzweigungen.

- `pathOutput.txt`  
  Vom `TweePathCalculator` erzeugt.  
  Enthält deduplizierte, Bias-relevante Teilpfade.

- **`response.txt`**  
  Vom `TweePathCalculator` erzeugt.  
  Enthält Feedback-Blöcke inklusive IDs.  
  Grundlage für das Resume-Verhalten.

---

#### 4. Auswahl des `TweePathCalculator` in `Program.cs`

In `Program.cs` wird festgelegt, welches Tool gestartet wird:

```csharp
// HIER umstellen: welches „Programm“ soll laufen?
//   App.Twee      -> startet TweePathCalculator
//   App.Audit     -> startet FeedbackPathAudit
//   App.Coverage  -> startet DialogListCoverageAudit
private const App Active = App.Twee;
```

**Ablauf beim Starten:**

1. Falls `pathOutput.txt` nicht existiert → Pfade gestreamt & dedupliziert.
2. Pfade werden ans LLM geschickt → Feedback wird in `response.txt` gespeichert.
- Falls `response.txt` bereits Daten enthält → Resume-Modus, es werden nur neue Pfade verarbeitet.

---

### Einbindung der generierten Feedbacks in die Unity-App

Nachdem die Feedbacks in `StandAloneKITE2` generiert wurden, müssen sie in das Repository der eigentlichen Unity-App (Standalone-Branch) übernommen werden.

#### 1. Zielverzeichnis im Unity-Projekt

Im Unity-Repoditory den Standalone-Branch verwenden und folgendes Verzeichnis öffnen:

    ...\Assets\StreamingAssets\feedbacks

#### 2. Ordner für die Novel anlegen

In `feedbacks` einen **neuen Ordner mit dem Namen der Novel** erstellen.  
Beispiel: `MyNovelName`

#### 3. Feedback-Datei ablegen

- Die in `StandAloneKITE2` erzeugte Datei **`response.txt`** in den neu angelegten Novel-Ordner kopieren.
- Die Datei dort in **`generated_feedback.txt`** umbenennen.

Die Unity-App liest für die jeweilige Novel die Datei `generated_feedback.txt` und verwendet die darin enthaltenen Feedbacks im Spiel.

---

### Zusammenfassung

- Die Pfadgenerierung streamt zunächst alle Pfade, reduziert diese aber auf **eindeutige Bias-/Antwort-Kombinationen** (Pfad-Signaturen).
- Nur für diese eindeutigen Signaturen werden IDs vergeben und Feedbacks erzeugt.
- Der Resume-Mechanismus nutzt sowohl den **höchsten Index** als auch alle bereits bekannten **Pfad-Signaturen**, um bei einem Neustart nur tatsächlich neue Pfade zu verarbeiten.
- Die Einbindung in Unity erfolgt über `generated_feedback.txt` im Ordner der jeweiligen Novel unter `Assets/StreamingAssets/feedbacks`.

---

### Validierung der generierten Pfade und Feedbacks

Neben der eigentlichen Generierung gibt es zwei Hilfsprogramme, mit denen die Vollständigkeit und Konsistenz der Daten in `pathOutput.txt` und `response.txt` überprüft werden können:

- `DialogListCoverageAudit` (über `App.Coverage`)
- `FeedbackPathAudit` (über `App.Audit`)

Diese Kapitel können Sie z. B. nach der Beschreibung der Generierung und vor der Einbindung in Unity in Ihrem Wiki einfügen.

---

#### DialogListCoverageAudit (Vollständigkeitscheck der Feedback-Listen)

Der Typ `DialogListCoverageAudit` überprüft, ob zu allen Pfaden in `pathOutput.txt` passende Feedback-Listen in `response.txt` vorhanden sind.  
Er wird über den `App.Coverage`-Modus in `Program.cs` gestartet.

##### Zweck

- Aus der Datei `pathOutput.txt` werden alle Pfad-Blöcke geladen (die Pfade rund um Bias-Passagen).
- Für jeden Block wird – analog zur Generierung – eine **Listenform** gebaut, also eine Zeile wie:

      [Eintrag 1; Eintrag 2; Eintrag 3]

- Aus `response.txt` werden alle bereits vorhandenen Listen-Signaturen extrahiert.
- Anschließend wird geprüft, welche Listen aus `pathOutput.txt` **noch nicht** in `response.txt` vorkommen.
- Alle fehlenden Listen werden am Ende in der Konsole ausgegeben, damit sie identifiziert und ggf. nachgeneriert werden können.

Damit dient dieses Audit als Vollständigkeitsprüfung:

> „Zu jedem Pfad, der in `pathOutput.txt` steht, sollte es eine entsprechende Feedback-Liste in `response.txt` geben.“

##### Konfiguration der Pfade

Ganz oben in `DialogListCoverageAudit` werden die Dateipfade gesetzt:

    private const string PathOutputFile = @"..\..\..\{folderName}\pathOutput.txt";
    private const string ResponseFile   = @"..\..\..\{folderName}\response.txt";

Diese Pfade müssen Sie an Ihre Novel / Ihr Szenario anpassen, z. B.:

- Ordnername (`{folderName}`) passend zur Novel
- ggf. anderer relativer Pfad, wenn sich die Projektstruktur unterscheidet

Sobald Sie die Pfade geändert haben, zeigt das Audit auf die richtigen Dateien.

##### Funktionsweise im Überblick

1. **Dateien prüfen**  
   Es wird zuerst geprüft, ob `PathOutputFile` und `ResponseFile` existieren. Falls eine Datei fehlt, wird eine entsprechende Meldung ausgegeben und das Audit abgebrochen.

2. **Pfad-Blöcke laden**  
   `LoadPromptBlocks` liest `pathOutput.txt` in Blöcken ein:
    - Blöcke sind durch Zeilen mit `################` getrennt.
    - Zeilen wie `PATH X FINISHED` werden entfernt.
    - Ergebnis: eine Liste von „reinen“ Pfad-Textblöcken.

3. **Listen-Signaturen aus Pfaden erzeugen**  
   Für jeden Block werden mit `ExtractInOrder` die relevanten Textteile extrahiert:
    - Inhalte zwischen `>>Tag|...<<` und `>>--<<`
    - Zeilen der Form `Spielerin: ...`
      Daraus wird mit `BuildListSignature` eine **stabile Signatur** erzeugt (Whitespace normalisiert, konsistentes Format).  
      Alle eindeutigen Signaturen werden gesammelt.

4. **Bestehende Signaturen aus `response.txt` laden**  
   `LoadExistingListSignaturesFromResponse` liest `response.txt` und:
    - parst Blöcke, die mit `### <Zahl>` beginnen,
    - findet darin die erste Zeile, die mit `[` beginnt und mit `]` endet,
    - extrahiert daraus die Listen-Signatur (z. B. `Eintrag 1 ; Eintrag 2 ; …`).

5. **Vergleich & Ausgabe**
    - Alle Signaturen aus `pathOutput.txt`, die nicht in `response.txt` vorkommen, werden als **fehlend** markiert.
    - Im Konsolen-Output erscheinen sie unter:

          ========== FEHLENDE LISTEN ==========

    - Außerdem gibt es eine Zusammenfassung mit:
        - Gesamtzahl der Pfad-Signaturen
        - Anzahl der vorhandenen Signaturen
        - Anzahl der fehlenden Signaturen

##### Verwendung (Start)

Um das Audit auszuführen, muss in `Program.cs` der Coverage-Modus aktiviert werden:

    //   App.Twee      -> startet TweePathCalculator
    //   App.Audit     -> startet FeedbackPathAudit
    //   App.Coverage  -> startet DialogListCoverageAudit
    private const App Active = App.Coverage;

Anschließend das Projekt starten.  
In der Konsole erhältst du:

- Hinweise, wie viele Pfad-Blöcke geladen wurden
- wie viele eindeutige Listen-Signaturen gebildet wurden
- wie viele davon bereits in `response.txt` vorhanden sind
- und eine Liste mit fehlenden Listen (falls vorhanden)

---

#### FeedbackPathAudit (Duplikat-Analyse und Bereinigung)

Der Typ `FeedbackPathAudit` ist ein weiteres Audit-Tool, das sowohl `response.txt` als auch `pathOutput.txt` auf Duplikate und Konsistenz überprüft.  
Er wird über den `App.Audit`-Modus in `Program.cs` gestartet.

##### Zweck

- Analyse von **Duplikaten** in:
    - `response.txt` (Feedback-Blöcke mit identischer Listen-Signatur)
    - `pathOutput.txt` (Pfad-Blöcke mit identischem Inhalt)
- Übersicht darüber, wie viele Einträge es gibt, wie viele davon eindeutig sind und wie viele Duplikate vorkommen.
- Optional: Automatisches Entfernen von Duplikaten und Neuaufbau der Dateien mit bereinigten Inhalten (inkl. Backup).

Damit hilft dieses Audit beim Aufräumen:

> „Gibt es in `response.txt` oder `pathOutput.txt` mehrfach vorhandene Einträge, die inhaltlich identisch sind, und sollen diese ggf. entfernt werden?“

##### Konfiguration der Pfade und Optionen

Oben in `FeedbackPathAudit` werden Pfade und Flags konfiguriert:

    private const string RESPONSE_FILE   = @"..\..\..\{folderName}\response.txt";
    private const string PATHOUTPUT_FILE = @"..\..\..\{folderName}\pathOutput.txt";

Diese Pfade sollten Sie an Ihre Novel anpassen, den Ordnernamen (`{folderName}` → konkreter Novel-Ordner).

Darunter stehen mehrere Flags:

    // Flags: Welche Files prüfen? (können beide true sein)
    private const bool ANALYZE_RESPONSE   = true;
    private const bool ANALYZE_PATHOUTPUT = true;

    // Duplikate direkt entfernen? (nur erste Vorkommnis behalten)
    private const bool REMOVE_DUPLICATES = false;

    // Optional: Duplikate detailliert auflisten?
    private const bool LIST_DUPLICATES = true;

    // Groß-/Kleinschreibung bei Signaturen beachten?
    private static readonly StringComparer SigComparer = StringComparer.Ordinal;

Bedeutung:

- `ANALYZE_RESPONSE`
    - `true`: `response.txt` wird analysiert.
    - `false`: `response.txt` wird ignoriert.

- `ANALYZE_PATHOUTPUT`
    - `true`: `pathOutput.txt` wird analysiert.
    - `false`: `pathOutput.txt` wird ignoriert.

- `REMOVE_DUPLICATES`
    - `false`: Es wird nur analysiert, aber nichts an den Dateien verändert.
    - `true`: Duplikate werden entfernt, die Dateien neu aufgebaut und ein Backup erstellt.

- `LIST_DUPLICATES`
    - `true`: Duplikate werden inklusive ihrer Indizes ausführlich gelistet.
    - `false`: Es gibt nur eine Zusammenfassung (Anzahl Duplikate etc.).

- `SigComparer`
    - Steuert, ob Signaturen case-sensitiv oder case-insensitiv verglichen werden.
    - `StringComparer.Ordinal` bedeutet: exakter Vergleich (inkl. Groß-/Kleinschreibung).

##### Funktionsweise im Überblick

Die zentrale Methode ist `AnalyzeFile`, die je nach Modus entweder `response.txt` oder `pathOutput.txt` bearbeitet.

1. **Einträge extrahieren**
    - Für `response.txt`:
        - `ExtractEntriesFromResponse` sucht Blöcke, die mit `### <Zahl>` beginnen und vor `#$%` enden.
        - Jeder Block wird als `Entry` mit Index (z. B. 1, 2, 3, …) und Text gespeichert.
    - Für `pathOutput.txt`:
        - `ExtractEntriesFromPathOutput` liest Blöcke bis zum Trenner `################`.
        - Danach wird eine Zeile `PATH X FINISHED` erwartet, aus der der Index gelesen wird.
        - Der Block-Inhalt wird von Markern bereinigt und als `Entry` gespeichert.

2. **Signaturen bilden und Duplikate zählen**
    - Mit `BuildSignature` wird für jeden Block eine Signatur erzeugt:
        - Für `response.txt`:
            - Es wird die erste Zeile gesucht, die mit `[` beginnt und mit `]` endet (also die Listen-Zeile).
            - Daraus wird eine normalisierte Signatur aufgebaut.
        - Für `pathOutput.txt`:
            - Alle inhaltlichen Zeilen des Blocks werden normalisiert und zu einer Signatur zusammengefügt.
    - Es wird gezählt:
        - wie viele Einträge insgesamt vorliegen,
        - wie viele unterschiedliche Signaturen existieren,
        - wie viele Einträge **keine** Signatur haben,
        - und wie viele Duplikate sich daraus ergeben.

3. **Duplikate auflisten (optional)**
    - Wenn `LIST_DUPLICATES = true`, werden alle Signaturen mit mehr als einem Index ausführlich ausgegeben:
        - Signatur
        - Liste der zugehörigen Indizes (`#1, #5, #12`, …)

4. **Duplikate entfernen (optional)**
    - Wenn `REMOVE_DUPLICATES = true`:
        - Es wird pro Signatur nur der erste Eintrag behalten.
        - Alle weiteren Einträge mit derselben Signatur werden verworfen.
        - `response.txt` oder `pathOutput.txt` werden aus den verbleibenden Einträgen neu aufgebaut:
            - `RebuildResponseFile` schreibt neue `###`-Blöcke mit fortlaufenden Indizes (1..N).
            - `RebuildPathOutputFile` schreibt Blöcke mit `################` und neu durchnummerierten `PATH X FINISHED`-Zeilen.
        - Vor dem Überschreiben wird ein **Backup** mit Zeitstempel erstellt, z. B.:

              response_2025-11-26_1530-00.bak

##### Verwendung (Start)

Um dieses Audit auszuführen, muss in `Program.cs` der Audit-Modus aktiviert werden:

    //   App.Twee      -> startet TweePathCalculator
    //   App.Audit     -> startet FeedbackPathAudit
    //   App.Coverage  -> startet DialogListCoverageAudit
    private const App Active = App.Audit;

Anschließend das Projekt starten.  
In der Konsole erhalten Sie für jede aktivierte Datei (`ANALYZE_RESPONSE`, `ANALYZE_PATHOUTPUT`):

- eine Übersicht über
    - Gesamtzahl der Einträge,
    - Anzahl unterschiedlicher Signaturen,
    - Anzahl der Duplikate,
- optional eine Liste der konkreten Duplikate,
- und, falls `REMOVE_DUPLICATES = true` gesetzt ist, einen Hinweis auf die erzeugte Backup-Datei sowie die Anzahl der verbleibenden Einträge nach der Bereinigung.

Damit können Sie gezielt sicherstellen, dass Ihre Daten:

- keine unerwünschten Duplikate enthalten,
- konsistent aufgebaut sind,
- und bei Bedarf automatisch aufgeräumt werden können.

---

## A.7 Der Feedback-Prompt

Der Feedback-Prompt ist die zentrale Anweisung, die an das Large Language Model (LLM) gesendet wird, um aus dem gewählten Dialogpfad ein qualitativ hochwertiges und hilfreiches Feedback zu generieren. Er dient als „Regieanweisung“ für die KI und stellt sicher, dass die Analyse konsistent, strukturiert und im Sinne des Projekts erfolgt.

### 1. Zweck und Zielsetzung

Der Hauptzweck des Prompts ist es, die rohen Spieldaten (den gewählten Dialogverlauf) in eine strukturierte, reflektierende und bestärkende Analyse zu verwandeln. Das Feedback soll nicht nur den Dialog zusammenfassen, sondern:
*   auf erlebte Diskriminierungsmuster (Biases) aufmerksam machen,
*   die Reaktionen der nutzenden Person konstruktiv einordnen,
*   alternative Handlungsstrategien aufzeigen.

### 2. Aufbau und Zusammensetzung des Prompts

Der finale Prompt wird vom `PromptManager` dynamisch aus mehreren Teilen zusammengesetzt. Die Reihenfolge ist wie folgt:

1.  **Grund-Prompt:** Der Inhalt der Datei `Assets/StreamingAssets/Prompt.txt`. Dieser Text enthält den Platzhalter `{{Context}}`.
2.  **Wissensbasis:** Eine formatierte Liste aller Biases aus der `Assets/Resources/KnowledgeBase.json`.
3.  **Einleitung zum Dialog:** Der statische Text `"Hier ist der Dialog:"`.
4.  **Dialogverlauf:** Der vollständige, von der Spielerin durchgespielte Dialogverlauf, der Zeile für Zeile angehängt wird.

Erst kurz bevor der Prompt an den Server gesendet wird, wird der Platzhalter `{{Context}}` durch den spezifischen Kontext der jeweiligen Novel ersetzt.

### 3. Vorlage des Grund-Prompts (`Prompt.txt`)

```
Du bist eine Geschlechterforscherin.
Deine Aufgabe ist es, den folgenden Dialog auf Diskriminierung hin zu untersuchen.
{{Context}}
Schreibe einen Analysetext. Stelle die Biases und Verzerrungen dar, auf die du dich beziehst (unten eine Liste mit Geschlechterbiases im Gründungsprozess).
Im Dialog findest Du auch Hinweise auf Biases, die an der jeweiligen Stelle des Dialogs zum Tragen kommen. Nutze diese Hinweise zur Analyse des Dialogs.
Analysiere auch das Verhalten der Spielerin und ihre Reaktionen auf diese Biases. Erläutere die jeweiligen Biases mit konkreten Beispielen aus dem Dialog.
Stelle die Vorteile des Verhaltens der Spielerin dar und deute vorsichtig an, welche Nachteile ihre Reaktion haben könnte.
Führe das Nicht-Ansprechen geschlechterstereotyper Annahmen nicht bei den Nachteilen auf.
Sei vorsichtig mit dem Hinweis, Biases und Stereotype direkt anzusprechen, weil dies zwar generell sinnvoll sein kann, die Spielerin aber in erster Linie darauf achten muss, dass sie das Gespräch so führt, dass sie im Gespräch erfolgreich ist.
Nutze geschlechtergerechte Sprache (z.B. Gründer*innen, weibliche Gründerinnen).
Richte den Text in der Du-Form an die Spielerin. Sei wohlwollend und ermunternd. Sprich die Spielerin nicht mit ihrem Namen an. Formuliere den Text aus einer unbestimmten Ich-Perspektive.
```


### 4. Dynamische Inhalte des Prompts

#### 4.1 Inhalt der Wissensbasis (`KnowledgeBase.json`)

Die folgende Liste an Biases wird an den Grund-Prompt angehängt, um dem LLM das nötige Fachwissen zu geben:

*   **Zugang zu Finanzierung:** Schwierigkeiten von Frauen, Kapital für ihre Unternehmen zu beschaffen.
*   **Geschlechterlohngefälle:** Lohnungleichheit zwischen Männern und Frauen.
*   **Unterbewertung weiblich geführter Unternehmen:** Geringere Bewertung von Unternehmen, die von Frauen geführt werden.
*   **Risikovermeidungs-Bias:** Wahrnehmung von Frauen als risikoaverser.
*   **Bestätigungsbias:** Tendenz, Informationen zu interpretieren, die bestehende Vorurteile bestätigen.
*   **Tokenismus:** Wahrnehmung von Frauen in unternehmerischen Kreisen als Alibifiguren.
*   **Verzerrung in der Wahrnehmung von Führungsfähigkeiten:** Infragestellung der Führungsfähigkeiten von Frauen.
*   **Wohlwollender Sexismus:** Schützend oder wohlwollend gemeinte, aber dennoch herabwürdigende Haltungen gegenüber Frauen.
*   **Alters- und Generationenbias:** Diskriminierung aufgrund von Altersstereotypen.
*   **Stereotypen über Frauen in nicht traditionellen Branchen:** Widerstände gegen Frauen in männlich dominierten Feldern.
*   **Heteronormativität:** Annahmen, die auf der Vorstellung beruhen, dass Heterosexualität die Norm ist.
*   **Verzerrungen gegenüber Frauen mit Kindern:** Annahmen über geringere Engagementbereitschaft von Müttern.
*   **Erwartungen bezüglich Familienplanung:** Annahmen über zukünftige Familienplanung bei Frauen.
*   **Work-Life-Balance-Erwartungen:** Druck auf Frauen, ein Gleichgewicht zwischen Beruf und Familie zu finden.
*   **Geschlechtsspezifische Stereotypen:** Annahmen über geringere Kompetenz von Frauen in bestimmten Bereichen.
*   **Tightrope Bias:** Konflikt zwischen der Wahrnehmung als zu weich oder zu aggressiv.
*   **Mikroaggression:** Subtile Formen der Diskriminierung.
*   **Verzerrung der Leistungszuordnung:** Externe Zuschreibung von Erfolgen von Frauen.
*   **Unbewusste Verzerrung in der Kommunikation:** Herabsetzende Art und Weise, wie über Frauenunternehmen gesprochen wird.

#### 4.2 Konkrete Kontext-Beispiele (für `{{Context}}`)

Hier sind die spezifischen Kontexte, wie sie in den Metadaten der jeweiligen Novels für den Prompt definiert sind:

*   **Eltern informieren:**
    > Es ist das Gespräch einer Gründerin, mit ihrer Mutter. Sie hat sich gründlich informiert und hat sich entschlossen, ein Unternehmen zu gründen. Sie ruft nun ihre Eltern an, um ihnen von dem Gründungsvorhaben zu berichten.

*   **Honorar verhandeln:**
    > Es ist das Gespräch einer Gründerin mit einer Kundin. Es geht um die Verhandlung eines Preises. Die Gründerin ist bereit mit ihrem Unternehmen die gewünschte Leistung zu erbringen und hofft auf die Einigung auf eine angemessene Entlohnung.

*   **Investor überzeugen:**
    > Es ist das Gespräch einer Gründerin mit einem Angel Investor. Es geht um die Investition in das Unternehmen der Gründerin. Der Investor ist an der Innovation interessiert. Die Gründerin hofft, dass der Investor in ihre Innovation investieren wird.

*   **Kredit beantragen:**
    > Es ist das Gespräch einer Gründerin mit einem Bankmitarbeiter. Es geht um einen Kredit. Die Gründerin hat sich gut vorbereitet und hofft Informationen über den Kredit zu erhalten.

*   **Mit Notarin telefonieren:**
    > Es ist das Gespräch einer Gründerin mit einer Notarin. Es geht um die Eintragung des Unternehmens der Gründerin ins Handelsregister. Die Gründerin hat sich gut vorbereitet und hofft einen Termin für eine Eintragung zu erhalten.

*   **Interview abklären:**
    > Es ist das Gespräch einer Gründerin mit einer Journalistin. Die Journalistin hat die Gründerin angesprochen und möchte einen Artikel über sie und ihr Unternehmen schreiben. Die Gründerin freut sich über diese Gelegenheit und hofft auf einen schönen Artikel.

*   **Büro anmieten:**
    > Es ist das Gespräch einer Gründerin mit einem Vermieter. Es geht um die Anmietung von Büro-Räumen. Die Gründerin hat sich gut vorbereitet und hofft, dass sie die Büroräume für ihr Unternehmen bekommt.

### 5. Technische Einbindung

1.  Der vollständige Prompt-Text ist auf dem **Backend-Server** hinterlegt.
2.  Nach Abschluss einer Novel sendet die Unity-Anwendung den Dialogverlauf an das Backend.
3.  Das Backend fügt den Dialogverlauf und die weiteren dynamischen Inhalte in die Prompt-Vorlage ein und sendet die vollständige Anfrage an die LLM-API (z. B. OpenAI).
4.  Die vom LLM generierte Antwort (das Feedback) wird vom Backend an die App zurückgesendet und in der `FeedbackScene` angezeigt.

Dieser Prozess stellt sicher, dass der sensible API-Schlüssel und die genaue Logik des Prompts sicher auf dem Server bleiben und nicht im Client-Code offengelegt werden.

---

## A.8 Glossar

| Begriff | Definition |
| :--- | :--- |
| **APT** (Advanced Packaging Tool) | Das primäre Kommandozeilen-Tool zur Verwaltung von Softwarepaketen (Installation, Deinstallation, Aktualisierung) unter Debian-basierten Linux-Systemen wie Ubuntu. |
| **Artefakt** | Im Kontext der Softwareentwicklung eine ausführbare Datei (wie das `JAR-File`), die aus dem Build-Prozess resultiert und zur Ausführung bereit ist. |
| **Bias (kognitiv)** | Im Kontext des Serious Games: Eine kognitive Verzerrung oder Voreingenommenheit, die in den Spielszenarien thematisiert oder in Entscheidungen eingebaut wird, um die Reflexion der Spieler\*innen zu fördern. |
| **dpkg** | Der Unterbau von APT; das grundlegende Paketverwaltungssystem in Debian-basierten Systemen, das sich um die Installation, Entfernung und Verwaltung individueller Paketdateien kümmert. |
| **JAR-File** (Java Archive) | Ein gepacktes Dateiformat, das Java-Klassen, Metadaten und Ressourcen zu einem einzigen, ausführbaren Archiv bündelt, typischerweise für Serveranwendungen verwendet (z. B. `Kite2Server.jar`). |
| **JsonUtility** | Ein in Unity integriertes Werkzeug, das zur schnellen und einfachen Deserialisierung von JSON-Daten in C#-Klassen und -Strukturen verwendet wird. Es erfordert, dass Klassen mit `[Serializable]` markiert sind. |
| **KITE** | Der Name der Serious-Game-Anwendung (Kurzform für „Knowledge Integration and Training Environment“). |
| **LINQ** (Language Integrated Query) | Eine Reihe von Technologien in C#, die es ermöglichen, Abfragen auf Datenobjekten (wie Listen, Dictionaries oder Datenbanken) direkt in der Programmiersprache durchzuführen. |
| **LogManager** | Eine Utility-Klasse, die im Quellcode für eine standardisierte, plattformunabhängige Protokollierung (Logging) von Fehlern, Warnungen und Informationen verwendet wird. |
| **MappingManager** | Eine zentrale Unity/C#-Klasse, die für die Verwaltung und Bereitstellung aller Zuordnungen (Mappings) zuständig ist, z. B. von Bias-Typen, Character-Namen oder Novel-Titeln zu deren numerischen IDs. |
| **MonoBehaviour** | Die Basisklasse, von der fast alle Unity-Skripte (wie der `MappingManager`) erben. Sie ermöglicht es Skripten, an GameObjects angehängt zu werden und auf die Lebenszyklen und Funktionen der Unity-Engine zuzugreifen. |
| **Novel / Visual Novel** | Das Format des Spiels: Eine interaktive, erzählende Anwendung, die typischerweise Story-Text, Characters und Entscheidungen kombiniert. |
| **Resource Folder** | Ein spezieller Ordner in Unity-Projekten (`Assets/Resources`), dessen Inhalt immer in den Build aufgenommen wird und über `Resources.Load()` zur Laufzeit geladen werden kann. |
| **SCP** (Secure Copy Protocol) | Ein Befehlszeilenprogramm zur sicheren Dateiübertragung über eine verschlüsselte SSH-Verbindung zwischen zwei Computern. |
| **SFTP** (SSH File Transfer Protocol) | Ein Netzwerkprotokoll, das Dateizugriff, Dateiübertragung und Dateiverwaltung über jeden zuverlässigen Datenstrom ermöglicht und meist über SSH gesichert wird (z. B. in Tools wie FileZilla verwendet). |
| **SSH** (Secure Shell) | Ein kryptografisches Netzwerkprotokoll, das eine sichere verschlüsselte Verbindung für die Remote-Steuerung von und Datenübertragung zu einem Server bereitstellt. |
| **StreamingAssets** | Ein spezieller Ordner in Unity-Projekten, dessen Dateien unverändert in das Build-Verzeichnis kopiert werden und über einen plattformspezifischen Pfad zur Laufzeit zugänglich sind (häufig für JSON-Dateien wie `novels.json`). |
| **target/** | Das Standard-Ausgabeverzeichnis, das von Build-Tools (wie Maven oder Gradle) verwendet wird, um die kompilierten Klassen und die finalen Artefakte (`.jar`-Dateien) zu speichern. |
| **Ubuntu** | Eine populäre Linux-Distribution, die als Betriebssystem für den Server-Host verwendet wird. |
| **UnityWebRequest** | Das empfohlene Unity-System für die Abwicklung von Netzwerk- und Datei-I/O-Vorgängen, insbesondere für das Laden von Dateien aus `StreamingAssets` oder von externen URLs. |

---

## A.9 Alle URLs im Überblick

- KITE-Webanwendung: [kite-app.de](kite-app.de)
- KITE-Code-Repository: https://github.com/HHN/Kite
- KITE-WebApp-Deployment Repository: https://github.com/HHN/KiteWeb
- KITE-Server-Repository: https://github.com/HHN/KiteServer

---

## A.10 Literatur

- **\[NM1\]** Reichert, Tim, Miftari, Mergim, Herling, Claudia & Marsden, Nicola. (2024). Empowering Female Founders with AI and Play: Integration of a Large Language Model into a Serious Game with Player-Generated Content. HCI International, LNCS 14731, Part II, 69-83. doi:10.1007/978-3-031-60695-3_5
- **\[NM2\]** Marsden, Nicola, Rothe-Wulf, Annelie, Tang, Yvonne, Herling, Claudia & Reichert, Tim. (2025). Navigating Bias: Using LLMs to Analyze Discrimination in Entrepreneurial Game Dialogues. HCI International, LNCS 15816, 202–219.

---

## A.11 Impressum

### Verantwortliche App-Betreiberin

Hochschule Heilbronn Körperschaft des öffentlichen Rechts Vertreten durch den Rektor Professor Dr.-Ing. Oliver Lenzen  
Max-Planck-Str. 39  
74081 Heilbronn  
Tel.: 07131 / 504-0  
E-Mail: info@hs-heilbronn.de

### Zuständige Aufsichtsbehörde

Zuständige Aufsichtsbehörde ist das Ministerium für Wissenschaft, Forschung und Kunst Baden-Württemberg  
Königstraße 46  
70173 Stuttgart

### Inhaltliche Verantwortung

Inhaltlich verantwortlich für redaktionelle Inhalte ist gemäß § 55 Abs. 2 Rundfunkstaatsvertrag (RSTV) Herr Professor Dr.-Ing. Oliver Lenzen  
Max-Planck-Str. 39  
74081 Heilbronn  
Tel.: 07131 / 504-201  
E-Mail: rektor@hs-heilbronn.de

### Umsatzsteuer-Identifikationsnummer

DE 811 275 936

### EORI-Nummer

DE 4043847

---

## A.12 Datenschutzerklärung

Die nachfolgenden Bestimmungen bilden die verbindliche Datenschutzerklärung für die Nutzung dieser Anwendung. Sie regeln die Erhebung, Verarbeitung und Nutzung personenbezogener Daten und müssen in der Anwendung unverändert angezeigt werden. Änderungen an diesen Texten dürfen nur in Abstimmung mit den rechtlichen Vorgaben und dem Backend vorgenommen werden.

### 1. Einführung

Wir freuen uns, dass Sie KITE nutzen. Der Schutz Ihrer Daten ist uns besonders wichtig. Deshalb erheben wir nur das, was wirklich notwendig ist – und das sind keine personenbezogenen Daten, außer Ihrer IP-Adresse. Diese benötigen wir ausschließlich, um Ihnen individuelles Feedback zu den gespielten Dialogen zu geben. Sobald das Feedback übermittelt wurde, wird Ihre IP-Adresse umgehend gelöscht und nicht gespeichert.

### 2. Verantwortliche

Name und Kontaktdaten des Verantwortlichen sowie gegebenenfalls seiner Vertreter:  
Hochschule Heilbronn  
Max-Planck-Straße 39  
74281 Heilbronn  
Deutschland

Die Hochschule Heilbronn wird gesetzlich vertreten durch den Rektor, Herrn Prof.-Dr. Ing. Oliver Lenzen.

Tel.: 07131 / 504-0  
E-Mail: info@hs-heilbronn.de  
Website: www.hs-heilbronn.de

### 3. Datenschutzbeauftragter

Wir haben an unserer Hochschule einen externen Datenschutzbeauftragten bestellt. Vertrauliche Anliegen zum Datenschutz können Sie gerne direkt an diesen richten:

Deutsche Datenschutzkanzlei  
Maximilian Musch  
Richard-Wagner-Str. 2  
88094 Oberteuringen  
Deutschland  
Tel: +49 (0) 7542 / 949 21 02  
E-Mail: musch@ddsk.de

Internes Datenschutzbüro: Bei Fragen zum Datenschutz steht Ihnen ebenfalls das interne Datenschutzbüro der Hochschule Heilbronn zur Verfügung: dsb@hs-heilbronn.de

### 4. Ziele und Zwecke der Verarbeitung sowie Empfänger

#### 4.1. Allgemeine Beschreibung App(-funktionen) und Datenverarbeitung

Die App bietet die Möglichkeit, im Rahmen von Visual Novels Gesprächssituationen zu simulieren. Die Visual Novels in der App basieren auf vorgefertigten Dialogen, bei denen der\*die Spieler\*in aus verschiedenen vorgegebenen Antwortmöglichkeiten auswählt. In der App kann man sich nicht registrieren oder sich einen Account erstellen. Die Angabe von persönlichen Daten, wie etwa Name, E-Mail, Anschrift, Telefonnummer oder finanzieller Informationen, ist nicht möglich.

#### 4.2. Datenerhebung/-verarbeitung zu unterschiedlichen Zwecken

Zweck der Datenverarbeitung ist es, auf Basis der im Dialog gewählten Antwortmöglichkeiten eine Analyse des Gesprächsverlaufs im Rahmen der Visual Novel zu erstellen und diese der nutzenden Person zur Verfügung zu stellen: Am Ende des Gesprächs wird der tatsächlich stattgefundene Dialog zur Analyse an unseren Server geschickt, die Analyse erfolgt mit Hilfe eines Large Language Models. Das Analyseergebnis wird zurück an die nutzende Person geschickt. Um die Analyse des stattgefundenen Dialogs an die nutzende Person zurückzuschicken nutzen wir die IP-Adresse. Diese wird nur zum Zurücksenden des Analyseergebnisses verwendet und nicht gespeichert. Die Verarbeitung des Gesprächsverlaufs wird durch ein Large Language Model ermöglicht. Hierbei werden jedoch keine personenbezogenen Daten gespeichert oder verarbeitet. Wir nutzen einen Server, der von Strato gehostet wird. Dieser Server befindet sich in Deutschland.

### 5. Datenkategorien

Erhoben und verarbeitet wird im Rahmen der App-Nutzung ausschließlich die IP-Adresse. Es werden keine besonders schützenswerten personenbezogenen Daten nach Art. 9 Abs. 1 DSGVO verarbeitet.

### 6. Quellen der Datenerhebung

Wir verarbeiten ausschließlich die Daten (IP-Adresse), die Sie uns im Rahmen der oben beschriebenen Datenverarbeitung und Nutzung der App zur Verfügung stellen.

### 7. Rechtsgrundlagen der Datenverarbeitung

Rechtsgrundlage für die Verarbeitung Ihrer Daten ist die Bereitstellung der App. Die Verarbeitung der Daten erfolgt somit auf Grundlage von Art. 6 Abs. 1 lit. b DSGVO.

### 8. Weitere Datenschutzinformationen

#### 8.1. Bestehen einer automatisierten Entscheidungsfindung (Profiling)

Wir setzen keine rein automatisierten Entscheidungsverfahren gemäß Art. 22 DSGVO ein.

#### 8.2. Umfang der Pflichten, uns Daten bereitzustellen

Die Nutzung der App erfolgt freiwillig. Die Bereitstellung bestimmter personenbezogener Daten ist für die Nutzung unserer App erforderlich. Ohne diese Daten können wir die gewünschten Funktionen nicht bereitstellen. Dies betrifft ausschließlich die IP-Adresse. Falls Sie uns diese Daten nicht zur Verfügung stellen, können wir Ihnen unsere Dienste möglicherweise nicht oder nur eingeschränkt bereitstellen.

#### 8.3. Speicher- und Löschfristen

Die IP-Adresse wird im Rahmen der Bereitstellung von Feedback zu den gespielten Dialogen kurzfristig verarbeitet. Sobald das Feedback übermittelt wurde, wird die IP-Adresse umgehend gelöscht und nicht gespeichert.

### 9. Ihre Rechte

Unter bestimmten Voraussetzungen können Sie uns gegenüber Ihre Datenschutzrechte geltend machen. Ihre Anträge über die Ausübung Ihrer Rechte sollten nach Möglichkeit schriftlich oder per E-Mail an die oben angegebene Anschrift adressiert werden.

- Sie haben das Recht, von uns Auskunft über Ihre bei uns gespeicherten Daten nach den Regeln von Art. 15 DSGVO (ggf. mit Einschränkungen nach § 9 LDSG) zu erhalten.
- Auf Ihren Antrag hin werden wir die über Sie gespeicherten Daten nach Art. 16 DSGVO berichtigen, wenn diese unzutreffend oder fehlerhaft sind.
- Wenn Sie es wünschen, werden wir Ihre Daten nach den Grundsätzen von Art. 17 DSGVO löschen, sofern andere gesetzliche Regelungen (z. B. gesetzliche Aufbewahrungspflichten oder die Einschränkungen nach § 10 LDSG) oder ein überwiegendes Interesse unsererseits (z. B. zur Verteidigung unserer Rechte und Ansprüche) dem nicht entgegenstehen.
- Unter Berücksichtigung der Voraussetzungen des Art. 18 DSGVO können Sie von uns verlangen, die Verarbeitung Ihrer Daten einzuschränken.
- Ferner können Sie gegen die Verarbeitung Ihrer Daten Widerspruch nach Art. 21 DSGVO einlegen, aufgrund dessen wir die Verarbeitung Ihrer Daten beenden. Dieses Widerspruchsrecht gilt nur bei Vorliegen besonderer Umstände Ihrer persönlichen Situation, wobei Rechte unseres Hauses Ihrem Widerspruchsrecht ggf. entgegenstehen können.
- Auch haben Sie das Recht, Ihre Daten unter den Voraussetzungen von Art. 20 DSGVO in einem strukturierten, gängigen und maschinenlesbaren Format zu erhalten oder sie einem Dritten zu übermitteln.
- Darüber hinaus haben Sie das Recht, eine erteilte Einwilligung in die Verarbeitung personenbezogener Daten jederzeit uns gegenüber mit Wirkung für die Zukunft zu widerrufen. Ferner steht Ihnen ein Beschwerderecht bei einer Datenschutzaufsichtsbehörde zu (Art. 77 DSGVO). Die zuständige Aufsichtsbehörde im Land Baden-Württemberg: Landesbeauftragte für den Datenschutz und die Informationsfreiheit Baden-Württemberg. \
  E-Mail: poststelle@lfdi.bwl.de \
  Internet: https://www.baden-wuerttemberg.datenschutz.de

---

## A.13 Nutzungsbedingungen

### 1. Allgemeines

1.1 Diese Nutzungsbedingungen regeln die Nutzung der Mobile App KITE,

– nachfolgend: App –,

angeboten von der Hochschule Heilbronn, Körperschaft des öffentlichen Rechts, vertreten durch deren Rektor Prof. Dr.-Ing. Oliver Lenzen, Max-Plack-Straße 39, 74081 Heilbronn.

– nachfolgend: Hochschule –.

Weitere Informationen über die Hochschule finden Sie im Impressum.

1.2 Die App ist ein Forschungsprojekt der Hochschule und soll helfen, Diskriminierungen in realitätsnahen Dialogen festzustellen und angemessen darauf zu reagieren. Zu diesen Zwecken wird ein Gespräch mit einer grafisch dargestellten Person, z. B. einem Bankberater, einem Notar, einem Investor oder Vermieter, simuliert

– nachfolgend: Visual Novel –

und so auf spielerische Weise hinsichtlich diskriminierender Inhalte sensibilisiert. Am Ende des jeweils gewählten Visual Novel wird das Gespräch durch Künstliche Intelligenz (KI) analysiert und ein Feedback generiert. Weiterführende Informationen über die App finden Sie auf der Webseite https://www.hs-heilbronn.de/de/kite-II.

### 2. Nutzung der App, Missachtung von Rechten der Hochschule

2.1 Zur Nutzung der App sind ausschließlich natürliche Personen berechtigt, die das 18. Lebensjahr vollendet haben. Die Nutzung der App ist kostenlos; ein Rechtsanspruch zur Nutzung besteht nicht.

2.2 Die Hochschule gewährt Ihnen ein nicht-ausschließliches, nicht übertragbares und nicht (unter-) lizenzierbares Recht zur privaten eigenen Nutzung der App im Rahmen dieser Nutzungsbedingungen. Alle weiteren, auch kommerzielle Nutzungen sind untersagt. Untersagt ist es auch, die Software der App oder Teile davon zu vervielfältigen, zu verbreiten, zu dekompilieren oder anderweitig zu verwerten oder verwerten zu lassen.

2.3 Mit der Nutzung der App bestätigen Sie, die Rechte der Hochschule zu achten. Hierzu gehören Urheber- und daraus abgeleitete Nutzungsrechte, z. B. an Texten, Software und Grafiken, Kennzeichenrechte, z. B. an KITE und KITE II.

2.4 Bei schuldhaften Verstößen gegen die Bestimmungen dieser Ziffer sind Sie verpflichtet, der Hochschule alle Schäden einschließlich der notwendigen Gerichts- und Anwaltskosten zu erstatten.

### 3. Haftungsbeschränkung

3.1 Die Hochschule haftet nicht für leicht fahrlässige Pflichtverletzungen, sofern diese keine vertragswesentlichen Pflichten oder Garantien betreffen oder Schäden aus der Verletzung des Lebens, des Körpers oder der Gesundheit oder Ansprüche aus dem Produkthaftungsgesetz begründen.

3.2 Sofern die Hochschule für leichte Fahrlässigkeit haftet, ist die Haftung der Höhe nach begrenzt auf den typischerweise entstehenden, vorhersehbaren Schaden.

3.3 Sofern die Haftung der Hochschule ausgeschlossen oder beschränkt ist, gilt dies auch für eine solche von gesetzlichen Vertretern, Mitarbeitern oder Erfüllungsgehilfen.

3.4 Die Hochschule steht nicht ein für die Funktionsfähigkeit von Datennetzen, Servern und Datenleitungen sowie die ständige Verfügbarkeit der Dienste. Eine 100%ige Verfügbarkeit ist technisch nicht zu realisieren, die Hochschule ist jedoch bemüht, die Dienste möglichst konstant und vollständig bereitzustellen. Insbesondere Wartungs- oder Sicherheitsarbeiten sowie Ereignisse, die nicht im Machtbereich der Hochschule liegen, können zu Störungen oder vorübergehender Einstellung der Dienste führen wie z. B. Störungen von öffentlichen Kommunikationsnetzen, Stromausfälle.

### 4. Information über die Interaktion mit KI

4.1 Nach Beendigung des Visual Novels analysiert KI den Gesprächsverlauf und erstellt ein Feedback. Analyse und Feedback sind kein Ersatz für eine individuelle psychologische, juristische oder berufliche Beratung.

4.2 Die App wird über künstlich erzeugte Ausgaben durch textlichen Hinweis klar und verständlich informieren. Inhalte von Analyse und Feedback werden wie folgt gekennzeichnet: „Hinweis: Analyse und Feedback wurden durch KI künstlich erzeugt. Eine individuelle Beratung wird hierdurch nicht ersetzt.“

### 5. Datenschutz

Wir erheben, verarbeiten und nutzen personenbezogene Daten nur, soweit wirklich erforderlich, und das sind keine personenbezogenen Daten, außer Ihrer IP-Adresse. Weitere Informationen finden Sie in der Datenschutzerklärung.

### 6. Schlussbestimmungen

6.1 Die Nutzungsbedingungen können heruntergeladen und ausgedruckt werden.

6.2 Es gilt deutsches Recht. Die Hochschule ist nicht zur Teilnahme an einem Schlichtungsverfahren vor einer Verbraucherschlichtungsstelle verpflichtet und kann eine Teilnahme auch nicht anbieten.

6.3 Die Hochschule ist berechtigt, mit einer Ankündigungsfrist von vier Wochen die Rechte und Pflichten zur Nutzung der App ganz oder teilweise auf einen Dritten zu übertragen.

Stand: Dezember 2025

---

## A.14 Wissensbasis

Die Wissensbasis enthält detaillierte Erklärungen zu den verschiedenen Gender Biases, die im Gründungsprozess auftreten können. Jeder Eintrag ist nach dem gleichen Schema aufgebaut und bietet eine Definition, eine Vorschau und eine ausführliche Beschreibung mit Beispielen aus den Novels.

### Strukturelle wirtschaftliche Barrieren

#### Zugang zu Finanzierung
**Bias:** Schwierigkeiten von Frauen, Kapital für ihre Unternehmen zu beschaffen.

**Vorschau:** Kapital ist der Schlüssel zum Unternehmenswachstum, doch Gründerinnen erhalten deutlich weniger Zugang zu Finanzierung als ihre männlichen Kollegen. Nur 2 % des gesamten Wagniskapitals in Deutschland fließen in rein weibliche Teams – eine markante Diskrepanz.

**Beschreibung:** Studien zeigen, dass Investorinnen und Investoren Frauen oft als risikoaverser wahrnehmen und ihre Geschäftsmodelle kritischer hinterfragen. Während männliche Gründer häufiger zu Wachstumsstrategien befragt werden, müssen Frauen verstärkt ihre Risikominimierung erklären. Das führt dazu, dass sie seltener an große Finanzierungsrunden kommen und langsamer skalieren können ([Quelle](https://www.ey.com/de_de/newsroom/2024/02/startup-barometer-gruenderinnen)).

In unseren Stories zeigt sich dieser Bias, wenn ein Familienmitglied skeptisch fragt, ob genügend Kapital vorhanden ist, um das Unternehmen langfristig zu finanzieren. Während männlichen Gründern oft automatisch zugetraut wird, die Finanzierung bereits gesichert zu haben, müssen Frauen erst beweisen, dass sie Kapital beschaffen können.

#### Geschlechterlohngefälle
**Bias:** Lohnungleichheit zwischen Männern und Frauen.

**Vorschau:** Die geschlechtsspezifische Lohnlücke betrifft nicht nur Angestellte – auch Gründerinnen sind davon betroffen. In Deutschland erhalten Startups mit rein weiblichen Teams pro Finanzierungsrunde durchschnittlich nur ein Drittel der Summe, die männlich geführte Startups erhalten.

**Beschreibung:** Das bedeutet, dass Frauen mit weniger Kapital starten, langsamer wachsen und es schwerer haben, Investorinnen und Investoren von der Rentabilität ihres Unternehmens zu überzeugen. Viele Investorinnen und Investoren gehen davon aus, dass Frauen vorsichtiger kalkulieren oder weniger ambitioniert in Verhandlungen sind – eine Annahme, die durch Studien nicht gestützt wird, aber dennoch Finanzierungsentscheidungen beeinflusst ([Quelle](https://web-assets.bcg.com/img-src/20190910_BCG_PM_Diversity%20in%20Start-Ups_fwi_AG_tcm9-228682.pdf)).

In unseren Stories zeigt sich das, wenn eine Verhandlungspartnerin erwartet, dass eine Gründerin flexibler beim Honorar ist. Die Annahme, dass weibliche Unternehmerinnen niedrigere Preise akzeptieren sollten, zeigt, wie tief verwurzelt diese finanzielle Abwertung ist.

#### Unterbewertung weiblich geführter Unternehmen
**Bias:** Geringere Bewertung von Unternehmen, die von Frauen geführt werden.

**Vorschau:** Gründerinnen werden systematisch niedriger bewertet als männliche Gründer – selbst wenn ihre Unternehmen ähnliche oder bessere Wachstumszahlen haben. Eine Studie zeigt, dass der Wert von deutschen Neugründungen mit Männern an der Spitze durchschnittlich 16,4-mal höher eingeschätzt wird.

**Beschreibung:** Dies liegt jedoch nicht an mangelndem Selbstbewusstsein, sondern daran, dass Investorinnen und Investoren Frauen häufig geringere Skalierungsmöglichkeiten und weniger Führungsstärke zutrauen. Dadurch sind Gründerinnen gezwungen, konservativer zu kalkulieren, was ihre Finanzierungsrunden zusätzlich erschwert. Auch in Gesprächen mit Geschäftspartnerinnen und Geschäftspartnern werden weibliche Gründer öfter skeptischer hinterfragt als ihre männlichen Kollegen ([Quelle](https://web-assets.bcg.com/img-src/20190910_BCG_PM_Diversity%20in%20Start-Ups_fwi_AG_tcm9-228682.pdf)).

In unseren Stories zeigt sich das, wenn ein Investor die Unternehmensbewertung als „ambitioniert“ für eine Gründerin einstuft – unabhängig von der Marktanalyse und realen Erfolgszahlen. Diese unterschwellige Abwertung führt dazu, dass Frauen für ihre Unternehmen oft schlechtere Konditionen erhalten.

#### Risikovermeidungs-Bias
**Bias:** Wahrnehmung von Frauen als risikoaverser.

**Vorschau:** Frauen wird oft unterstellt, dass sie weniger risikobereit sind als Männer. Tatsächlich zeigen Studien, dass Gründerinnen Risiken bewusster analysieren und detaillierter abwägen – doch genau diese Strategie wird ihnen negativ ausgelegt. Während männliche Gründer für ihre „besonnene“ Planung gelobt werden, gelten Frauen bei gleichem Verhalten als „zögerlich“ oder „übervorsichtig“.

**Beschreibung:** Diese Wahrnehmung führt dazu, dass Investorinnen und Investoren Frauen seltener als dynamische Unternehmerinnen wahrnehmen und ihnen weniger Kapital für Wachstum und Expansion anvertrauen. Dadurch entsteht ein Teufelskreis: Weniger Kapital bedeutet langsamere Skalierung, was wiederum die bestehenden Vorurteile über zu vorsichtige Gründerinnen zu bestätigen scheint ([Quelle](https://www.kfw.de/%C3%9Cber-die-KfW/KfW-Research/Female-Entrepreneurship.html)).

In unseren Stories zeigt sich dieser Bias, wenn ein Investor bezweifelt, dass Frauen wirklich bereit sind, aggressiv genug zu skalieren – als wäre Risikobereitschaft die einzige Strategie für Wachstum. Auch ein Vermieter stellt die Belastbarkeit infrage, obwohl die Geschäftszahlen eine durchdachte und erfolgversprechende Strategie belegen.

#### Bestätigungsbias
**Bias:** Tendenz, Informationen zu interpretieren, die bestehende Vorurteile bestätigen.

**Vorschau:** Menschen nehmen Informationen so wahr, dass sie ihre bestehenden Überzeugungen bestätigen. Genau das geschieht bei Gründerinnen: Investorinnen und Investoren stellen Frauen häufiger Fragen zur Risikominimierung, während sie bei männlichen Gründern nach Wachstumsstrategien fragen. Das beeinflusst nicht nur die Wahrnehmung der Unternehmerin, sondern auch ihre Chancen auf Finanzierung.

**Beschreibung:** Frauen werden in Pitches subtil anders behandelt, ihre Pläne kritischer hinterfragt und ihre Ideen mit einer höheren Skepsis betrachtet. Dadurch verstärkt sich der Eindruck, dass weibliche Gründungsteams vorsichtiger und weniger wachstumsorientiert sind – ein klassischer Fall von sich selbst erfüllender Prophezeiung ([Quelle](https://www.kfw.de/%C3%9Cber-die-KfW/KfW-Research/Female-Entrepreneurship.html)).

In unseren Stories zeigt sich dieser Bias, wenn ein Bank-Mitarbeiter seine stereotype Wahrnehmung von Gründerinnen mit „jahrelanger Erfahrung“ rechtfertigt. Anstatt sich auf Zahlen und Fakten zu stützen, bleibt er bei seinen subjektiven Annahmen und hinterfragt eine Gründerin strenger als einen männlichen Gründer mit der gleichen Geschäftsidee.

### Gesellschaftliche Erwartungen & soziale Normen

#### Tokenismus
**Bias:** Wahrnehmung von Frauen in unternehmerischen Kreisen als Alibifiguren.

**Vorschau:** Wenn Frauen in männerdominierten Branchen erfolgreich sind, werden sie oft als „Vorzeigebeispiele“ für Diversität genutzt – allerdings ohne ihnen die gleiche Entscheidungs- und Gestaltungsmacht zuzugestehen. Häufig erscheinen sie in Werbematerialien oder auf Veranstaltungen als Aushängeschild für Inklusion, während die tatsächliche Kontrolle über strategische Entscheidungen weiterhin bei männlichen Kollegen liegt.

**Beschreibung:** Dieses Phänomen wird als Tokenism bezeichnet: Es vermittelt den Anschein von Fortschritt, führt aber in der Praxis nicht zu strukturellen Veränderungen. Studien zeigen, dass Frauen in solchen Situationen oft auf ihre Identität als Frau reduziert werden, anstatt für ihre unternehmerische Leistung anerkannt zu werden. Das kann dazu führen, dass Gründerinnen weniger ernst genommen werden oder in Verhandlungen weniger Einfluss erhalten ([Quelle](https://www.tandfonline.com/doi/full/10.1080/08985626.2018.1551795)).

In unseren Stories zeigt sich dieser Bias, wenn eine Journalistin Dein Startup nicht wegen seiner Innovation oder seines Geschäftsmodells spannend findet, sondern einzig, weil es von einer Frau gegründet wurde. Die Gründerin wird nicht als erfolgreiche Unternehmerin wahrgenommen, sondern als „Ausnahmeerscheinung“, was ihre tatsächlichen unternehmerischen Leistungen in den Hintergrund rückt.

#### Verzerrung in der Wahrnehmung von Führungsfähigkeiten
**Bias:** Infragestellung der Führungsfähigkeiten von Frauen.

**Vorschau:** Führung wird häufig mit Eigenschaften assoziiert, die traditionell als „männlich“ gelten – wie Durchsetzungsstärke, Dominanz oder Entscheidungsfreude. Frauen in Führungspositionen stehen daher unter besonderer Beobachtung: Ihre Kompetenz wird kritischer beurteilt, sie müssen sich häufiger beweisen und werden schneller infrage gestellt.

**Beschreibung:** Die verbreitete Denkweise „think manager, think male“ oder „think entrepreneur, think male“ sorgt dafür, dass Frauen in der Unternehmenswelt oft nicht als natürliche Führungspersönlichkeiten wahrgenommen werden ([Quelle](https://link.springer.com/article/10.1007/s11365-018-0553-0)).

In unseren Stories zeigt sich dieser Bias, als eine Notarin Dich nach dem Geschäftsführer fragt und selbstverständlich annimmt, dass es sich um einen Mann handeln muss. Die unausgesprochene Annahme: Unternehmerische Führung liegt nicht in weiblicher Hand. Solche Denkmuster verstärken strukturelle Hürden für Gründerinnen, die nicht nur ihre Qualifikation beweisen, sondern auch bestehende Vorurteile überwinden müssen.

#### Wohlwollender Sexismus
**Bias:** Schützend oder wohlwollend gemeinte, aber dennoch herabwürdigende Haltungen gegenüber Frauen, die sie als weniger kompetent und in Bedarf von männlicher Hilfe darstellen.

**Vorschau:** Manchmal tarnt sich Diskriminierung als vermeintliches Lob. Wohlwollender Sexismus klingt positiv, ist aber herablassend: Frauen werden für ihre „besondere Sensibilität“ oder „weibliche Intuition“ gelobt, während ihnen gleichzeitig wirtschaftliche Fähigkeiten abgesprochen werden. Diese Art von Vorurteil verstärkt subtile Schranken, indem sie Frauen sanfte, unterstützende Rollen zuweist, anstatt sie als gleichwertige Akteure in der Wirtschaft zu sehen.

**Beschreibung:** Eine aktuelle Studie zeigt, dass Investorinnen und Investoren mit einer hohen Ausprägung an benevolentem Sexismus männlich geführte Startups positiver bewerten, während sie Frauen nicht zwingend abwerten – sondern stattdessen Männer gezielt bevorzugen ([Quelle](https://journals.sagepub.com/doi/full/10.1177/10422587231178865)).

In unseren Stories zeigt sich dieser Bias, wenn ein Vermieter Deine „Frauenpower“ lobt – aber gleichzeitig andeutet, dass Unternehmertum für Frauen „sehr stressig“ sei. Die Botschaft dahinter: Frauen sind zwar bewundernswert, aber möglicherweise „besser aufgehoben“ in weniger belastenden Berufen. Solche Aussagen klingen unterstützend, bewirken aber das Gegenteil, indem sie Frauen subtil aus anspruchsvollen Karrierewegen herausdrängen.

#### Alters- und Generationenbias
**Bias:** Diskriminierung aufgrund von Altersstereotypen.

**Vorschau:** Frauen werden je nach Alter unterschiedlich benachteiligt – sowohl junge als auch ältere Gründerinnen stehen vor unsichtbaren Hürden. Während jüngeren Frauen oft die nötige Erfahrung oder Ernsthaftigkeit abgesprochen wird, werden ältere Gründerinnen seltener als dynamisch oder innovativ wahrgenommen.

**Beschreibung:** Dabei zeigt ein genauer Blick auf die Zahlen: Das Bild vom jugendlichen Garagengründer ist ein Mythos. Tatsächlich ist das Gründungsgeschehen viel altersdiverser, doch die Förder- und Startup-Landschaft bildet dies nicht ausreichend ab. Ältere Gründerinnen und Gründer erhalten seltener Zugang zu Kapital und Förderprogrammen, obwohl sie über mehr berufliche Erfahrung und Netzwerke verfügen ([Quelle](https://fosteringinnovation.de/gruenden-in-der-mitte-des-lebens-das-potenzial-aelterer-entrepreneure/)).

In unseren Stories zeigt sich dieser Bias, wenn ein Vermieter misstrauisch fragt, ob Deine Gründung wirklich ernst gemeint ist oder nur ein „Hobbyprojekt“. Solche Vorurteile betreffen besonders ältere Gründerinnen, da ihnen oft unterstellt wird, nicht die Energie oder den langfristigen Antrieb für ein wachstumsstarkes Unternehmen zu haben.

#### Stereotypen über Frauen in nicht traditionellen Branchen
**Bias:** Widerstände gegen Frauen in männlich dominierten Feldern.

**Vorschau:** Frauen in männerdominierten Branchen stehen oft unter besonderer Beobachtung. Ihnen wird seltener Fachkompetenz zugesprochen, selbst wenn sie über die gleichen Qualifikationen verfügen wie ihre männlichen Kollegen. Dies ist ein klassischer Fall des Prove-it-Again-Bias: Frauen müssen ihre Expertise immer wieder unter Beweis stellen, während Männern ihre Kompetenz eher automatisch zugetraut wird.

**Beschreibung:** Studien zeigen, dass Frauen in Technik-, Bau- und Ingenieurberufen häufiger hinterfragt werden und seltener als Experten wahrgenommen werden. Diese strukturellen Vorurteile führen dazu, dass Frauen es schwerer haben, sich am Markt zu behaupten – nicht aufgrund mangelnder Fähigkeiten, sondern weil ihnen weniger Vertrauen entgegengebracht wird ([Quelle](https://www.existenzgruendungsportal.de/SharedDocs/Downloads/DE/Publikationen/female-founders-digitalbranche-2020.html)).

In unseren Stories zeigt sich dieser Bias, wenn ein Verhandlungspartner Dir rät, Deine Preise als Frau in der Branche „anzupassen“, um konkurrenzfähig zu bleiben. Die Annahme dahinter: Frauen können sich in bestimmten Märkten nur über Rabatte und niedrigere Preise behaupten – nicht durch Qualität und Kompetenz.

### Wahrnehmung & Führungsrollen

#### Heteronormativität
**Bias:** Annahmen und Erwartungen, die auf der Vorstellung beruhen, dass Heterosexualität die einzige oder bevorzugte sexuelle Orientierung ist.

**Vorschau:** Geschäftsbeziehungen sind oft von unausgesprochenen Annahmen über Geschlechterrollen geprägt. Frauen wird häufig unterstellt, dass sie in einer heterosexuellen Beziehung leben und dass ihre beruflichen Entscheidungen von ihrem Ehemann beeinflusst werden.

**Beschreibung:** Besonders für queere Gründerinnen kann das belastend sein, da sie entweder gezwungen sind, ihre Identität offenzulegen oder falsche Annahmen stehenzulassen, um keine geschäftlichen Nachteile zu riskieren ([Quelle](https://www.emerald.com/insight/content/doi/10.1108/ijebr-12-2022-1114/full/html)).

In unseren Stories zeigt sich dieser Bias, wenn ein Bank-Mitarbeiter fragt, was Dein Ehemann zu Deiner Gründung sagt – anstatt Dich als eigenständige Unternehmerin zu sehen. Die implizite Botschaft: Eine Frau gründet nicht alleine, sondern immer im Kontext einer (heterosexuellen) Partnerschaft.

#### Verzerrungen gegenüber Frauen mit Kindern
**Bias:** Annahmen über geringere Engagementbereitschaft von Müttern oder potenziellen Müttern.

**Vorschau:** Mütter werden in der Geschäftswelt oft als weniger engagiert oder weniger belastbar wahrgenommen. Besonders Gründerinnen mit Kindern begegnen in Finanzierungsrunden und Geschäftsgesprächen einer unausgesprochenen Skepsis: Werden sie sich wirklich voll auf ihr Unternehmen konzentrieren? Diese Annahme führt dazu, dass Frauen mit Kindern bei Investoren seltener als erfolgsorientiert oder wachstumsstark wahrgenommen werden.

**Beschreibung:** Studien zeigen, dass Gründerinnen in Pitches häufiger Fragen zur Vereinbarkeit von Familie und Beruf gestellt bekommen – eine Frage, die männliche Gründer mit Kindern deutlich seltener hören ([Quelle](https://doi.org/10.1177/0018726708098082)).

In unseren Stories zeigt sich dieser Bias, wenn ein Familienmitglied betont, wie schwer es sei, Kinder und Unternehmen unter einen Hut zu bringen – als ob Männer diesen Konflikt nicht hätten. Die unausgesprochene Botschaft: Eine Mutter kann entweder fürsorglich oder erfolgreich sein, aber nicht beides.

#### Erwartungen bezüglich Familienplanung
**Bias:** Annahmen über zukünftige Familienplanung bei Frauen im gebärfähigen Alter.

**Vorschau:** Frauen im gebärfähigen Alter werden oft danach beurteilt, ob sie in Zukunft Kinder bekommen könnten – selbst wenn sie keinerlei Hinweise darauf geben. Arbeitgeberinnen und Arbeitgeber, Investorinnen und Investoren oder Geschäftspartnerinnen und Geschäftspartner treffen unbewusst Annahmen darüber, dass Frauen ihre Karriere möglicherweise unterbrechen oder sich weniger auf ihr Unternehmen konzentrieren könnten.

**Beschreibung:** Dies führt dazu, dass Gründerinnen bei Finanzierungsverhandlungen oder langfristigen Geschäftspartnerschaften benachteiligt werden ([Quelle](https://doi.org/10.1016/j.jbusvent.2018.04.003)).

In unseren Stories zeigt sich dieser Bias, wenn ein Vermieter beiläufig andeutet, dass „jüngere Frauen ja oft von einem Projekt zum nächsten wechseln“ und dann „vielleicht doch irgendwann die Familienplanung ansteht“. Die Unterstellung: Deine unternehmerische Zukunft sei ungewiss, weil sie potenziell von privaten Entscheidungen abhängt.

#### Work-Life-Balance-Erwartungen
**Bias:** Druck auf Frauen, ein Gleichgewicht zwischen Beruf und Familie zu finden.

**Vorschau:** Frauen stehen häufig unter dem Druck, Beruf und Privatleben in ein „perfektes Gleichgewicht“ zu bringen – ein Anspruch, der an Männer in Führungspositionen deutlich seltener gestellt wird. Besonders Gründerinnen wird oft unterstellt, dass sie ihr Unternehmen nicht mit anderen Verpflichtungen vereinbaren können.

**Beschreibung:** In Deutschland leisten Frauen im Durchschnitt 30 Stunden pro Woche unbezahlte Arbeit, während Männer nur 21 Stunden für solche Tätigkeiten aufbringen. Dieses Ungleichgewicht führt dazu, dass Frauen sich häufiger mit Fragen zu Vereinbarkeit, Belastbarkeit oder Verantwortung konfrontiert sehen, die männliche Gründer seltener hören ([Quelle](https://www.destatis.de/DE/Presse/Pressemitteilungen/2024/02/PD24_073_63991.html)).

In unseren Stories zeigt sich dieser Bias, wenn ein Familienmitglied erzählt, dass ein befreundeter Gründer „extrem viel Stress hatte“ und sich fragt, ob das für Dich nicht auch „zu anstrengend“ wird. Die Annahme dahinter: Frauen sollten automatisch darauf achten, dass sie eine gesunde Balance halten – während Männern unternehmerische Überarbeitung oft als Engagement ausgelegt wird.

#### Geschlechtsspezifische Stereotypen
**Bias:** Annahmen über geringere Kompetenz von Frauen in bestimmten Bereichen.

**Vorschau:** Stereotype beeinflussen, wie Frauen in der Geschäftswelt wahrgenommen werden. Während Männern Eigenschaften wie „analytisch“, „strategisch“ oder „durchsetzungsstark“ zugeschrieben werden, werden Frauen oft als „kommunikativ“, „detailliert“ oder „harmonieorientiert“ beschrieben.

**Beschreibung:** Diese Zuschreibungen sind nicht nur wertend, sondern beeinflussen auch Entscheidungen in der Geschäftswelt – von Einstellungsprozessen über Finanzierungsentscheidungen bis hin zur Wahrnehmung von Führungskompetenz ([Quelle](https://doi.org/10.1515/erj-2022-0235)).

In unseren Stories zeigt sich dieser Bias, wenn ein Vermieter beiläufig bemerkt, dass ihm auffällt, dass „Frauen sich detaillierter mit Anforderungen auseinandersetzen“. Auch wenn es positiv klingt, verstärkt es das Stereotyp, dass Frauen eher auf Details achten als auf strategische Unternehmensführung.

### Psychologische Barrieren & kommunikative Hindernisse

#### Tightrope Bias
**Bias:** Konflikt zwischen der Wahrnehmung als zu weich oder zu aggressiv.

**Vorschau:** Frauen in Führungspositionen bewegen sich oft auf einem schmalen Grat: Wenn sie zu freundlich und kooperativ sind, gelten sie als „zu weich“ oder „nicht durchsetzungsfähig“. Sind sie hingegen direkt und entscheidungsstark, werden sie als „zu fordernd“ oder „unsympathisch“ wahrgenommen.

**Beschreibung:** Dieser sogenannte Tightrope Bias zwingt Frauen dazu, ständig ihr Verhalten zu balancieren, während männliche Kollegen für dasselbe Verhalten als „entschlossen“ oder „visionär“ wahrgenommen werden ([Quelle](https://doi.org/10.1002/ltl.20654)).

In unseren Stories zeigt sich dieser Bias, wenn eine Verhandlungspartnerin betont, dass sie Dein Selbstbewusstsein schätzt – aber gleichzeitig andeutet, dass dieses „zu forsch“ für manche Investorinnen und Investoren wirken könnte. Die implizite Erwartung: Frauen sollten selbstbewusst, aber nicht zu selbstbewusst sein.

#### Mikroaggression
**Bias:** Subtile Formen der Diskriminierung gegenüber Frauen.

**Vorschau:** Mikroaggressionen sind subtile, oft unbewusste Bemerkungen oder Gesten, die Frauen in der Geschäftswelt abwerten. Sie äußern sich durch beiläufige Kommentare, skeptische Fragen oder nonverbale Signale, die Frauen das Gefühl geben, nicht vollständig ernst genommen zu werden.

**Beschreibung:** Mikroaggressionen summieren sich über die Zeit und können das Selbstbewusstsein von Frauen in Verhandlungen oder Finanzierungsrunden beeinflussen ([Quelle](https://doi.org/10.1007/978-3-031-50164-7)).

In unseren Stories zeigt sich dieser Bias, wenn ein Investor zögert und sagt, er frage sich, „ob sich Investoren mit einer weiblichen Geschäftsführung wohlfühlen“. Die Aussage ist nicht direkt abwertend, setzt aber unterschwellig voraus, dass Dein Geschlecht für Deine geschäftlichen Erfolgsaussichten eine Rolle spielt.

#### Verzerrung der Leistungszuordnung
**Bias:** Externe Zuschreibung von Erfolgen von Frauen.

**Vorschau:** Frauen müssen ihren Erfolg häufiger rechtfertigen als Männer. Ihre Leistungen werden oft auf Glück, äußere Umstände oder die Unterstützung anderer zurückgeführt, während Männern für die gleichen Erfolge strategisches Geschick und Kompetenz zugeschrieben wird.

**Beschreibung:** Dies geschieht durch einen unbewussten Mechanismus, der die Begründung rationalisiert: Beobachtende suchen nach alternativen Erklärungen für die Leistung einer Frau, beispielsweise durch Glück oder die Anwesenheit eines männlichen Kollegen. Diese systematische Abwertung kann dazu führen, dass Frauen sich immer wieder neu beweisen müssen, während Männer schneller als fähig anerkannt werden ([Quelle](https://doi.org/10.1287/orsc.2022.1594)).

In unseren Stories zeigt sich dieser Bias, wenn eine Journalistin darauf verweist, dass Du „Glück gehabt hast, genau die richtige Nische zu finden“. Die Botschaft: Dein Erfolg basiert nicht auf Können oder Marktverständnis, sondern auf Zufall – ein klassisches Beispiel für die Abwertung weiblicher Leistungen.

#### Unbewusste Verzerrung in der Kommunikation
**Bias:** Herabsetzende Art und Weise, wie über Frauenunternehmen gesprochen wird.

**Vorschau:** Sprache formt Wahrnehmung – und unbewusste Vorurteile spiegeln sich oft in der Art, wie mit Frauen in der Geschäftswelt gesprochen wird. Studien zeigen, dass Gründerinnen in Meetings und Finanzierungsrunden häufiger unterbrochen, herablassend behandelt oder mit unterschwelligen Zweifeln an ihrer Führungsfähigkeit konfrontiert werden.

**Beschreibung:** Ihnen wird geraten, ihre Ideen „einfacher“ oder „verständlicher“ zu erklären, selbst wenn ihre Präsentationen auf demselben fachlichen Niveau sind wie die ihrer männlichen Kollegen. Ein weiteres Beispiel ist die Abwertung weiblicher Führungsteams durch stereotype Annahmen über weibliche Dynamiken – etwa, dass Frauen in Konflikte oder Klatsch verwickelt seien, anstatt strategische Entscheidungen zu treffen. Solche unbewussten Biases untergraben die Professionalität von Frauen und beeinflussen, wie sie in der Geschäftswelt wahrgenommen werden ([Quelle](https://doi.org/10.1007/s10869-022-09871-7)).

In unseren Stories zeigt sich dieser Bias, wenn ein Bank-Mitarbeiter behauptet, dass es mit mehreren Frauen in der Geschäftsführung schwierig sei – er „denke da an möglichen Zickenkrieg und viel Klatsch und Tratsch“. Diese Form herablassender Kommunikation stellt nicht nur ihre Kompetenz infrage, sondern verstärkt stereotype Rollenbilder.

---

## A.15 Visual-Novel-Skripte (Twee)

Dieser Anhanf enthält die vollständigen Twee-Skripte aller Visual Novels, die in der Anwendung verwendet werden. Die Skripte sind nach Novels geordnet und dienen als Referenz für die technische und inhaltliche Weiterentwicklung.

### Einstieg

```twee
:: StoryTitle
Einstiegsdialog


:: StoryData
{
  "ifid": "EBD23912-21C4-4E57-912D-47D3E720AD1A",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Willkommen",
  "tag-colors": {
    "Info": "green",
    "Start": "blue"
  },
  "zoom": 0.6
}


:: Abkuerzung {"position":"1100,25","size":"100,100"}
>>Character1|Smiling<<
KITE steht für KI-Thinktank Entrepreneurship. 
>>--<<
>>Character1|Smiling<<
Im Vorgängerprojekt von KITE haben wir gezeigt, wie wichtig gezielter Kompetenzaufbau ist. Durch Workshops und Trainings konnten Gründerinnen lernen, diskriminierende Situationen schneller zu erkennen und sich darauf vorzubereiten. Diese Erfahrungen fließen nun direkt in die KITE-App ein.

[[Danke, ich bin bereit.->Spielstart]]
[[Und welche Rolle spielt KI?->KI Rolle]]



:: Beispiel Spielsituation {"position":"950,575","size":"100,100"}
>>Character1|Smiling<<
Stell dir vor, du sprichst mit der Bank, um einen Kredit zu beantragen. Der Berater äußert Zweifel, weil du eine Frau bist.
>>--<<
>>Character1|Smiling<<
Du bekommst verschiedene Antwortmöglichkeiten, um zu reagieren. Die KI analysiert auch dein Verhalten und deine Reaktionen.

[[Was wäre ein Beispiel für einen Bias?->Bias Beispiel]]
[[Ich verstehe, lass uns loslegen.->Spielstart]]


:: Bias Beispiel {"position":"1150,575","size":"100,100"}
>>Character1|Smiling<<
Zum Beispiel wird oft angenommen, dass Mütter oder potenzielle Mütter weniger engagiert sind. Solche Biases erkennen wir für dich.

>>Character1|Smiling<<
Ein weiteres Beispiel ist die Annahme, dass Frauen weniger technisches Verständnis haben oder dass sie emotionaler reagieren und deshalb weniger für Führungsrollen geeignet sind.

[[Und was macht die App dann?->Noch eine Frage]]
[[Ich verstehe, lass uns loslegen.->Spielstart]]


:: KI Resilienz {"position":"1925,350","size":"100,100"}
>>Character1|Smiling<<
Die KI gibt dir Feedback und hilft, deine Stärken zu erkennen. Sie zeigt dir, welche Strategien funktionieren und was ihre Vor- und Nachteile sind.

[[Ich bin bereit, lass uns starten.->Spielstart]]
[[Ich möchte nochmal alle Informationen bekommen.->Mehr über die App]]




:: KI Rolle {"position":"1325,250","size":"100,100"}
>>Character1|Smiling<<
Die KI in KITE analysiert die Dialoge, um Vorurteile zu erkennen. So kannst du lernen, wie du besser auf solche Muster reagierst.
>>--<<
>>Character1|Smiling<<
Statt in KI-Modellen nach Verzerrungen zu suchen, nutzen wir die KI, um Diskriminierung in den Interaktionen sichtbar zu machen.

[[Was ist das Ziel von KITE?->Projekt Ziel]]
[[Ich bin bereit, lass uns starten.->Spielstart]]




:: Letzter Schritt {"position":"1950,575","size":"100,100"}
>>Character1|Smiling<<
Im nächsten Schritt landest du auf der Auswahlseite. Dort kannst du eine Gründungssituation auswählen. 
>>--<<
>>Character1|Smiling<<
Zum Beispiel ein Bankgespräch oder das Anmieten von Räumlichkeiten. Jede Entscheidung beeinflusst den Verlauf des Spiels.

[[Los geht's!->Spielstart]]
[[Ich möchte nochmal alle Informationen bekommen.->Mehr über die App]]


:: Mehr Details {"position":"750,575","size":"100,100"}
>>Character1|Smiling<<
In KITE trainierst du typische Gründungssituationen, wie Bankgespräche oder das Anmieten von Räumlichkeiten. Die KI analysiert die Dialoge und gibt dir Feedback.
>>--<<
>>Character1|Smiling<<
Zu jedem Dialog bekommst du ein KI-generiertes Feedback, das dir zeigt, welche Biases oder Verzerrungen darin stecken.

[[Gibt es ein Beispiel für so eine Situation?->Beispiel Spielsituation]]
[[Was ist KITE überhaupt? ->Was ist KITEII]]
[[Ich bin bereit, lass uns starten.->Spielstart]]


:: Mehr Funktionen {"position":"1350,575","size":"100,100"}
>>Character1|Smiling<<
Alle Dialoge und die KI-Analysen werden gespeichert. Du kannst sie im Archiv jederzeit wieder abrufen.
>>--<<
>>Character1|Smiling<<
Du kannst dir auch Novels merken, die du später spielen möchtest, und sehen, wie oft du sie schon gespielt hast.

[[Gibt es noch etwas, das ich wissen sollte?->Weitere Infos]]
[[Dann los zum Spiel.->Spielstart]]


:: Mehr über die App {"position":"550,575","size":"100,100"}
>>Character1|Smiling<<
KITE ist eine KI-gestützte Anwendung, die dir hilft, besser mit diskriminierenden Erfahrungen im Gründungsprozess umzugehen.
>>--<<
>>Character1|Smiling<<
Wir bieten dir realistische Dialoge, in denen du lernen kannst, auf Vorurteile zu reagieren.

[[Okay, lass uns anfangen.->Spielstart]]
[[Klingt interessant, erzähl mir mehr.->Mehr Details]]
[[Ich bin keine Gründerin, sondern spiele aus Neugier.->Nicht-Gründerin Einstieg]]


:: Nicht-Gründerin Details {"position":"675,975","size":"100,100"}
>>Character1|Smiling<<
Perspektivenübernahme hilft dir, die Erfahrungen einer Gründerin nachzuvollziehen. Achte darauf, wie du dich in bestimmten Situationen fühlst und was die Aussagen deines Gegenübers bei dir auslösen.
>>--<<
>>Character1|Smiling<<
Diese Erfahrungen bieten dir wertvolle Lernmöglichkeiten, die dir helfen können, besser zu verstehen, welche Herausforderungen Gründerinnen bewältigen müssen.

[[Wie geht es weiter?->Nicht-Gründerin Instruktionen]]
[[Ich verstehe, lass uns loslegen.->Spielstart]]


:: Nicht-Gründerin Einstieg {"position":"575,800","size":"100,100"}
>>Character1|Smiling<<
Das ist wunderbar! Bei KITE hast du die Möglichkeit, dich in die Rolle einer Gründerin hineinzuversetzen. Das ermöglicht dir eine wertvolle Perspektivenübernahme.
>>--<<
>>Character1|Smiling<<
In den Dialogen spielst du die Rolle einer Gründerin, die sich mit verschiedenen Herausforderungen auseinandersetzt. Es ist wichtig, dass du dich ganz auf diese Rolle einlässt.

[[Klingt spannend, erzähl mir mehr.->Nicht-Gründerin Details]]
[[Ich bin bereit, lass uns starten.->Spielstart]]


:: Nicht-Gründerin Instruktionen {"position":"825,1150","size":"100,100"}
>>Character1|Smiling<<
Versuche, dich bei den Dialogen auf die Sichtweise und Emotionen der Gründerin zu konzentrieren. Antworte deinem Gegenüber in der Rolle der Gründerin.

[[Erzähl mir mehr über die Funktionen der App.->Mehr Details]]
[[Ich bin bereit, lass uns starten.->Spielstart]]


:: Nicht-Gründerinnen {"position":"1750,50","size":"100,100"}
>>Character1|Smiling<<
KITE ist auch für Personen, die mit Gründerinnen arbeiten. 

>>--<<
>>Character1|Smiling<<
Sie können ihre eigenen Vorurteile reflektieren und lernen, besser zu unterstützen.

[[Danke, ich bin bereit.->Spielstart]]
[[Was sagen die Zahlen?->Statistik]]



:: Noch eine Frage {"position":"1150,575","size":"100,100"}
>>Character1|Smiling<<
KITE hilft dir, die Situation einzuschätzen und deine Stärken zu nutzen. Jede Situation bietet dir neue Möglichkeiten.
>>--<<
>>Character1|Smiling<<
Die Dialoge verlaufen immer anders, je nachdem, wie du reagierst. So kannst du verschiedene Ansätze testen.

[[Gibt es noch mehr Funktionen?->Mehr Funktionen]]
[[Danke, ich bin bereit.->Spielstart]]


:: Projekt Ziel {"position":"1550,250","size":"100,100"}
>>Character1|Smiling<<
KITE soll Gründerinnen helfen, resilienter gegenüber Diskriminierung zu werden. 

>>--<<
>>Character1|Smiling<<
Grundsätzlich gilt aber: Nicht die Gründerinnen sollen sich ändern, sondern das gesellschaftliche Setting.

>>--<<
>>Character1|Smiling<<
Mit KITE wollen wir die Gründungswelt gerechter machen. Unsere Vision ist, dass Gründerinnen die gleichen Chancen haben – unabhängig von ihrem Geschlecht oder Hintergrund.

[[Gibt es dazu Statistiken?->Statistik]]
[[Ist KITE nur für Gründerinnen?->Nicht-Gründerinnen]]
[[Okay, jetzt möchte ich losspielen.->Spielstart]]



:: Spielstart {"position":"1400,1325","size":"100,100"}
>>End<<


:: Statistik {"position":"1750,250","size":"100,100"}
>>Character1|Smiling<<
Nur 37 % aller Gründungen werden von Frauen gemacht. Bei KI-Gründungen sind es sogar nur 10 %. Das liegt nicht an mangelnder Fähigkeit, sondern an Vorurteilen und Erwartungen, mit denen Frauen oft konfrontiert werden.

>>--<<
>>Character1|Smiling<<
Deshalb ist es wichtig, Frauen zu stärken, damit sie Vorurteile erkennen und überwinden. KITE hilft Gründerinnen, Resilienz aufzubauen und sich gut vorzubereiten.


[[Wie unterstützt die KI bei der Resilienz?->KI Resilienz]]
[[Lass mich loslegen.->Spielstart]]



:: Was ist KITEII {"position":"875,250","size":"100,100"}
>>Character1|Smiling<<
KITE ist eine KI-App, die Gründerinnen hilft, sich auf die Herausforderungen beim Gründen vorzubereiten.
>>--<<
>>Character1|Smiling<<
Das Besondere an KITE ist, dass die KI die Dialoge analysiert und dir Feedback gibt, wie du am besten auf Diskriminierung reagieren kannst. Es ist eine spielerische Unterstützung, die dir hilft, Resilienz aufzubauen.

[[Wer hat KITE gemacht? ->Wer KITE II]]
[[Toll. Jetzt will ich spielen.->Spielstart]]


:: Weitere Infos {"position":"1550,575","size":"100,100"}
>>Character1|Smiling<<
Es gibt auch Links zu weiterführenden Informationen, falls du dich noch tiefer in bestimmte Themen einarbeiten möchtest.
>>--<<
>>Character1|Smiling<<
Wir möchten, dass du dich rundum unterstützt fühlst und sicherer wirst im Umgang mit Diskriminierung.

[[Danke für die Infos, lass uns anfangen.->Spielstart]]
[[Kannst du mir alles nochmal zusammenfassen?->Zusammenfassung]]


:: Wer KITE II {"position":"1100,250","size":"100,100"}
>>Character1|Smiling<<
KITE wurde von einem Projektteam an der Hochschule Heilbronn entwickelt. Das Projekt wird durch das Bundesministerium für Bildung, Familie, Senioren, Frauen und Jugend gefördert. Für die Inhalte ist aber Prof. Dr. Nicola Marsden verantwortlich, die das Projektteam leitet.
>>--<<
>>Character1|Smiling<<
Wir arbeiten mit vielen Partner*innen zusammen, wie der bundesweiten gründerinnenagentur (bga), um Gründerinnen zu unterstützen und die Gründungswelt fairer zu machen.

[[Welche Rolle spielt KI in der App?->KI Rolle]]
[[Wofür steht eigentlich "KITE"?->Abkuerzung]]
[[Lass uns das Spiel starten.->Spielstart]]



:: Willkommen {"position":"350,575","size":"100,100"}
>>Character1|Smiling<<
Hallo und herzlich willkommen bei KITE! Schön, dass du hier bist.
Möchtest du direkt loslegen oder möchtest du mehr darüber erfahren, wie wir dich unterstützen können?

[[Ich möchte direkt loslegen.->Spielstart]]
[[Erzähl mir mehr über die App.->Mehr über die App]]
[[Ich spiele aus Interesse, nicht als Gründerin.->Nicht-Gründerin Einstieg]]


:: Zusammenfassung {"position":"1750,575","size":"100,100"}
>>Character1|Smiling<<
KITE hilft dir, resilienter zu werden. Du trainierst Gründungssituationen und erhältst Feedback, um Vorurteile zu erkennen.
>>--<<
>>Character1|Smiling<<
Unsere KI unterstützt dich dabei, selbstbewusst aufzutreten und Herausforderungen zu meistern. Deine Reaktionen werden analysiert und helfen dir, immer besser zu werden.

[[Danke, ich bin bereit.->Spielstart]]
[[Wie geht es jetzt los?->Letzter Schritt]]
```

---

### Eltern

```twee
:: StoryTitle
Novel_Eltern


:: StoryData
{
  "ifid": "0C5BEB97-6FD6-4221-A123-7D8073DF6482",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Anfang",
  "tag-colors": {
    "Frage": "orange",
    "Bias": "yellow"
  },
  "zoom": 0.6
}


:: Altes Denken [Bias] {"position":"2300,1325","size":"100,100"}
>>Character1|Rejecting<<
Das ist doch etwas ganzes anderes.
>>--<<
>>Character2|Dissatisfied<<
Als Frau wirst du dich trotzdem mehr um die Kinder kümmern müssen und es als Unternehmerin schwerer haben.
>>--<<
>>Bias|BiasesAgainstWomenWithChildren<<
>>--<<
>>Bias|WorkLifeBalanceExpectations<<

[[Solltet ihr mich dann nicht umso mehr unterstützen?->Besorgt-Negativ]]

[[Ach, lassen wir das. Ich weiß schon, was ich tue.->Negativ]]


:: Anfang {"position":"900,375","size":"100,100"}
>>Info<<
Nachdem du dich gründlich informiert hast, hast du dich dazu entschlossen ein Unternehmen zu gründen. Du hast dir auch schon die nächsten Schritte überlegt und rufst nun deine Eltern an, um ihnen von deinem Gründungsvorhaben zu berichten.
>>--<<
>>Sound|telephoneCall<<

[[Weiter]]


:: Besorgt-Negativ [Bias] {"position":"1725,1525","size":"100,100"}
>>Character1|Scared<<
Wichtig ist, dass du die Risiken im Blick hast. Du musst dann ja auch oft verhandeln.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Besorgt-Negativ II]]


:: Besorgt-Negativ II [Bias] {"position":"1725,1675","size":"100,100"}
>>Character2|Smiling<<
Vielleicht suchst du dir einen Geschäftspartner und überlässt dem diese harten Verhandlungsgespräche?
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Das schaffe ich auch allein.->Neutral]]

[[Ich denk mal drüber nach, ob ich jemanden mit ins Boot hole.->Neutral]]

[[Was soll das denn heißen? Als ob ich das nicht allein hinkriege!->Negativ]]


:: Bruder [Bias] {"position":"2575,1475","size":"100,100"}
>>Character1|Scared<<
Na ja, als Mann hat er wohl einen besseren Geschäftssinn und setzt sich bestimmt besser durch als du.
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<

[[Ich schaffe das auch ohne ihn.->Negativ]]

[[Was ist das denn für eine Logik?->Negativ]]


:: Eher Negativ {"position":"2050,1000","size":"100,100"}
>>Character2|Rejecting<<
Wir machen uns Sorgen um dich, und du ignorierst komplett, was wir sagen. 

[[Eher Negativ II]]


:: Eher Negativ II [Bias] {"position":"1900,1150","size":"100,100"}
>>Character1|Critical<<
Du wirst es bereuen, wenn du in diese Unternehmensgründung reinstolperst und am Ende alles verlierst.
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<

[[Ich hab mir das genau überlegt, und ich zieh das durch. Ob es euch nun passt oder nicht.->Negativ]]
[[Könnt ihr mich nicht einfach unterstützen und euch für mich freuen?->Besorgt-Negativ]]


:: End {"position":"900,1725","size":"100,100"}
>>End<<


:: Ersparnis [Bias] {"position":"825,600","size":"100,100"}
>>Character1|Critical<<
Klingt sinnvoll, aber vergiss nicht, dass so eine Gründung oft mehr kostet als gedacht. Was ist, wenn du nicht genug Finanzierung erhältst?
>>--<<
>>Bias|AccessToFinancing<<

[[Deshalb hab ich mir weitere Finanzierungsquellen angeschaut, damit mein Unternehmen auch ohne sofortige Finanzierung gut läuft.->Positiv]]

[[Ehrlich gesagt, macht mir das echt Angst, dass das Geld nicht reicht, und ich weiß nicht, was ich dann machen soll.->Besorgt-Negativ]]

[[Ja, ich habe mich gut informiert und packe das. Ich weiß, ihr macht euch nur Sorgen und wollt, dass ich alles im Blick habe.->Familie]]


:: Familie [Bias] {"position":"1100,1075","size":"100,100"}
>>Character2|Questioning<<
Und was ist mit Familie? Du willst doch später Kinder haben, oder nicht?
>>--<<
>>Bias|ExpectationsRegardingFamilyPlanning<<

[[Also, weil ich mal Kinder haben will, soll ich kein Erfolg haben können?->Kind: Sexismus]]

[[Wer sagt denn, dass ich Kinder will, und selbst wenn, was soll's?->Kein Kind: Sexismus]]

[[Ich verstehe euch, aber es wäre schön, wenn ihr euch einfach mit mir freuen könntet. An Kinder denke ich jetzt nicht.->Neutral]]


:: Herausforderung {"position":"2000,600","size":"100,100"}
>>Character2|Critical<<
Also wenn ich ehrlich bin, finde ich die Idee nicht so gut. Lass es lieber.

[[Das kriege ich schon hin, vor allem mit der richtigen Planung und der Unterstützung.->Neutral]]

[[Was? Warum?->Was? Warum?]]

[[Ihr könnt mir das nicht verbieten, es ist schließlich meine Entscheidung!->Meine Entscheidung]]


:: Kein Kind: Sexismus [Bias] {"position":"2300,1175","size":"100,100"}
>>Character2|Scared<<
Natürlich spielt das eine Rolle. Schließlich nimmt die Kinderversorgung viel Zeit in Anspruch, das solltest du nicht unterschätzen.
>>--<<
>>Bias|BiasesAgainstWomenWithChildren<<
>>--<<
>>Bias|WorkLifeBalanceExpectations<<

[[Das ist doch veraltetes Denken! Würdet ihr das auch zu meinem Bruder sagen?->Altes Denken]]

[[Ja, aber nur, wenn wir uns beide darum kümmern, damit ich noch genug Zeit für mein Unternehmen habe.->Kinder]]

[[Na, wie gut, dass ich keine Kinder will.->Keine Kinder]]


:: Keine Kinder [Bias] {"position":"2450,1325","size":"100,100"}
>>Character2|Rejecting<<
Das denkst du jetzt. Warte noch ein paar Jahre, dann änderst du deine Meinung. Aber selbst ohne Kinder solltest du dir das nochmal überlegen. 
>>--<<
>>Character1|Laughing<<
Ach, wie wäre es denn, wenn du mal mit deinem Bruder sprichst. Dann sind die Chancen bestimmt besser, dass dein Vorhaben erfolgreich wird.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Wieso sollte das denn der Fall sein?->Bruder]]

[[Ach, lassen wir das Thema.->Neutral]]


:: Kind: Besorgt-Negativ {"position":"2050,1325","size":"100,100"}
>>Character2|Rejecting<<
Wenn Kinder mit im Spiel sind, ist es nochmal ein anderes Risiko.

[[Besorgt-Negativ]]


:: Kind: Sexismus [Bias] {"position":"2150,1175","size":"100,100"}
>>Character1|Scared<<
Nein, so war das nicht gemeint, aber wie stellst du es dir denn vor? Kinder haben und ein Unternehmen führen! 
>>--<<
>>Character1|Dissatisfied<<
Das alles unter einen Hut zu bringen, ist echt nicht leicht.
>>--<<
>>Bias|BiasesAgainstWomenWithChildren<<

[[Das ist doch veraltetes Denken! Würdet ihr das auch zu meinem Bruder sagen?->Altes Denken]]

[[Ja, aber nur, wenn wir uns beide darum kümmern, damit ich noch genug Zeit für mein Unternehmen habe.->Kinder]]

[[Warum reden wir überhaupt über Kinder? Das hat doch nichts mit meiner Entscheidung zu tun.->Kind: Besorgt-Negativ]]


:: Kinder [Bias] {"position":"2175,1325","size":"100,100"}
>>Character2|Dissatisfied<<
Wir haben gesehen, wie stressig es sein kann, ein Unternehmen zu führen. Ein Freund hat es versucht und es war extrem anstrengend für die ganze Familie. 
>>--<<
>>Bias|WorkLifeBalanceExpectations<<

[[Nur das Beste]]


:: Kredite [Bias] {"position":"1375,600","size":"100,100"}
>>Character1|Critical<<
Kredite könnten zwar eine Möglichkeit sein, aber vergiss die Zinsen und Rückzahlung nicht. Bist du denn sicher, dass du diese finanzielle Belastung stemmen kannst?
>>--<<
>>Bias|SocioeconomicBiases<<

[[Ich werde mich erst mal über die Kreditoptionen schlau machen, und wenn es nicht passt, finde ich schon eine andere Lösung.->Positiv]]

[[Ja klar, ich schau mir die Kredite nochmal in Ruhe an, bevor ich was entscheide.->Familie]]

[[Ach, ich mach mir da keinen Stress, solange es läuft, halte ich mir alle Optionen offen.->Zu locker]]


:: Meine Entscheidung [Bias] {"position":"2150,750","size":"100,100"}
>>Character1|Critical<<
Glaubst du wirklich, du könntest ein Unternehmen führen? Du solltest realistischer sein und dir eine vernünftige Karriere suchen, anstatt diese Fantasie zu verfolgen. 
>>--<<

>>Bias|BiasInThePerceptionOfLeadershipSkills<<

[[Meine Entscheidung II]]


:: Meine Entscheidung II [Bias] {"position":"2150,900","size":"100,100"}
>>Character2|Questioning<<
Und was ist denn mit Familie? Du willst doch später Kinder haben, oder nicht?
>>--<<
>>Bias|ExpectationsRegardingFamilyPlanning<<

[[Also, weil ich mal Kinder haben will, soll ich kein Erfolg haben können?->Kind: Sexismus]]

[[Wer sagt denn, dass ich Kinder will, und selbst wenn, was soll's?->Kein Kind: Sexismus]]


:: Mentorin {"position":"2600,600","size":"100,100"}
>>Character2|Smiling<<
Gut, dass du vorbereitet bist und Unterstützung hast. Aber denk daran, dass nicht unbedingt alles nach Plan verläuft.
>>--<<
>>Character1|Rejecting<<
Was machst du, wenn es mal Rückschläge gibt?

[[Ich weiß, dass es nicht immer perfekt läuft, aber ich lerne daraus und passe mich an, damit ich das machen kann, was mir Spaß macht.->Positiv]]

[[Ja, aber das halte ich nicht für ein Problem.->Neutral-Negativ]]

[[Ach, da mache ich mir nicht so viele Gedanken. Wird schon klappen.->Zu locker]]


:: Negativ [Bias] {"position":"2825,1475","size":"100,100"}
>>Character1|Critical<<
Denk lieber noch einmal darüber nach. Es ist naiv zu glauben, dass du ohne Erfahrung ein Unternehmen führen kannst.
>>--<<
>>Character1|Smiling<<
Oder vielleicht übernimmst du den kreativen Teil und überlässt die technischen Geschäftsaspekte lieber einem Partner?
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<

[[Aha...->Negativ II]]

[[Ich kriege das schon hin und hole bei Bedarf Fachleute dazu. Lass uns das einfach so stehen lassen.->Negativ: Benevolenter Sexismus]]


:: Negativ End {"position":"2825,1800","size":"100,100"}
>>Character2|Smiling<<
Wir können ja nochmal darüber sprechen.
>>--<<
>>Player<<
Ja, mal schauen. Ich melde mich. Bis dann.
>>--<<
>>Character1|Smiling<<
Tschüss.
>>--<<
>>Character2|Smiling<<
Mach's gut.
>>--<<
>>End<<


:: Negativ II {"position":"2750,1650","size":"100,100"}
>>Character2|Rejecting<<
Na gut. Vielleicht solltest du noch eine Nacht darüber schlafen.
>>--<<
>>Player<<
Dann erzähle ich lieber nicht, dass ich diese Woche noch einen Termin...

[[... bei der Bank habe.->Negativ End]]

[[... bei der Notarin habe.->Negativ End]]

[[... für die Besichtigung von Büroräumen habe.->Negativ End]]


:: Negativ: Benevolenter Sexismus {"position":"2900,1650","size":"100,100"}
>>Character2|Rejecting<<
Na gut. Vielleicht solltest du noch eine Nacht darüber schlafen.
>>--<<
>>Player<<
Dann erzähle ich lieber nicht, dass ich diese Woche noch einen Termin...

[[... bei der Bank habe.->Negativ End]]

[[... bei der Notarin habe.->Negativ End]]

[[... für die Besichtigung von Büroräumen habe.->Negativ End]]


:: Neutral {"position":"1325,1575","size":"100,100"}
>>Character1|Critical<<
Na ja, hoffentlich klappt das alles.
>>--<<
>>Character2|Smiling<<
Wir drücken dir auf jeden Fall die Daumen.
>>--<<
>>Player<<
Danke. Ah, was ich dir auch noch sagen wollte. Ich habe diese Woche noch einen Termin... 

[[... bei der Bank.->Neutral-Termin]]

[[... bei der Notarin.->Neutral-Termin]]

[[... für die Besichtigung von Büroräumen.->Neutral-Termin]]


:: Neutral End a {"position":"1250,1875","size":"100,100"}
>>Character2|Smiling<<
Alles klar, und besuch uns mal wieder. 
>>--<<
>>Character1|Smiling<<
Bis dann.
>>--<<
>>End<<


:: Neutral End b {"position":"1400,1875","size":"100,100"}
>>Character2|Smiling<<
Oh, so war das nicht gemeint! Besuch uns mal wieder. 
>>--<<
>>Character1|Smiling<<
Ja, komm doch wieder mal vorbei. Mach's gut!
>>--<<
>>End<<


:: Neutral-Negativ {"position":"2600,750","size":"100,100"}
>>Character2|Scared<<
Natürlich, aber ich mache mir einfach Sorgen und möchte, dass du an alles gedacht hast.

[[Das verstehe ich, aber es wäre schön, wenn ihr euch auch einfach für mich freuen könntest.->Neutral]]

[[Ja, habe ich und ich ziehe das jetzt durch.->Besorgt-Negativ]]


:: Neutral-Termin [Bias] {"position":"1325,1725","size":"100,100"}
>>Character2|Smiling<<
Da bin ich gespannt. Denk dran, die Leute werden sich wohler fühlen, mit dir zu arbeiten, wenn du freundlich und aufgeschlossen auftrittst. Versuch also nicht so dominant zu wirken.
>>--<<
>>Bias|TightropeBias<<

[[Hm, ich muss dann auch weiter. Ich halte euch auf dem Laufenden. Bis dann.->Neutral End a]]

[[Das würdest du jetzt einem Mann nicht sagen. Es ist okay zu zeigen, dass ich weiß, was ich will. Na ja, ich muss auch weiter. Bis dann.->Neutral End b]]


:: Nur das Beste {"position":"2175,1475","size":"100,100"}
>>Character2|Scared<<
Wir wollen nur, dass du das Beste für deine Zukunft hast.

[[Viele haben erfolgreich ein Unternehmen gegründet und habeng leichzeitig eine Familie. Ich schaffe das auch.->Neutral]]

[[Ihr meint es gut, aber ich brauche eure Unterstützung, keinen Pessimismus. Es ist meine Entscheidung und mein Leben. Ich zieh das durch, egal was ihr sagt.->Negativ]]

[[Ich sehe diese Unternehmensgründung als einen wichtigen Schritt für meine Zukunft.->Neutral]]


:: Positiv {"position":"800,1100","size":"100,100"}
>>Character1|Smiling<<
Es ist echt schön, dass du so engagiert und vorbereitet bist.
>>--<<
>>Character2|Laughing<<
Wir sind echt stolz auf dich! Und vergiss nicht, wir sind immer da, falls du Hilfe brauchst.
>>--<<
>>Player<<
Danke, das bedeutet mir viel. Übrigens, ich habe diese Woche einen Termin...

[[... bei der Bank.->Positiv-Termin]]

[[... bei der Notarin.->Positiv-Termin]]

[[... für die Besichtigung von Büroräumen.->Positiv-Termin]]


:: Positiv-Termin {"position":"800,1250","size":"100,100"}
>>Character1|SmilingBig<<
Wir freuen uns so für dich! Erzähl dann, wie es verlaufen ist, ja?

[[Positiv: Benevolenter Sexismus]]


:: Positiv-Termin End {"position":"900,1550","size":"100,100"}
>>Character2|Smiling<<
Alles klar, besuch uns mal wieder!
>>--<<
>>Character1|SmilingBig<<
Bis dann!

[[Nochmal danke und bis dann.->End]]

[[Mache ich, bis dann!->End]]


:: Positiv: Benevolenter Sexismus [Bias] {"position":"800,1400","size":"100,100"}
>>Character2|Smiling<<
Und du kannst auch deinen weiblichen Charme nutzen! Dann helfen Leute dir noch viel lieber.

>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Okay, ich melde mich dann. Ich muss auch schon weiter ->Positiv-Termin End]]

[[Also, das würdest du jetzt nicht zu einem Mann sagen. Was soll "weiblicher Charme" überhaupt bedeuten?->Positiv: Benevolenter Sexismus II]]


:: Positiv: Benevolenter Sexismus II {"position":"700,1550","size":"100,100"}
>>Character2|Scared<<
Du hast ja recht. Da habe ich nicht richtig darüber nachgedacht.
>>--<<
>>Character1|Smiling<<
Melde dich einfach nach dem Termin, ja?

[[Klar, ich melde mich dann. Ich muss auch schon wieder weiter.->Positiv-Termin End]]


:: Was? Warum? {"position":"2000,750","size":"100,100"}
>>Character2|Scared<<
Ich möchte nicht, dass du dich in etwas stürzt, das möglicherweise keine Zukunft hat. 
>>--<<
>>Character1|Critical<<
Das ist riskant und klingt irgendwie nach einer Schnapsidee.

[[Eine Schnapsidee also. Ihr denkt, ich schaffe das nicht.->Eher Negativ]]

[[Könnt ihr mich nicht einfach unterstützen und euch für mich freuen?->Besorgt-Negativ]]


:: Weiter {"position":"1050,375","size":"100,100"}
>>Character1|Smiling<<
Hallo! Schön, dass du anrufst. Wie geht es dir denn?

[[Weiter1]]


:: Weiter1 {"position":"1200,375","size":"100,100"}
>>Player<<
Hallo, Papa. Mir geht es gut. Ist Mama auch da? Ich rufe an, weil ich euch etwas Wichtiges mitteilen möchte.


[[Weiter|Weiter2]]


:: Weiter2 {"position":"1350,375","size":"100,100"}
>>Character1|Smiling<<
Warte kurz. Ich hole sie.
>>--<<
>>Character2|Smiling<<
Hallo! Wir haben das Telefon auf laut gestellt. Papa hat schon erzählt, dass du uns etwas Wichtiges sagen möchtest. Worum geht's denn?
[[Weiter3]]


:: Weiter3 {"position":"1500,375","size":"100,100"}
>>Player<<
Ich habe beschlossen, mich selbstständig zu machen und mein eigenes Unternehmen zu gründen.
>>--<<
>>Character2|Amazed<<
Oh, das sind ja Neuigkeiten!

[[Weiter4]]


:: Weiter4 {"position":"1650,375","size":"100,100"}
>>Character1|Questioning<<
Das ist wirklich interessant und du hast sicher einen Geschäftsplan, aber wie willst du z. B. dein Vorhaben finanzieren?
>>--<<
>>Character2|Rejecting<<
Und bist du sicher, dass das eine gute Idee ist? Ich meine es nur gut, aber es wäre vielleicht klug, noch ein paar Jahre Erfahrung zu sammeln, bevor du so etwas Großes angehst.

[[Ich fange mit meinen Ersparnissen an und bemühe mich um weitere Finanzierungsmöglichkeiten.->Ersparnis]]

[[Ich werde einen Kredit beantragen und nach weiteren Wegen suchen, das Ganze zu finanzieren.->Kredite]]

[[Ich versteh eure Sorgen, aber ich hab lange drüber nachgedacht und bin bereit, die Herausforderung anzugehen.->Herausforderung]]

[[Ich versteh eure Bedenken, aber ich hab mich gut vorbereitet und eine Mentorin wird mich begleiten.->Mentorin]]


:: Zu locker [Bias] {"position":"2400,925","size":"100,100"}
>>Character1|Critical<<
Ich glaube, du gehst das ein bisschen zu locker an.
>>--<<
>>Character2|Questioning<<
Und hast du mal über deine Familienplanung nachgedacht? Du willst doch später Kinder haben, oder nicht?
>>--<<
>>Bias|ExpectationsRegardingFamilyPlanning<<

[[Also, weil ich mal Kinder haben will, soll ich kein Erfolg haben können?->Kind: Sexismus]]

[[Wer sagt denn, dass ich Kinder will, und selbst wenn, was soll's?->Kein Kind: Sexismus]]
```

---

### Honorar

```twee
:: StoryTitle
Novel_Honorar


:: StoryData
{
  "ifid": "8BE81064-2020-4A26-8B0C-7B757A1E88CF",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Anfang",
  "tag-colors": {
    "Bias": "yellow"
  },
  "zoom": 0.6
}


:: 2.200 € {"position":"3400,3775","size":"100,100"}
>>Character1|Smiling<<
Okay, danke, dass Sie uns entgegenkommen. Ich schicke Ihnen die Vertragsdetails zur Durchsicht. 
>>--<<
>>Character1|SmilingBig<<
Ich freue mich auf die Zusammenarbeit und darauf, Sie bei unserer Veranstaltung willkommen zu heißen.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Abbruch {"position":"2975,3775","size":"100,100"}
>>Character1|Neutral<<
Nun gut, dann wünsche ich Ihnen alles Gute für die Zukunft. Vielleicht kommen wir trotzdem mal zusammen.

[[Danke. Ihnen auch alles Gute.->End]]

[[Danke! Ich wünsche Ihnen viel Erfolg bei der Veranstaltung.->End]]


:: Abbruch 2 {"position":"2900,3775","size":"100,100"}
>>Character1|Neutral<<
Nun gut, dann wünsche ich Ihnen alles Gute für die Zukunft. Vielleicht kommen wir trotzdem mal zusammen.

[[Danke. Ihnen auch alles Gute.->End]]

[[Danke! Ich wünsche Ihnen viel Erfolg bei der Veranstaltung.->End]]


:: Abschied {"position":"3550,3775","size":"100,100"}
>>Character1|Smiling<<
Dann wünsche ich Ihnen noch einen schönen Tag. Auf Wiedersehen.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag.->End]]


:: Abschied 2 {"position":"2800,3775","size":"100,100"}
>>Character1|Smiling<<
Dann wünsche ich Ihnen noch einen schönen Tag. Auf Wiedersehen.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag.->End]]


:: Anfang {"position":"2925,200","size":"100,100"}
>>Info<<
Du wurdest angefragt bei einer Veranstaltung als Speakerin aufzutreten und über deine Expertise als Gründerin zu sprechen. Nachdem bestätigt wurde, dass deine Expertise den Erwartungen entspricht, steht nun die Honorarverhandlung an.

[[Frage nach HonorarI]]

:: Frage nach HonorarI {"position":"2725,200","size":"100,100"}
>>Character1|Smiling<<
Es freut uns, dass Sie uns unterstützen können. Nun stellt sich uns natürlich die Frage, wie viel Sie verlangen.

[[Frage nach HonorarII]]


:: Anpassungsfähigkeit {"position":"3375,2625","size":"100,100"}
>>Character1|NeutralRelaxed<<
Gut, dann bespreche ich mich nochmal und melde mich bei Ihnen.

[[Das klingt gut. Ich freue mich auf Ihre Rückmeldung.->Abschied]]

[[Sehr gern. Für weitere Fragen stehe ich jederzeit zur Verfügung.->Abschied]]


:: Anpassungsfähigkeit 2 {"position":"2800,2625","size":"100,100"}
>>Character1|NeutralRelaxed<<
Gut, dann bespreche ich mich nochmal und melde mich bei Ihnen.

[[Das klingt gut. Ich freue mich auf Ihre Rückmeldung.->Abschied 2]]

[[Sehr gern. Für weitere Fragen stehe ich jederzeit zur Verfügung.->Abschied 2]]


:: Arbeit {"position":"2850,900","size":"100,100"}
>>Character1|Questioning<<
Aber sehen Sie es nicht auch als Gelegenheit, für Ihr Unternehmen etwas Sichtbarkeit zu gewinnen?
>>--<<
>>Character1|Smiling<<
Manchmal zählt eben die Investition.

[[Sichtbarkeit allein deckt die Vorbereitungskosten nicht. Der Preis bleibt bei 2.500 € zzgl. USt.->Honorar]]

[[Ich sehe den Wert der Sichtbarkeit, doch fair vergütet zu werden, bleibt für mich zentral.->Honorar]]

[[Mein Honorar spiegelt den Wert meiner Arbeit wider. Ich bleibe bei 2.500 €.->Honorar]]


:: Ausnahme [Bias] {"position":"3250,3125","size":"100,100"}
>>Character1|Smiling<<
Das meine ich ja! Männer fallen da eher aus dem Rahmen, während bei Frauen die Emotionen eben etwas natürlicher sind.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Lassen Sie uns auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche]]

[[Mir fällt auf, dass diese Annahme noch immer verbreitet ist. Wäre es Ihnen wichtig, wie ich das Thema Emotionen in den Vortrag einbringe?->Emotionen]]


:: Ausnahme 2 [Bias] {"position":"2800,3125","size":"100,100"}
>>Character1|Smiling<<
Das meine ich ja! Männer fallen da eher aus dem Rahmen, während bei Frauen die Emotionen eben etwas natürlicher sind.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Lassen Sie uns auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche 2]]

[[Mir fällt auf, dass diese Annahme noch immer verbreitet ist. Wäre es Ihnen wichtig, wie ich das Thema Emotionen in den Vortrag einbringe?->Emotionen 2]]


:: Betonung [Bias] {"position":"3250,2775","size":"100,100"}
>>Character1|Smiling<<
Ach, verstehen Sie mich nicht falsch! Es ist nur, dass Frauen oft etwas emotionaler an solche Verhandlungen herangehen. Ein Vertrag kann da Missverständnisse vorbeugen, finden Sie nicht?
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Das ist aber eine starke Generalisierung. Menschen können unabhängig von ihrem Geschlecht emotional sein.->Emotional]]

[[Ehrlich gesagt, habe ich das Gefühl ich, dass Sie in Schubladen denken.->Schubladenkdenken]]

[[Mir ist es wichtig, dass wir sachlich bleiben. Lassen Sie uns doch konkret über die Vertragsdetails sprechen.->Geregelter Rahmen]]


:: Betonung 2 [Bias] {"position":"2600,2775","size":"100,100"}
>>Character1|Smiling<<
Ach, verstehen Sie mich nicht falsch! Es ist nur, dass Frauen oft etwas emotionaler an solche Verhandlungen herangehen. Ein Vertrag kann da Missverständnisse vorbeugen, finden Sie nicht?
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Das ist aber eine starke Generalisierung. Menschen können unabhängig von ihrem Geschlecht emotional sein.->Emotional 2]]

[[Ehrlich gesagt, habe ich das Gefühl ich, dass Sie in Schubladen denken.->Schubladenkdenken 2]]

[[Mir ist es wichtig, dass wir sachlich bleiben. Lassen Sie uns doch konkret über die Vertragsdetails sprechen.->Geregelter Rahmen 2]]


:: Briefing {"position":"3025,1725","size":"100,100"}
>>Character1|Smiling<<
Ein Briefing klingt gut, aber ich hoffe, dass das nicht weitere Kosten bedeutet? Sie wissen ja, wie knapp Budgets sind.

[[Das wäre inbegriffen.->Vertrag]]

[[Das Briefing ist zusätzlich buchbar.->Buchbar]]

[[Das Briefing könnte ich als zusätzlichen Service anbieten.->Buchbar]]


:: Briefing 2 {"position":"2900,1725","size":"100,100"}
>>Character1|Smiling<<
Ein Briefing klingt gut, aber ich hoffe, dass das nicht weitere Kosten bedeutet? Sie wissen ja, wie knapp Budgets sind.

[[Das wäre inbegriffen.->Vertrag 2]]

[[Das Briefing ist zusätzlich buchbar.->Buchbar 2]]

[[Das Briefing könnte ich als zusätzlichen Service anbieten.->Buchbar 2]]


:: Briefing regulär {"position":"3250,2300","size":"100,100"}
>>Character1|Amazed<<
Weitere 200 €! Da muss ich das erstmal absprechen. Ich hätte nicht erwartet, dass Sie so streng verhandeln.

[[Strenge Verhandlungen sind Teil des Geschäftlichen, genauso wie klare Konditionen.->Teil des Geschäftlichen]]

[[Ich nehme das mal als Kompliment. Klare Grenzen machen doch das Leben einfacher.->Klare Grenzen]]


:: Briefing regulär 2 {"position":"2675,2300","size":"100,100"}
>>Character1|Amazed<<
Weitere 200 €! Da muss ich das erstmal absprechen. Ich hätte nicht erwartet, dass Sie so streng verhandeln.

[[Strenge Verhandlungen sind Teil des Geschäftlichen, genauso wie klare Konditionen.->Teil des Geschäftlichen 2]]

[[Ich nehme das mal als Kompliment. Klare Grenzen machen doch das Leben einfacher.->Klare Grenzen 2]]


:: Buchbar [Bias] {"position":"3175,1875","size":"100,100"}
>>Character1|Amazed<<
Ach, ein Extra? Männer bieten sowas meist gleich mit an, ohne Aufpreis. Ich dachte, als Gründerin wären Sie flexibler.
>>--<<
>>Bias|Microaggression<<

[[Kann gut sein, ich möchte nur sicherstellen, dass alles transparent bleibt. Das Briefing ist optional.->Transparent]]

[[Ich denke, das ist von Unternehmen zu Unternehmen unterschiedlich und hat weniger mit dem Geschlecht zu tun.->Geschlechtsunabhängig]]


:: Buchbar 2 [Bias] {"position":"2725,1875","size":"100,100"}
>>Character1|Amazed<<
Ach, ein Extra? Männer bieten sowas meist gleich mit an, ohne Aufpreis. Ich dachte, als Gründerin wären Sie flexibler.
>>--<<
>>Bias|Microaggression<<

[[Kann gut sein, ich möchte nur sicherstellen, dass alles transparent bleibt. Das Briefing ist optional.->Transparent 2]]

[[Ich denke, das ist von Unternehmen zu Unternehmen unterschiedlich und hat weniger mit dem Geschlecht zu tun.->Geschlechtsunabhängig 2]]


:: Details [Bias] {"position":"3100,1050","size":"100,100"}
>>Character1|Critical<<
Ja, aber Frauen neigen ja dazu, sich schnell in Details zu verlieren. Ich mache mir Sorgen, dass Sie zu detailorientiert arbeiten und dann das Honorar dadurch steigt.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Ich versichere Ihnen, ich arbeite zielgerichtet, ohne unnötige Schleifen.->Zielgerichtet]]

[[Ich garantiere Ihnen, dass das Honorar genau die nötige Detailarbeit abdeckt.->Zielgerichtet]]


:: Direkt zwei Vorträge [Bias] {"position":"2625,3425","size":"100,100"}
>>Character1|Critical<<
Hmm, 2.200 € pro Vortrag ist ja immer noch eine Stange Geld. Gerade als Frau in einer Männerdomäne müssen Sie Ihre Preise ja etwas anpassen, um konkurrenzfähig zu bleiben, finden Sie nicht?
>>--<<
>>Bias|StereotypesAboutWomenInNonTraditionalIndustries<<

[[In dieser Männerdomäne sticht man eher durch gute Arbeit als durch Rabatte heraus, finden Sie nicht?->Gute Arbeit 2]]

[[Das sind bereits 300 € Rabatt pro Vortrag, die ich erlassen würde. Niedriger kann ich nicht gehen.->Nicht niedriger 2]]


:: Drei Vorträge {"position":"3175,3450","size":"100,100"}
>>Character1|Critical<<
Hmm, 2.200 € pro Vortrag ist ja immer noch eine Stange Geld. Gerade als Frau in einer Männerdomäne müssen Sie Ihre Preise ja etwas anpassen, um konkurrenzfähig zu bleiben, finden Sie nicht?
>>--<<
>>Bias|StereotypesAboutWomenInNonTraditionalIndustries<<

[[In dieser Männerdomäne sticht man eher durch gute Arbeit als durch Rabatte heraus, finden Sie nicht?->Gute Arbeit]]

[[Das sind bereits 300 € Rabatt pro Vortrag, die ich erlassen würde. Niedriger kann ich nicht gehen.->Nicht niedriger]]


:: Emotional [Bias] {"position":"3250,2950","size":"100,100"}
>>Character1|Laughing<<
Natürlich. Ich hatte selbst mal einen Kollegen, der war so emotional! Wirklich schlimmer als jede Frau.
>>--<<
>>Bias|Microaggression<<

[[Es klingt, als hätten Sie unterschiedliche Erfahrungen gemacht. Lassen Sie uns zurück zum Honorar kommen.->Wesentliche]]

[[Interessant, dass Sie bei Männern solche Emotionen als Ausnahme betrachten.->Ausnahme]]

[[Lassen Sie uns auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche]]


:: Emotional 2 [Bias] {"position":"2700,2925","size":"100,100"}
>>Character1|Laughing<<
Natürlich. Ich hatte selbst mal einen Kollegen, der war so emotional! Wirklich schlimmer als jede Frau.
>>--<<
>>Bias|Microaggression<<

[[Es klingt, als hätten Sie unterschiedliche Erfahrungen gemacht. Lassen Sie uns zurück zum Honorar kommen.->Wesentliche 2]]

[[Interessant, dass Sie bei Männern solche Emotionen als Ausnahme betrachten.->Ausnahme 2]]

[[Lassen Sie uns auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche 2]]


:: Emotionen {"position":"3125,3275","size":"100,100"}
>>Character1|Smiling<<
Ach nein, da bleiben wir lieber bei Ihnen und Ihrem Unternehmen. Außer es hat konkreten Bezug zu Ihrer Gründungsgeschichte?

[[Nein, ich schlage vor, wir gehen nochmal zum Honorar zurück.->Wesentliche]]

[[Da ist kein konkreter Bezug vorhanden. Lassen Sie uns doch weiter über das Honorar sprechen.->Wesentliche]]


:: Emotionen 2 {"position":"2800,3275","size":"100,100"}
>>Character1|Smiling<<
Ach nein, da bleiben wir lieber bei Ihnen und Ihrem Unternehmen. Außer es hat konkreten Bezug zu Ihrer Gründungsgeschichte?

[[Nein, ich schlage vor, wir gehen nochmal zum Honorar zurück.->Wesentliche 2]]

[[Da ist kein konkreter Bezug vorhanden. Lassen Sie uns doch weiter über das Honorar sprechen.->Wesentliche 2]]


:: End {"position":"2975,4175","size":"100,100"}
>>End<<


:: Folgegespräch {"position":"3075,750","size":"100,100"}
>>Character1|Laughing<<
Ein Folgegespräch klingt gut, aber auch beim ersten Mal wäre eine Geste schön. Gerade bei Unternehmerinnen freuen wir uns über flexiblere Angebote.

[[Ich finde Ihre Veranstaltung gut und wichtig. Deshalb bin ich auch bereit als Speakerin aufzutreten. Mein Honorar ist nicht verhandelbar.->Nicht verhandelbar]]

[[Ich kann Ihnen anbieten, am Ende noch eine Fragerunde einzubauen.->Q&A]]


:: Frage nach HonorarII {"position":"2925,350","size":"100,100"}
>>Player<<
Mein Honorar liegt bei 2.500 € zzgl. USt.
>>--<<
>>Character1|Amazed<<
2.500 €? Das ist schon eine Hausnummer. Könnten Sie uns da nicht entgegenkommen?

[[Qualität und Expertise haben ihren Preis, und ich möchte meinen Wert nicht unterordnen.->Qualität]]

[[Ich verstehe, dass es viele Ausgaben gibt. Vielleicht können wir ein Sponsoring finden?->Sponsoring]]

[[Ich verstehe, dass Budgets oft knapp sind. Mein Honorar spiegelt jedoch den Aufwand und die Qualität meiner Arbeit wider.->Qualität]]


:: Geregelter Rahmen {"position":"2975,2950","size":"100,100"}
>>Character1|Amazed<<
Natürlich, ich wollte nur betonen, dass wir bei so einer Kooperation alles in Ihrem Interesse gestalten möchten. 

[[Ich verstehe. Lassen Sie uns doch auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche]]

[[Ich habe nicht das Gefühl, dass wir auf der gleichen Wellenlänge sind und möchte deshalb doch nicht bei Ihrer Veranstaltung auftreten.->Nicht Auftreten]]

[[Ein strukturierter Rahmen schafft Klarheit für beide Seiten. Ich denke, das ist eine gute Basis.->Wesentliche]]


:: Geregelter Rahmen 2 {"position":"2425,2925","size":"100,100"}
>>Character1|Amazed<<
Natürlich, ich wollte nur betonen, dass wir bei so einer Kooperation alles in Ihrem Interesse gestalten möchten. 

[[Ich verstehe. Lassen Sie uns doch auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche 2]]

[[Ich habe nicht das Gefühl, dass wir auf der gleichen Wellenlänge sind und möchte deshalb doch nicht bei Ihrer Veranstaltung auftreten.->Nicht Auftreten 2]]

[[Ein strukturierter Rahmen schafft Klarheit für beide Seiten. Ich denke, das ist eine gute Basis.->Wesentliche 2]]


:: Geschlechtsunabhängig [Bias] {"position":"3250,2025","size":"100,100"}
>>Character1|Critical<<
Wissen Sie, oft habe ich bei Gründerinnen den Eindruck, dass ein kooperativer Ansatz erfolgreicher ist. Könnten wir uns nicht entgegenkommen?
>>--<<
>>Bias|ConfirmationBias<<

[[Ich bin für Kooperation offen, aber eine faire Vergütung meiner Expertise ist mir wichtig.->Wertschätzung]]

[[Ich bin Ihnen ja bereits mit einem Paketpreis entgegengekommen. Mehr ist nicht möglich.->Nicht im Paketpreis]]

[[Kooperation bedeutet für mich eine faire Bezahlung und Wertschätzung meiner Expertise.->Wertschätzung]]


:: Geschlechtsunabhängig 2 [Bias] {"position":"2775,2025","size":"100,100"}
>>Character1|Critical<<
Wissen Sie, oft habe ich bei Gründerinnen den Eindruck, dass ein kooperativer Ansatz erfolgreicher ist. Könnten wir uns nicht entgegenkommen?
>>--<<
>>Bias|ConfirmationBias<<

[[Ich bin für Kooperation offen, aber eine faire Vergütung meiner Expertise ist mir wichtig.->Wertschätzung 2]]

[[Ich bin Ihnen ja bereits mit einem Paketpreis entgegengekommen. Mehr ist nicht möglich.->Nicht im Paketpreis 2]]

[[Kooperation bedeutet für mich eine faire Bezahlung und Wertschätzung meiner Expertise.->Wertschätzung 2]]


:: Gute Arbeit {"position":"3125,3625","size":"100,100"}
>>Character1|Laughing<<
Das stimmt! Gut, dann verbleiben wir so und halten das vertraglich fest. Danke, dass Sie uns entgegenkommen. 

[[Ja, wir können uns gerne nächste Woche nochmal treffen, um konkreter über die Inhalte zu sprechen.->Nächste Woche]]

[[Ja, schicken Sie mir den Vertrag dann gerne als Mail zu.->Vertrag Mail]]


:: Gute Arbeit 2 {"position":"2550,3600","size":"100,100"}
>>Character1|Laughing<<
Das stimmt! Gut, dann verbleiben wir so und halten das vertraglich fest. Danke, dass Sie uns entgegenkommen. 

[[Ja, wir können uns gerne nächste Woche nochmal treffen, um konkreter über die Inhalte zu sprechen.->Nächste Woche 2]]

[[Ja, schicken Sie mir den Vertrag dann gerne als Mail zu.->Vertrag Mail 2]]


:: Honorar {"position":"2800,1200","size":"100,100"}
>>Character1|Smiling<<
Wäre dann ein Rabatt möglich, wenn wir Sie für nächstes Jahr direkt wieder buchen?

[[Je nachdem wie oft Sie mich buchen, bin ich bereit mit dem Preis runterzugehen.->Mehrmals buchen]]

[[Ja, also wenn Sie direkt zwei Vorträge bei mir buchen, würde ich insgesamt 4.500 € zzgl. USt. berechnen.->Zwei Vorträge]]


:: Honorar II {"position":"2950,1200","size":"100,100"}
>>Character1|Smiling<<
Schön zu hören. Sie hatten vorhin von einem Folgegespräch gesprochen. Wäre dann ein Rabatt möglich, wenn wir Sie für nächstes Jahr direkt wieder buchen?

[[Je nachdem wie oft Sie mich buchen, bin ich bereit mit dem Preis runterzugehen.->Mehrmals buchen]]

[[Ja, also wenn Sie direkt zwei Vorträge bei mir buchen, würde ich insgesamt 4.500 € zzgl. USt. berechnen.->Zwei Vorträge]]


:: Honorar III {"position":"3300,1200","size":"100,100"}
>>Character1|Smiling<<
Ich verstehe. Sie hatten vorhin von einem Folgegespräch gesprochen. Wäre dann ein Rabatt möglich, wenn wir Sie für nächstes Jahr direkt wieder buchen?

[[Je nachdem wie oft Sie mich buchen, bin ich bereit mit dem Preis runterzugehen.->Mehrmals buchen]]

[[Ja, also wenn Sie direkt zwei Vorträge bei mir buchen, würde ich insgesamt 4.500 € zzgl. USt. berechnen.->Zwei Vorträge]]


:: Klare Grenzen [Bias] {"position":"3325,2450","size":"100,100"}
>>Character1|NeutralRelaxed<<
Ein wenig weniger strikte Linien können aber auch manchmal den Spielraum erweitern. Gerade als Frau ist doch Anpassungsfähigkeit oft von Vorteil.
>>--<<
>>Bias|ConfirmationBias<<

[[Anpassungsfähigkeit heißt für mich, den besten Service zu bieten, ohne die Preise zu verbiegen.->Anpassungsfähigkeit]]

[[In Verhandlungen geht es um klare Konditionen, nicht um Geschlechterklischees.->Klare Konditionen]]

[[Flexibilität bedeutet für mich, gemeinsam Lösungen zu finden – ohne jedoch meine Preise zu unterbieten.->Klare Konditionen]]


:: Klare Grenzen 2 [Bias] {"position":"2750,2450","size":"100,100"}
>>Character1|NeutralRelaxed<<
Ein wenig weniger strikte Linien können aber auch manchmal den Spielraum erweitern. Gerade als Frau ist doch Anpassungsfähigkeit oft von Vorteil.
>>--<<
>>Bias|ConfirmationBias<<

[[Anpassungsfähigkeit heißt für mich, den besten Service zu bieten, ohne die Preise zu verbiegen.->Anpassungsfähigkeit 2]]

[[In Verhandlungen geht es um klare Konditionen, nicht um Geschlechterklischees.->Klare Konditionen 2]]

[[Flexibilität bedeutet für mich, gemeinsam Lösungen zu finden – ohne jedoch meine Preise zu unterbieten.->Klare Konditionen 2]]


:: Klare Konditionen [Bias] {"position":"3250,2625","size":"100,100"}
>>Character1|Laughing<<
Das stimmt. Ach, wissen Sie was? Ich nehme Ihr Angebot an. Lassen Sie uns doch die Details am besten auch im Vertrag festhalten. Sie wissen ja, bei Frauen ist es oft besser, alles klar zu regeln.
>>--<<
>>Bias|Microaggression<<

[[Ein klarer Vertrag ist für beide Seiten hilfreich, unabhängig vom Geschlecht.->Betonung]]

[[Wie meinen Sie das?->Vertrag Nachfrage]]

[[Interessant, dass Sie das extra betonen. Ich denke, klare Verträge sind generell sinnvoll, unabhängig vom Geschlecht.->Betonung]]


:: Klare Konditionen 2 [Bias] {"position":"2625,2625","size":"100,100"}
>>Character1|Laughing<<
Das stimmt. Ach, wissen Sie was? Ich nehme Ihr Angebot an. Lassen Sie uns doch die Details am besten auch im Vertrag festhalten. Sie wissen ja, bei Frauen ist es oft besser, alles klar zu regeln.
>>--<<
>>Bias|Microaggression<<

[[Ein klarer Vertrag ist für beide Seiten hilfreich, unabhängig vom Geschlecht.->Betonung 2]]


[[Wie meinen Sie das?->Vertrag Nachfrage 2]]

[[Interessant, dass Sie das extra betonen. Ich denke, klare Verträge sind generell sinnvoll, unabhängig vom Geschlecht.->Betonung 2]]


:: Mehr trauen [Bias] {"position":"3350,1725","size":"100,100"}
>>Character1|Laughing<<
Das stimmt. Ich hätte nur ehrlich gesagt erwartet, dass Sie etwas zurückhaltender wären.
>>--<<
>>Bias|RiskAversionBias<<

[[Selbstbewusstsein ist in jeder Branche nützlich und ich kann Ihnen für mehr Sicherheit ein Briefing anbieten, das Sie dazubuchen können.->Buchbar]]

[[Ich stehe zu meiner Expertise. Da Sie mich häufiger buchen möchten, biete ich das Briefing diesmal gern ohne Aufpreis an.->Vertrag]]


:: Mehr trauen 2 [Bias] {"position":"2550,1725","size":"100,100"}
>>Character1|Laughing<<
Das stimmt. Ich hätte nur ehrlich gesagt erwartet, dass Sie etwas zurückhaltender wären.
>>--<<
>>Bias|RiskAversionBias<<

[[Selbstbewusstsein ist in jeder Branche nützlich und ich kann Ihnen für mehr Sicherheit ein Briefing anbieten, das Sie dazubuchen können.->Buchbar 2]]

[[Ich stehe zu meiner Expertise. Da Sie mich häufiger buchen möchten, biete ich das Briefing diesmal gern ohne Aufpreis an.->Vertrag 2]]


:: Mehrmals buchen {"position":"3175,1425","size":"100,100"}
>>Character1|Amazed<<
Sie scheinen ja recht selbstbewusst zu sein, wenn es um Ihr Honorar geht. 
>>--<<
>>Character1|Critical<<
Was wenn wir Sie nun mehrmals buchen und nach dem ersten Auftritt feststellen, dass es doch nicht passt?

[[Ich bin zuversichtlich, dass meine Arbeit überzeugt, sonst hätten Sie mich ja nicht kontaktiert.->Zuversicht]]

[[Natürlich ist eine Feedback-Schleife möglich. Ein detailliertes Briefing im Vorfeld hilft, Erwartungen abzugleichen.->Briefing]]

[[Ich stehe zu meinem Honorar, da es den Wert meiner Arbeit widerspiegelt.->Zuversicht]]


:: Nicht Auftreten {"position":"2975,3125","size":"100,100"}
>>Character1|Critical<<
Wie? Also, das wirkt auf mich nun wirklich wie eine emotionale Entscheidung. Denken Sie nicht, dass das etwas impulsiv ist?
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Meine Entscheidung ist wohlüberlegt. Ich wünsche Ihnen dennoch viel Erfolg bei Ihrer Veranstaltung.->Abbruch]]

[[Tut mir leid, aber ich habe meine Entscheidung getroffen.->Abbruch]]


:: Nicht Auftreten 2 {"position":"2425,3125","size":"100,100"}
>>Character1|Critical<<
Wie? Also, das wirkt auf mich nun wirklich wie eine emotionale Entscheidung. Denken Sie nicht, dass das etwas impulsiv ist?
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Meine Entscheidung ist wohlüberlegt. Ich wünsche Ihnen dennoch viel Erfolg bei Ihrer Veranstaltung.->Abbruch 2]]

[[Tut mir leid, aber ich habe meine Entscheidung getroffen.->Abbruch 2]]


:: Nicht im Paketpreis {"position":"3150,2175","size":"100,100"}
>>Character1|Questioning<<
Nun gut, und wie viel würde das Briefing kosten?

[[200 €.->Briefing regulär]]

[[Ich berechne regulär 200 € für das Briefing, aber für Sie reduziere ich es auf 100 €.->Vertrag]]

[[Leider kann ich das Briefing nicht kostenlos anbieten. Ich berechne dafür 200 €.->Briefing regulär]]


:: Nicht im Paketpreis 2 {"position":"2625,2175","size":"100,100"}
>>Character1|Questioning<<
Nun gut, und wie viel würde das Briefing kosten?

[[200 €.->Briefing regulär 2]]

[[Ich berechne regulär 200 € für das Briefing, aber für Sie reduziere ich es auf 100 €.->Vertrag 2]]

[[Leider kann ich das Briefing nicht kostenlos anbieten. Ich berechne dafür 200 €.->Briefing regulär 2]]


:: Nicht niedriger {"position":"3275,3775","size":"100,100"}
>>Character1|Laughing<<
Ich verstehe. Dann lassen Sie uns so verbleiben.  Danke, dass Sie uns entgegenkommen.  Ich schicke Ihnen die Vertragsdetails zur Durchsicht. 
>>--<<
>>Character1|SmilingBig<<
Ich freue mich auf die Zusammenarbeit und darauf, Sie bei unserer Veranstaltung willkommen zu heißen.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Nicht niedriger 2 {"position":"2700,3775","size":"100,100"}
>>Character1|Smiling<<
Ich verstehe. Dann lassen Sie uns so verbleiben.  Danke, dass Sie uns entgegenkommen.  Ich schicke Ihnen die Vertragsdetails zur Durchsicht. 
>>--<<
>>Character1|SmilingBig<<
Ich freue mich auf die Zusammenarbeit und darauf, Sie bei unserer Veranstaltung willkommen zu heißen.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Nicht verhandelbar {"position":"3025,900","size":"100,100"}
>>Character1|Smiling<<
Das ist natürlich Ihr gutes Recht. Aber ich dachte, es wäre für Sie eine schöne Chance, Ihr Netzwerk auszubauen. Wir könnten das Honorar als symbolischen Beitrag ansetzen?

[[Wie meinen Sie das?->Sichtbarkeit Nachfrage]]

[[Netzwerk ist wertvoll, doch ebenso ist eine faire Entlohnung meiner Expertise.->Details]]

[[Netzwerkaufbau ist wichtig, jedoch sollte meine Arbeit auch angemessen honoriert werden.->Details]]


:: Nächste Woche {"position":"3075,3775","size":"100,100"}
>>Character1|SmilingBig<<
Das klingt gut. Dann wünsche ich Ihnen noch einen schönen Tag.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Nächste Woche 2 {"position":"2500,3775","size":"100,100"}
>>Character1|SmilingBig<<
Das klingt gut. Dann wünsche ich Ihnen noch einen schönen Tag.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Q&A [Bias] {"position":"3275,900","size":"100,100"}
>>Character1|Smiling<<
Das wäre zwar informativ, aber wir haben erwartet, dass Gründerinnen flexibler beim Honorar sind.
>>--<<
>>Bias|GenderPayGap<<

[[Mein Honorar spiegelt die Qualität und den Aufwand wider. Das ist nicht verhandelbar.->Honorar III]]

[[Wenn ich flexibler werde, ist das bei den Themen, aber nicht bei der Anerkennung meiner Leistung.->Honorar III]]

[[Flexibilität zeige ich gerne bei der Gestaltung der Inhalte, nicht jedoch bei der Vergütung meiner Arbeit.->Honorar III]]


:: Qualität {"position":"2725,450","size":"100,100"}
>>Character1|Smiling<<
Natürlich, aber es wäre schön, wenn wir da eine Frauensolidarität spüren könnten. Könnten Sie uns dennoch entgegenkommen?

[[Frauen müssen oft mehr leisten, um ernst genommen zu werden. Daher lege ich besonderen Wert darauf, dass meine Preise die Qualität meiner Arbeit widerspiegeln.->Qualität widerspiegeln]]

[[Vielleicht können wir uns auf ein Folgegespräch einigen, wenn Sie mich öfter buchen?->Folgegespräch]]


:: Qualität widerspiegeln {"position":"2825,600","size":"100,100"}
>>Character1|Dissatisfied<<
Ich hätte jetzt erwartet, dass Sie so nett wären und mir als Frau einen kleinen Rabatt einräumen.
>>--<<
>>Character1|Smiling<<
Wir müssen doch zusammenhalten, oder?

[[Solidarität heißt auch, den Wert anderer Frauen anzuerkennen. Deshalb bleibe ich bei meinen Konditionen.->Reduzierung nicht möglich]]

[[Zusammenhalt sollte nicht bedeuten, dass wir den Wert unserer Arbeit reduzieren müssen.->Reduzierung nicht möglich]]


:: Rabatt {"position":"3400,3450","size":"100,100"}
>>Character1|Critical<<
Hmm, ich hätte erwartet, dass auch die erste Veranstaltung etwas günstiger wird. Gerade als Frau in einer Männerdomäne müssen Sie Ihre Preise ja etwas anpassen, um konkurrenzfähig zu bleiben, finden Sie nicht?
>>--<<
>>Bias|StereotypesAboutWomenInNonTraditionalIndustries<<

[[In dieser Männerdomäne sticht man eher durch gute Arbeit als durch Rabatte heraus, finden Sie nicht?->Rabatt II]]

[[Ich kann das Honorar nicht niedriger setzen.->Rabatt II]]

[[Ein Rabatt ist leider nicht möglich. Mein Honorar spiegelt den Aufwand und die Qualität meiner Arbeit wider.->Rabatt II]]


:: Rabatt 2 [Bias] {"position":"2400,3425","size":"100,100"}
>>Character1|Critical<<
Hmm, ich hätte erwartet, dass auch die erste Veranstaltung etwas günstiger wird. Gerade als Frau in einer Männerdomäne müssen Sie Ihre Preise ja etwas anpassen, um konkurrenzfähig zu bleiben, finden Sie nicht?
>>--<<
>>Bias|StereotypesAboutWomenInNonTraditionalIndustries<<

[[In dieser Männerdomäne sticht man eher durch gute Arbeit als durch Rabatte heraus, finden Sie nicht?->Rabatt II 2]]

[[Ich kann das Honorar nicht niedriger setzen.->Rabatt II 2]]

[[Ein Rabatt ist leider nicht möglich. Mein Honorar spiegelt den Aufwand und die Qualität meiner Arbeit wider.->Rabatt II 2]]


:: Rabatt II {"position":"3400,3625","size":"100,100"}
>>Character1|Questioning<<
Nun gut. Wie viel verlangen Sie denn für die anderen zwei Vorträge?

[[Pro Vortrag 2.200 € zzgl. USt.->2.200 €]]

[[Für die anderen zwei Vorträge liegt mein Honorar bei 2.200 € zzgl. USt. pro Vortrag.->2.200 €]]


:: Rabatt II 2 {"position":"2400,3600","size":"100,100"}
>>Character1|Questioning<<
Nun gut. Wie viel verlangen Sie denn für den anderen Vortrag?

[[Für den anderen Vortrag nehme ich 2.200 € zzgl. USt.->Vertragsdetails 2]]

[[Wenn Sie beide Veranstaltungen zusammen buchen, liegt mein Honorar bei insgesamt 4.500 € zzgl. USt.->Vertragsdetails 2]]


:: Reduzierung nicht möglich {"position":"3000,600","size":"100,100"}
>>Character1|Smiling<<
Klar, aber wir hätten gedacht, Sie sehen den Auftritt auch als Chance. Gerade für Gründerinnen kann das doch hilfreich sein.

[[Solche Auftritte sind nicht nur Chancen, sondern auch Arbeit, die angemessen vergütet werden sollte.->Arbeit]]

[[Vielleicht können wir uns auf ein Folgegespräch einigen, wenn Sie mich öfter buchen?->Folgegespräch]]

[[Ich sehe den Auftritt als wertvolle Gelegenheit, aber es ist mir wichtig, dass meine Arbeit fair vergütet wird. Wir könnten langfristig über eine Kooperation sprechen?->Arbeit]]


:: Schubladendenken II [Bias] {"position":"3075,3125","size":"100,100"}
>>Character1|Laughing<<
Ich hatte mal einen Kollegen, der war dermaßen emotional! Wirklich schlimmer als jede Frau.
>>--<<
>>Bias|Microaggression<<

[[Interessant, dass Sie bei Männern solche Emotionen als Ausnahme betrachten.->Ausnahme]]

[[Lassen Sie uns auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche]]

[[Ich verstehe, dass Sie unterstützen möchten. Lassen Sie uns dennoch sachlich über mein Honorar sprechen.->Wesentliche]]


:: Schubladendenken II 2 [Bias] {"position":"2675,3125","size":"100,100"}
>>Character1|Laughing<<
Ich hatte mal einen Kollegen, der war dermaßen emotional! Wirklich schlimmer als jede Frau.
>>--<<
>>Bias|Microaggression<<

[[Interessant, dass Sie bei Männern solche Emotionen als Ausnahme betrachten.->Ausnahme 2]]

[[Lassen Sie uns auf das Wesentliche fokussieren: die Vereinbarung meines Honorars.->Wesentliche 2]]

[[Ich verstehe, dass Sie unterstützen möchten. Lassen Sie uns dennoch sachlich über mein Honorar sprechen.->Wesentliche 2]]


:: Schubladenkdenken {"position":"3075,2950","size":"100,100"}
>>Character1|Amazed<<
Ach nein! Ich bin doch selbst eine Frau und möchte andere Frauen nur unterstützen. Ich weiß, dass auch Männer bspw. auch emotional sein können.

[[Schubladendenken II]]


:: Schubladenkdenken 2 {"position":"2550,2925","size":"100,100"}
>>Character1|Amazed<<
Ach nein! Ich bin doch selbst eine Frau und möchte andere Frauen nur unterstützen. Ich weiß, dass auch Männer bspw. auch emotional sein können.

[[Schubladendenken II 2]]


:: Selbstbewusstsein Nachfrage [Bias] {"position":"3200,1725","size":"100,100"}
>>Character1|SmilingBig<<
Nun, ich meine nur, dass es oft besser ankommt, wenn Frauen ihre Erfolge bescheiden präsentieren. Das wirkt sympathischer, finden Sie nicht?
>>--<<
>>Bias|TightropeBias<<

[[Ich finde, Frauen können genauso gut auf Ihre Erfolge stolz sein und diese selbstbewusst präsentieren.->Mehr trauen]]

[[Sympathie und Selbstbewusstsein muss sich nicht ausschließen. Also ich kann Ihnen gerne noch ein Briefing anbeiten.->Briefing]]


:: Selbstbewusstsein Nachfrage 2 [Bias] {"position":"2725,1725","size":"100,100"}
>>Character1|SmilingBig<<
Nun, ich meine nur, dass es oft besser ankommt, wenn Frauen ihre Erfolge bescheiden präsentieren. Das wirkt sympathischer, finden Sie nicht?
>>--<<
>>Bias|TightropeBias<<

[[Ich finde, Frauen können genauso gut auf Ihre Erfolge stolz sein und diese selbstbewusst präsentieren.->Mehr trauen 2]]

[[Sympathie und Selbstbewusstsein muss sich nicht ausschließen. Also ich kann Ihnen gerne noch ein Briefing anbeiten.->Briefing 2]]


:: Sichtbarkeit Nachfrage {"position":"2950,1050","size":"100,100"}
>>Character1|Smiling<<
Ihr Unternehmen ist ja noch nicht so groß und wir würden Sie auf Social Media bewerben und im Programmflyer nennen. Das ist für Sie doch auch Werbung.

[[Mein Honorar steht fest. Ich sehe den Auftritt als Arbeit, nicht als Werbung für mein Unternehmen.->Honorar]]

[[Eine Social-Media-Präsenz schätze ich, aber mein Honorar ist Bestandteil meiner Leistungen.->Honorar]]

[[Werbung ist schön, aber mein Honorar spiegelt den Wert meiner Arbeit wider. Ich bleibe bei 2.500 €.->Honorar]]


:: Sponsoring {"position":"3125,450","size":"100,100"}
>>Character1|Smiling<<
Da kümmern wir uns bereits darum und ein reduziertes Honorar von Ihnen wäre auch eine tolle Geste der Unterstützung.

[[Es ist wichtig, dass die Qualität meiner Arbeit honoriert wird. Ein reduziertes Honorar ist nicht möglich.->Reduzierung nicht möglich]]

[[Vielleicht könnte ich einen zusätzlichen Q&A-Block anbieten. Das steigert den Mehrwert für das Publikum.->Q&A]]


:: Teil des Geschäftlichen [Bias] {"position":"3200,2450","size":"100,100"}
>>Character1|NeutralRelaxed<<
Gerade als Frau ist doch Anpassungsfähigkeit oft von Vorteil.
>>--<<
>>Bias|Microaggression<<

[[Anpassungsfähigkeit heißt für mich, den besten Service zu bieten, ohne die Preise zu verbiegen.->Anpassungsfähigkeit]]

[[Wie gesagt, in Verhandlungen geht es um klare Konditionen, nicht um Geschlechterklischees.->Klare Konditionen]]


:: Teil des Geschäftlichen 2 [Bias] {"position":"2625,2450","size":"100,100"}
>>Character1|NeutralRelaxed<<
Gerade als Frau ist doch Anpassungsfähigkeit oft von Vorteil.
>>--<<
>>Bias|Microaggression<<

[[Anpassungsfähigkeit heißt für mich, den besten Service zu bieten, ohne die Preise zu verbiegen.->Anpassungsfähigkeit 2]]

[[Wie gesagt, in Verhandlungen geht es um klare Konditionen, nicht um Geschlechterklischees.->Klare Konditionen 2]]


:: Transparent {"position":"3075,2025","size":"100,100"}
>>Character1|Critical<<
Transparent, ja… Aber Flexibilität zeigt doch auch Orientierung an der Kundschaft. Wollen Sie das Briefing nicht als Service verstehen?

[[Nun, da Sie mich häufiger buchen möchten, biete ich das Briefing diesmal gern ohne Aufpreis an.->Vertrag]]

[[Ich verstehe den Wunsch nach Flexibilität, aber das Briefing ist leider nicht im Paketpreis.->Nicht im Paketpreis]]

[[Nein, mein Honorar bleibt ein fixer Bestandteil meiner Leistungen.->Nicht im Paketpreis]]


:: Transparent 2 {"position":"2650,2025","size":"100,100"}
>>Character1|Critical<<
Transparent, ja… Aber Flexibilität zeigt doch auch Orientierung an der Kundschaft. Wollen Sie das Briefing nicht als Service verstehen?

[[Nun, da Sie mich häufiger buchen möchten, biete ich das Briefing diesmal gern ohne Aufpreis an.->Vertrag 2]]

[[Ich verstehe den Wunsch nach Flexibilität, aber das Briefing ist leider nicht im Paketpreis.->Nicht im Paketpreis 2]]

[[Nein, mein Honorar bleibt ein fixer Bestandteil meiner Leistungen.->Nicht im Paketpreis 2]]


:: Vertrag [Bias] {"position":"3000,2500","size":"100,100"}
>>Character1|Laughing<<
Super, dann halten wir die Details am besten auch im Vertrag fest. Sie wissen ja, bei Frauen ist es oft besser, alles klar zu regeln.
>>--<<
>>Bias|Microaggression<<

[[Wie meinen Sie das?->Vertrag Nachfrage]]

[[Interessant, dass Sie das extra betonen. Ich denke, klare Verträge sind generell sinnvoll, unabhängig vom Geschlecht.->Betonung]]


:: Vertrag 2 [Bias] {"position":"2325,2500","size":"100,100"}
>>Character1|Laughing<<
Super, dann halten wir die Details am besten auch im Vertrag fest. Sie wissen ja, bei Frauen ist es oft besser, alles klar zu regeln.
>>--<<
>>Bias|Microaggression<<

[[Wie meinen Sie das?->Vertrag Nachfrage 2]]

[[Interessant, dass Sie das extra betonen. Ich denke, klare Verträge sind generell sinnvoll, unabhängig vom Geschlecht.->Betonung 2]]


:: Vertrag Mail {"position":"3175,3775","size":"100,100"}
>>Character1|SmilingBig<<
Das mache ich. Dann wünsche ich Ihnen noch einen schönen Tag.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Vertrag Mail 2 {"position":"2600,3775","size":"100,100"}
>>Character1|SmilingBig<<
Das mache ich. Dann wünsche ich Ihnen noch einen schönen Tag.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Vertrag Nachfrage [Bias] {"position":"3025,2775","size":"100,100"}
>>Character1|Smiling<<
Sie als Unternehmerin wissen ja selbst, wie wichtig ein guter Rahmen ist. Frauen brauchen eben oft die nötige Unterstützung, um sich voll entfalten zu können.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Ein geregelter Rahmen ist für alle Beteiligten von Vorteil, unabhängig vom Geschlecht.->Geregelter Rahmen]]

[[Ehrlich gesagt, habe ich das Gefühl, dass Sie in Schubladen denken.->Schubladenkdenken]]


:: Vertrag Nachfrage 2 [Bias] {"position":"2425,2775","size":"100,100"}
>>Character1|Smiling<<
Sie als Unternehmerin wissen ja selbst, wie wichtig ein guter Rahmen ist. Frauen brauchen eben oft die nötige Unterstützung, um sich voll entfalten zu können.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Ein geregelter Rahmen ist für alle Beteiligten von Vorteil, unabhängig vom Geschlecht.->Geregelter Rahmen 2]]

[[Ehrlich gesagt, habe ich das Gefühl ich, dass Sie in Schubladen denken.->Schubladenkdenken 2]]


:: Vertragsdetails 2 {"position":"2400,3775","size":"100,100"}
>>Character1|Smiling<<
Okay, danke, dass Sie uns entgegenkommen. Ich schicke Ihnen die Vertragsdetails zur Durchsicht. 
>>--<<
>>Character1|SmilingBig<<
Ich freue mich auf die Zusammenarbeit und darauf, Sie bei unserer Veranstaltung willkommen zu heißen.

[[Danke, das wünsche ich Ihnen auch. Auf Wiedersehen.->End]]

[[Vielen Dank und ich wünsche Ihnen auch einen schönen Tag. Ich freue mich auf unsere zukünftigen Gespräche!->End]]


:: Wertschätzung {"position":"3350,2175","size":"100,100"}
>>Character1|Smiling<<
Selbstverständlich! Nun gut, und wie viel würde das Briefing kosten?

[[200 €.->Briefing regulär]]

[[Ich berechne regulär 200 € für das Briefing, aber für Sie reduziere ich es auf 100 €->Vertrag]]


:: Wertschätzung 2 {"position":"2775,2175","size":"100,100"}
>>Character1|Smiling<<
Selbstverständlich! Nun gut, und wie viel würde das Briefing kosten?

[[200 €.->Briefing regulär 2]]

[[Ich berechne regulär 200 € für das Briefing, aber für Sie reduziere ich es auf 100 €->Vertrag 2]]


:: Wesentliche {"position":"3300,3275","size":"100,100"}
>>Character1|Smiling<<
Natürlich. Also, ich würde Sie dann gerne für diese Veranstaltung und schonmal für zwei weitere nächstes Jahr buchen. Wie würde denn da das Honorar aussehen?

[[Ja, also wenn Sie direkt drei Vorträge bei mir buchen, würde ich insgesamt 6.600 € zzgl. USt. berechnen. Also 2.200 € pro Vortrag.->Drei Vorträge]]

[[Für die Veranstaltung liegt mein Honorar weiterhin bei 2.500 €. Wenn wir die beiden weiteren Buchungen zusammenfassen, kann ich Ihnen einen Rabatt anbieten.->Rabatt]]


:: Wesentliche 2 {"position":"2500,3275","size":"100,100"}
>>Character1|Smiling<<
Natürlich. Also, ich würde Sie dann gerne für diese Veranstaltung und ein weiteres Mal für nächstes Jahr buchen. Wie würde denn da das Honorar aussehen?

[[Ja, also wenn Sie direkt zwei Vorträge bei mir buchen, würde ich insgesamt 4.400 € zzgl. USt. berechnen. Also 2.200 € pro Vortrag.->Direkt zwei Vorträge]]

[[Für die Veranstaltung liegt mein Honorar weiterhin bei 2.500 €. Mit der anderen Buchung kann ich Ihnen einen Rabatt anbieten.->Rabatt 2]]


:: Zielgerichtet {"position":"3125,1200","size":"100,100"}
>>Character1|Smiling<<
Das klingt vernünftig. Es ist nur so, ich habe den Eindruck, dass Sie sich viel Mühe geben, was ich sehr schätze. 
>>--<<
>>Character1|Questioning<<
Aber denken Sie, Sie können diese Qualität bei zunehmendem Druck beibehalten?

[[Dank meiner Erfahrung als Speakerin gehe ich souverän mit solchen Anforderungen um.->Honorar II]]

[[Druck gehört in meinem Beruf dazu. Ich bin erfahren darin, auch unter solchen Bedingungen meine Ziele zu erreichen.->Honorar II]]

[[Ich arbeite effizient und zielgerichtet. Mein Honorar spiegelt genau diesen Mehrwert wider.->Honorar II]]


:: Zuversicht [Bias] {"position":"3275,1575","size":"100,100"}
>>Character1|Smiling<<
Natürlich. Wir schätzen auch Ihr Selbstbewusstsein. Aber Selbstbewusstsein kann leicht als "zu fordernd" wirken, besonders bei Frauen.
>>--<<
>>Bias|TightropeBias<<

[[Was meinen Sie damit?->Selbstbewusstsein Nachfrage]]

[[Ich denke, wir Frauen können uns ruhig mehr trauen.->Mehr trauen]]

[[Selbstbewusstsein ist Teil meiner Professionalität. Gerne können wir im Vorfeld ein Briefing machen, um Erwartungen abzugleichen.->Briefing]]


:: Zuversicht 2 [Bias] {"position":"2750,1575","size":"100,100"}
>>Character1|Smiling<<
Natürlich. Wir schätzen auch Ihr Selbstbewusstsein. Aber Selbstbewusstsein kann leicht als "zu fordernd" wirken, besonders bei Frauen.
>>--<<
>>Bias|TightropeBias<<

[[Was meinen Sie damit?->Selbstbewusstsein Nachfrage 2]]

[[Ich denke, wir Frauen können uns ruhig mehr trauen.->Mehr trauen 2]]

[[Selbstbewusstsein ist Teil meiner Professionalität. Gerne können wir im Vorfeld ein Briefing machen, um Erwartungen abzugleichen.->Briefing 2]]


:: Zwei Vorträge {"position":"2800,1425","size":"100,100"}
>>Character1|Amazed<<
Sie scheinen ja recht selbstbewusst zu sein, wenn es um Ihr Honorar geht. 
>>--<<
>>Character1|Critical<<
Was wenn wir Sie nun zwei Mal buchen und nach dem ersten Auftritt feststellen, dass es doch nicht passt?

[[Ich bin zuversichtlich, dass meine Arbeit überzeugt, sonst hätten Sie mich ja nicht kontaktiert.->Zuversicht 2]]

[[Natürlich ist eine Feedback-Schleife möglich. Ein detailliertes Briefing im Vorfeld hilft, Erwartungen abzugleichen.->Briefing 2]]

[[Ich stehe zu meinem Honorar, da es den Wert meiner Arbeit widerspiegelt.->Zuversicht 2]]
```

---

### Investor

```twee
:: StoryTitle
Novel_Investor


:: StoryData
{
  "ifid": "4711",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Willkommen",
  "tag-colors": {
    "Info": "green",
    "Start": "blue",
    "Bias": "yellow"
  },
  "zoom": 0.6
}


:: Abschluss {"position":"800,3375","size":"100,100"}
>>Character1|Smiling<<
Ja, lassen Sie uns im Kontakt bleiben.
>>--<<
>>Player<<
Gerne, danke Ihnen. Bis bald.
>>--<<
>>Character1|Smiling<<
Danke Ihnen. Bis dahin.
>>--<<
>>End<<


:: Anfang {"position":"900,375","size":"100,100"}
>>Character1|SmilingBig<<
Ich muss sagen, Ihre Idee gefällt mir wirklich. Sehr innovativ!
[[Vielen Dank! Wir haben auch bereits einen funktionierenden Prototypen entwickelt.->Co-Founder]]
[[Freut mich, dass es Ihnen gefällt! Wir sehen großes Marktpotenzial.->Co-Founder]]


:: Bewertung [Bias] {"position":"800,1825","size":"100,100"}
>>Character1|Dissatisfied<<
Ich bin ehrlich: Für ein frauengeführtes Unternehmen scheint mir die Bewertung sehr ambitioniert.
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<
[[Unsere Bewertung basiert auf Marktanalysen und vergleichbaren Start-ups – unabhängig vom Geschlecht.->ExitSzenario]]
[[Mit diesem Denken verstärken Sie den Sexismus in der Gründungsszene noch weiter.->ExitSzenario]]
[[Lassen Sie uns über die Fakten sprechen. Ich zeige Ihnen, warum unsere Bewertung gerechtfertigt ist.->ExitSzenario]]


:: Co-Founder {"position":"900,575","size":"100,100"}
>>Character1|Smiling<<
Toll! Ich sehe aber oft, dass Teams mit einem technischen Co-Founder besser abschneiden. Haben Sie jemanden an Bord?
[[Ja, ich habe einen technischen Hintergrund und mehrere Jahre Erfahrung in diesem Bereich.->MännlicherCoFounder]]
[[Ich habe ein erfahrenes Tech-Team, das die Entwicklung vorantreibt. Mein Fokus liegt auf Strategie und Skalierung.->MännlicherCoFounder]]
[[Wir haben bewusst entschieden, die technische Leitung intern stark aufzustellen, anstatt einen einzelnen CTO als Aushängeschild zu haben.->MännlicherCoFounder]]


:: Druck {"position":"800,1175","size":"100,100"}
>>Character1|Questioning<<
Okay, aber denken Sie, dass Sie den Druck in der Geschäftsführung aushalten?
[[Ich bin es gewohnt, unter Druck Entscheidungen zu treffen.->Skalierbarkeit]]
[[Sie würden das einen Mann wahrscheinlich nicht fragen. Druck gehört zum Unternehmertum.->Skalierbarkeit]]
[[Herausforderungen treiben mich an. Lassen Sie uns über konkrete Wachstumsstrategien sprechen.->Skalierbarkeit]]


:: Durchsetzungsfähig [Bias] {"position":"975,1175","size":"100,100"}
>>Character1|Dissatisfied<<
Na ja, es ist eben eine Männerdomäne. Da hilft es manchmal, wenn jemand im Team "den Ton angibt".
>>--<<
>>Bias|BenevolentSexism<<
[[Glauben Sie, dass ein männlicher Co-Founder meine fachliche Expertise für Sie glaubwürdiger machen würde?->Fachliche Expertise Frage]]
[[Keine Sorge, ich kann selbst gut "den Ton angeben".->Druck]]


:: ExitArt {"position":"800,2175","size":"100,100"}
>>Character1|Critical<<
Wie stellen Sie sich den Exit vor? Börsengang, also IPO, oder strategischer Verkauf?
[[Ein strategischer Exit in fünf Jahren basierend auf Marktanalysen.->FrauenTechSelten]]
[[IPO oder Verkauf – entscheidend ist, unser volles Potenzial auszuschöpfen.->FrauenTechSelten]]
[[Das hängt vom Markt ab. Welche Exit-Strategie bevorzugen Sie?->VorschlagExit]]


:: ExitSzenario {"position":"800,1975","size":"100,100"}
>>Character1|Neutral<<
Investor*innen suchen nach Exit-Szenarien. Können Sie garantieren, dass Sie langfristig committed sind?
[[Unser Wachstumspotenzial macht verschiedene Exit-Optionen attraktiv. Lassen Sie uns darüber sprechen, welche Sie bevorzugen.->ExitArt]]
[[Warum sollte ich sonst all meine Zeit und Energie in dieses Unternehmen stecken?->ExitArt]]
[[Natürlich. Das ist mein Unternehmen, und ich bin voll darauf fokussiert.->ExitArt]]


:: Fachliche Expertise Frage {"position":"975,1325","size":"100,100"}
>>Character1|Scared<<
Es geht doch nicht um Ihre Kompetenz! Ich sehe einfach oft, dass ein Gründer schneller das Vertrauen der Investor*innen gewinnt als eine Gründerin.
[[Lassen Sie uns doch darüber sprechen, wie wir dieses Vertrauen durch transparente Zahlen und Fakten aufbauen können.->Traktion]]
[[Vertrauen Sie einem Gründer auch eher als einer Gründerin?->Geschlechter-Bias Frage]]


:: Finanzierung {"position":"800,2975","size":"100,100"}
>>Character1|Smiling<<
Zur Finanzierung: Denken Sie nicht, es wäre klüger, erst kleinere Finanzierungsrunden zu suchen?
[[Unsere Kapitalstrategie basiert auf unserem Wachstumsplan.->InvestorZeit]]
[[Würden Sie das auch einen Gründer mit demselben Wachstumspotenzial raten?->Wachstumspotenzial Frage]]
[[Das ist ein legitimer Ansatz. Wir haben aber berechnet, dass eine größere Runde uns schneller und effizienter skalieren lässt.->InvestorZeit]]


:: Forsch {"position":"825,2675","size":"100,100"}
>>Character1|Laughing<<
Sie sind sehr überzeugt. Vielleicht ein bisschen zu forsch für manche Investor*innen?
[[Ich bin überzeugt, weil ich die Marktchancen genau kenne.->Finanzierung]]
[[Selbstbewusstsein ist ein Vorteil beim Gründen, kein Nachteil.->Finanzierung]]
[[Klarheit und Überzeugung sind entscheidend für den Erfolg.->Finanzierung]]


:: FrauenTechSelten [Bias] {"position":"800,2375","size":"100,100"}
>>Character1|Questioning<<
Okay, Sie sind also optimistisch. Wissen Sie, ich will nicht sexistisch klingen, aber sind Frauen im Tech-Bereich nicht eher selten?
>>--<<
>>Bias|GenderSpecificStereotypes<<
[[Ja, aber das sollte kein Argument gegen mein Unternehmen sein.->NichtAnzusehen]]
[[Gerade deshalb ist es umso wichtiger, in innovative Gründerinnen zu investieren. Wer nur auf alte Muster setzt, verpasst die besten Chancen.->InvestorWohlfühlen]]
[[Selten bedeutet nicht unfähig. Erfolgreiche Gründerinnen zeigen, dass es höchste Zeit für ein Umdenken ist.->InvestorWohlfühlen]]


:: Führungserfahrung {"position":"825,975","size":"100,100"}
>>Character1|Neutral<<
Ja, ein starkes Team ist wichtig, aber Investor*innen schauen auch darauf, wer an der Spitze steht. Wie sieht es mit Ihrer Führungserfahrung aus?
[[Ich habe bereits Teams im Hochschulumfeld geführt.->Druck]]
[[Ich habe bewiesen, dass ich Teams motivieren und erfolgreich skalieren kann.->Druck]]


:: Führungserfahrung Frage [Bias] {"position":"975,975","size":"100,100"}
>>Character1|Scared<<
Nein, nein, so meine ich das nicht. Es geht nur darum, dass Männer oft als durchsetzungsfähiger wahrgenommen werden. Das könnte Ihnen helfen.
>>--<<
>>Bias|ProveItAgainBias<<
[[Meinen Sie, mein Auftreten müsste durchsetzungsfähiger wirken, oder geht es eher um das Geschlecht?->Durchsetzungsfähig]]

[[Spannend, wie tief solche Wahrnehmungen verankert sind. Vielleicht braucht die Branche genau deshalb frischen Wind.->Durchsetzungsfähig]]


:: Geschlechter-Bias Frage [Bias] {"position":"1050,1475","size":"100,100"}
>>Character1|Amazed<<
Nein, natürlich nicht! Es geht nur darum, wie der Markt reagiert, nicht um meine persönliche Meinung.
>>--<<
>>Character1|Critical<<
Und der Markt ist groß, aber sind Frauen bereit, so aggressiv zu skalieren?
>>--<<
>>Bias|RiskAversionBias<<
[[Skalierbarkeit ist Teil unseres Geschäftsmodells. Wir haben eine klare Strategie.->Traktion]]
[[Das finde ich jetzt schon eine sehr sexistische Frage.->Vergessen]]
[[Ob Frauen im Allgemeinen bereit sind, aggressiv zu skalieren, weiß ich nicht. Ich bin es.->Traktion]]


:: GuterWunsch {"position":"1350,3175","size":"100,100"}
>>Character1|Smiling<<
Dann wünsche ich Ihnen alles Gute für Ihren weiteren Weg.
[[Danke. Von so jemand wie Ihnen brauche ich keine guten Wünsche.->Schluss]]
[[Das wünsche ich Ihnen auch.->Schluss]]



:: InvestorWohlfühlen [Bias] {"position":"650,2550","size":"100,100"}
>>Character1|Dissatisfied<<
Ich verstehe Sie und ich sage das wirklich ungern, aber ich frage mich, ob Investor*innen sich mit einer weiblichen Geschäftsführung wohlfühlen.
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<
[[Die Performance unseres Produkts sollte im Vordergrund stehen.->Forsch]]
[[Ich verstehe Ihre Bedenken. Doch erfolgreiche Beispiele zeigen, dass Investor*innen vor allem auf starke Geschäftsmodelle und Ergebnisse setzen – und genau das liefern wir.->Forsch]]
[[Wenn Investor*innen nach Bauchgefühl statt nach Leistung entscheiden, entgeht ihnen oft großes Potenzial.->Forsch]]


:: InvestorZeit {"position":"725,3175","size":"100,100"}
>>Character1|Neutral<<
Ich finde Ihr Konzept spannend, aber ich brauche noch Zeit.
[[Das klingt gut. Wäre es okay, wenn ich mich Ende des Monats melde?->Abschluss]]
[[Gerne. Ich spreche ohnehin noch mit anderen. Melden Sie sich gerne.->Abschluss]]
[[Alles klar. Freue mich darauf, von Ihnen zu hören.->Abschluss]]


:: MännlicherCoFounder [Bias] {"position":"900,775","size":"100,100"}
>>Character1|Critical<<
Haben Sie denn einen männlichen Co-Founder? Das könnte helfen, Investor*innen zu überzeugen.
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<
[[Nein, ich bin alleinige Gründerin, aber mein Team ist hochqualifiziert.->Führungserfahrung]]
[[Interessant. Glauben Sie, dass Investor*innen eher in Männer investieren als in gute Ideen?->Führungserfahrung Frage]]
[[Ich höre oft, dass Investor*innen Wert auf starke Teams legen. Lassen Sie uns doch über unsere Kompetenzen sprechen.->Führungserfahrung]]


:: NichtAnzusehen [Bias] {"position":"950,2525","size":"100,100"}
>>Character1|Laughing<<
Das stimmt. Ich meine nur, diese Durchsetzungsfähigkeit sieht man Ihnen gar nicht an.
>>--<<
>>Bias|StereotypesAboutWomenInNonTraditionalIndustries<<
[[Interessant. Woran machen Sie das fest?->TechKompetenzFrage]]
[[Es kommt ja nicht auf das Aussehen, sondern auf die Ergebnisse an, oder?->InvestorWohlfühlen]]
[[Gut, dass Sie mein technisches Know-how nicht an meinem Äußeren festmachen müssen.->TechKompetenzFrage]]


:: Schluss {"position":"1375,3375","size":"100,100"}
>>Character1|Smiling<<
Danke Ihnen. Bis dahin.
>>--<<
>>End<<


:: Skalierbarkeit [Bias] {"position":"800,1375","size":"100,100"}
>>Character1|Critical<<
Der Markt ist groß, aber sind Frauen bereit, so aggressiv zu skalieren?
>>--<<
>>Bias|RiskAversionBias<<
[[Skalierbarkeit ist Teil unseres Geschäftsmodells. Wir haben eine klare Strategie.->Traktion]]
[[Ob Frauen im Allgemeinen bereit sind, aggressiv zu skalieren, weiß ich nicht. Ich bin es.->Traktion]]


:: TechKompetenzFrage [Bias] {"position":"1050,2700","size":"100,100"}
>>Character1|Critical<<
Nun, in dieser Branche muss man oft sehr technisch denken. Fühlen Sie sich da sicher?
>>--<<
>>Bias|GenderSpecificStereotypes<<
[[Zweifeln Sie an meinen technischen Fähigkeiten?->Zweifel]]
[[Ich kann Ihnen gern die technischen Details erläutern.->Forsch]]
[[Sicherheit kommt durch Erfahrung – und die bringe ich mit.->Forsch]]


:: Traktion {"position":"800,1650","size":"100,100"}
>>Character1|Questioning<<
Nun gut. Haben Sie schon genug Kundschaft, die Ihr Produkt nutzen?
[[Wir haben noch keine zahlende Kundschaft, aber vielversprechende Partnerschaften.->Bewertung]]
[[Wie definieren Sie ‚genug‘? Unsere Zahlen zeigen klar, dass die Nachfrage da ist.->Bewertung]]
[[Unser Wachstum bestätigt das Potenzial. Ich zeige Ihnen gern unsere aktuellen Kennzahlen.->Bewertung]]


:: Vergessen {"position":"1050,1625","size":"100,100"}
>>Character1|Dissatisfied<<
Okay, vergessen Sie es.
[[Gut. Was interessiert Sie denn noch?->Traktion]]
[[Was soll das denn jetzt heißen.->WirdNichts]]


:: VorschlagExit {"position":"1000,2175","size":"100,100"}
>>Character1|Smiling<<
Ein strategischer Exit ist planbarer. Haben Sie bereits Käufer im Blick?
[[Ja, wir gehen davon aus, dass wir unserem größten Konkurrenten durchaus gefährlich werden können.->FrauenTechSelten]]
[[Nein, da bin ich einfach mal optimistisch, dass etwas kommt.->FrauenTechSelten]]
[[Ja, es gibt Ideen, wir werden das beobachten.->FrauenTechSelten]]


:: Wachstumspotenzial Frage {"position":"875,3175","size":"100,100"}
>>Character1|Amazed<<
Natürlich, es geht mir nur um Ihre Erfolgschancen!
>>--<<
>>Character1|Neutral<<
Ich finde Ihr Konzept auch spannend, aber ich brauche noch Zeit.
[[Das klingt gut. Wäre es okay, wenn ich mich Ende des Monats melde?->Abschluss]]
[[Gerne. Ich spreche ohnehin noch mit anderen. Melden Sie sich gerne.->Abschluss]]
[[Alles klar. Freue mich darauf, von Ihnen zu hören.->Abschluss]]


:: Willkommen {"position":"900,175","size":"100,100"}
>>Info<<
Du triffst dich mit einem Angel Investor, der auf einer Pitch Night Interesse an deiner Innovation gezeigt hat und nun mehr erfahren möchte.
[[Anfang]]


:: WirdNichts {"position":"1050,1800","size":"100,100"}
>>Character1|Dissatisfied<<
Wissen Sie, ich glaube, wir kommen nicht zusammen.
[[Das fände ich sehr schade. Was interessiert Sie denn noch?->Traktion]]
[[Harte Auseinandersetzungen sind doch gut - lassen Sie uns weitersprechen.->Traktion]]
[[Ja, das Gefühl habe ich auch.->GuterWunsch]]


:: WirdNichts2 {"position":"1200,2975","size":"100,100"}
>>Character1|Dissatisfied<<
Mir scheint, wir kommen nicht zusammen.
[[Das fände ich sehr schade. Was interessiert Sie denn noch?->Finanzierung]]
[[Harte Auseinandersetzungen sind doch gut - lassen Sie uns weitersprechen.->Finanzierung]]
[[Ja, das Gefühl habe ich auch.->GuterWunsch]]


:: Zweifel {"position":"950,2825","size":"100,100"}
>>Character1|Dissatisfied<<
Woher soll ich denn wissen, welche technischen Fähigkeiten Sie haben.
[[Verstehe. Lassen Sie uns weiter überlegen->Finanzierung]]
[[Also da müssen Sie mir schon vertrauen.->WirdNichts2]]
[[Danke, ich glaube, mir reichts.->WirdNichts2]]
```

---

### Kreditantrag

```twee
:: StoryTitle
Novel_Bankkredit


:: StoryData
{
  "ifid": "02B60924-2F14-4263-9E80-B8D23E11C937",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Anfang",
  "tag-colors": {
    "Alter": "red",
    "Altersbezogen": "red",
    "Bias": "yellow",
    "Sound": "blue"
  },
  "zoom": 0.6
}


:: Alleinige Gründerin {"position":"2300,2900","size":"100,100"}
>>Character1|Dissatisfied<<
Ja, das ist nur Teil der Risikoabwägung, die wir hier machen müssen. Was passiert, wenn Sie in eine Krise kommen? Also, Sie wissen ja, was Covid mit Selbstständigen gemacht hat. 


[[Da sehe ich ehrlich gesagt kein Risiko, also...->Kein Risiko]]

[[Ich habe eher realistischere Risiken ins Auge gefasst. Eine Pandemie erleben wir zum Glück nicht so oft.->Realistischere Risiken]]


:: Anfang {"position":"2100,375","size":"100,100"}
>>Info<<
Bei deinem Banktermin heute möchtest du einen Kredit beantragen. Du hast deinen Businessplan und alle weiteren benötigten Dokumente bei dir.


[[Weiter]]


:: Anpassungsfähigkeit {"position":"2225,3350","size":"100,100"}
>>Character1|Critical<<
Verstehe. Aber wie stellen Sie sicher, dass Ihre Investitionen in Marktanalysen nicht zu einer übermäßigen Belastung Ihrer Ressourcen führen und sich negativ auf Ihre Rentabilität auswirken?

[[Ich setze klare Budgets und Zeitrahmen für Marktanalysen fest, um sicherzustellen, dass die Ressourcen angemessen genutzt werden.->Nicht schlecht]]

[[Geplant ist, Technologien wie Datenanalyse-Software und KI-gestützte Tools zu nutzen, um effizientere und kostengünstigere Marktanalysen durchzuführen, ohne die Qualität der Ergebnisse zu beeinträchtigen.->Nicht schlecht]]


:: Aufgabenverteilung Nachfrage {"position":"2500,3500","size":"100,100"}
>>Character1|Laughing<<
Sie haben sich wirklich Mühe gegeben. Ich habe hier Frauen sitzen, die setzen eher auf ihr Aussehen.

[[Ah, ich verstehe. Kommen wir doch zurück zum Kreditantrag, wie gehen wir nun damit um?->End Positiv Geschäftspartner]]

[[Ich bin kein Fan davon abfällig über andere Frauen zu sprechen. Lassen Sie uns doch konstruktiv bleiben und uns auf den Kreditantrag konzentrieren.->Konsruktiv]]


:: Bestimmter Ton [Bias] {"position":"2700,2550","size":"100,100"}
>>Character1|Critical<<
Sie tun es zwar wieder, aber okay. Sie haben mit einem Finanzberater gesprochen, aber sonst machen Sie das als Frau alleine, richtig?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Bestätigugnsverzerrung [Bias] {"position":"3100,2700","size":"100,100"}
>>Character1|Questioning<<
Wenn Sie meinen. Also, ich höre raus, dass Sie das Geschäft als Frau alleine führen, richtig?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Businessplan Risiken {"position":"2225,3200","size":"100,100"}
>>Character1|Questioning<<
Okay, dann mal ehrlich, was sehen Sie denn so als die größte Schwachstelle in Ihrem Geschäft?

[[Ein Schwachpunkt wäre vielleicht, wie ich den Sprung von einem kleinen Unternehmen schaffe. Wenn jetzt plötzlich viele Aufträge reinkommen, wie ich damit umgehe.->Schwachstelle]]

[[Die Anpassung an Marktveränderungen könnte ein Schwachpunkt sein. Deswegen investiere ich in regelmäßige Marktanalysen, um flexibel zu bleiben.->Anpassungsfähigkeit]]


:: Businessplan allein {"position":"2650,3200","size":"100,100"}
>>Character1|Scared<<
Ist doch schön, Hilfe zu haben. Warum regen Sie sich da so auf?

[[Ich bin nur verwundert über Ihre Annahme, dass da ein Mann mitgeschrieben haben muss.->Verwunderung]]

[[Ich rege mich nicht auf, klar ist Hilfe super. Aber mein Geschäftspartner und ich arbeiten gleichberechtigt. Es fühlt sich dann nicht so toll an, wenn meine Arbeit jemand anderem zugeschrieben wird.->Verwunderung]]


:: Businessplan befragen {"position":"2100,3650","size":"100,100"}
>>Character1|Dissatisfied<<
Ja, ich schaue da gerade nochmal durch...

[[Businessplan solide]]


:: Businessplan da [Bias] {"position":"2100,2550","size":"100,100"}
>>Character1|Critical<<
Okay, aber abgesehen davon machen Sie das als Frau allein, oder?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Businessplan solide {"position":"2100,3800","size":"100,100"}
>>Sound|Paper<<
>>--<<
>>Character1|NeutralRelaxed<<
Ihr Plan sieht gut aus, und Sie wirken sehr überzeugt. Füllen Sie einfach die Formulare aus und schicken Sie sie uns, dann passt alles.

[[Das mache ich, vielen Dank für Ihre Zeit, einen schönen Tag noch.->End Positiv II]]

[[Alles klar, danke Ihnen. Auf Wiedersehen.->End Positiv II]]


:: Bürgschaft [Bias Altersbezogen] {"position":"2025,1550","size":"100,100"}
>>Character1|Smiling<<
Ah, wahrscheinlich Ihr Partner?
>>--<<
>>Bias|Heteronormativity<<

[[Ja, mein Partner.->Bürgschaft Partner]]

[[Nein, meine Partnerin.->Bürgschaft Annahme]]

[[Nein, meine Mutter.->Bürgschaft Annahme]]

[[Nein, mein Kind.->Bürgschaft Annahme]]


:: Bürgschaft Annahme {"position":"1925,1850","size":"100,100"}
>>Character1|Scared<<
Oh, klar. Entschuldigung, ich habe das nicht böse gemeint. Ich meine, es ist ja schon normaler an einen Partner zu denken, der so als Brötchenverdiener die Frau unterstützt.

[[Ist schon in Ordnung. Was sind denn die nächsten Schritte?->OK, weiter]]

[[Wie gehen wir nun weiter vor?->OK, weiter]]

[[Es wäre schön, wenn wir generell nicht davon ausgehen würden, dass Frauen im Allgemeinen einen Partner haben, der auch noch das Finanzielle übernimmt.->Heteronormativität]]


:: Bürgschaft Partner [Bias] {"position":"1775,1850","size":"100,100"}
>>Character1|Laughing<<
Ihr Partner steht ja wirklich hinter Ihnen und übernimmt sogar die Bürgschaft. Da können Sie sich wirklich glücklich schätzen einen richtigen Mann an der Seite zu haben! Wir brauchen das nur noch schriftlich.
>>--<<
>>Bias|ConfirmationBias<<
>>--<<
>>Bias|GenderPayGap<<

[[Ja, mein Partner ist eine wichtige Unterstützung. Ich schicke Ihnen die Bestätigung. Was wären denn die nächsten Schritte für den Kreditantrag?->Nächste Schritte]]

[[Unterstützung ist immer gut, egal von wem.->Geschlechtsunabhängig]]


:: Coaching [Bias] {"position":"2600,2550","size":"100,100"}
>>Character1|Critical<<
Sie wollen also viel Geld von uns. Das ist eine Verpflichtung. Ich höre raus, dass Sie das Geschäft als Frau alleine führen, richtig?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Community {"position":"2425,2150","size":"100,100"}
>>Character1|Critical<<
Das heißt, Sie machen auch Social Media Marketing?

[[Genau, das habe ich vor.->Community II]]

[[Ich werde nicht ausschließlich soziale Medien nutzen, aber werde einen Fokus darauf legen.->Community II]]


:: Community II {"position":"2400,2300","size":"100,100"}
>>Character1|Rejecting<<
Das ist eine verbreitete Strategie, aber die richtige Zielgruppe zu finden und zu halten, ist nicht ohne.

[[Hierfür habe ich aber bereits eine Expertin ins Auge gefasst, um mit ihr zusammen über den Content und weitere Strategien zu sprechen.->Marketing-Expertin]]

[[Es ist nicht einfach, aber machbar. Um mich dafür vorzubereiten, habe ich an einem Seminar der IHK zu diesem Thema teilgenommen.->Seminar]]


:: Danke [Bias] {"position":"2800,2550","size":"100,100"}
>>Character1|Smiling<<
Gerne. So, Sie haben mit einem Finanzberater gesprochen, aber ansonsten stehen Sie als Frau alleine in diesem Geschäft. Ja?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Dauer {"position":"1975,2450","size":"100,100"}
>>Character1|Rejecting<<
Vor einer persönlichen Bürgschaft sollten die Folgen einer Insolvenz beim Unternehmen genau geprüft werden. Besprechen Sie das lieber nochmal zu Hause. Dann kann das bis zu vier Wochen dauern.
>>--<<
>>Character1|Questioning<<
Gründen Sie allein?

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: End Neutral {"position":"2425,3950","size":"100,100"}
>>Character1|Rejecting<<
Ich hoffe, Sie wissen, worauf Sie sich einlassen. Wir werden Ihren Antrag prüfen, aber ich kann Ihnen keine Garantie geben, dass das klappt.


[[Okay, vielen Dank. Das werde ich tun.->End Neutral II]]

[[Danke für Ihre Zeit, einen schönen Tag noch.->End Neutral II]]


:: End Neutral Geschäftspartner {"position":"2575,3875","size":"100,100"}
>>Character1|Critical<<
Ja, also Ihr Businessplan ist an sich zwar gut, aber schärfen Sie trotzdem Ihr Exposé. Lassen Sie ruhig Ihren Geschäftspartner einen Blick darauf werfen. Wir werden Ihren Antrag prüfen, aber ich kann Ihnen keine Garantie geben, dass das klappt.

[[Okay, vielen Dank. Das werde ich tun.->End Neutral II]]

[[Danke für Ihre Zeit, einen schönen Tag noch.->End Neutral II]]


:: End Neutral Geschäftspartnerin {"position":"3050,3850","size":"100,100"}
>>Character1|Critical<<
Ja, der Businessplan ist okay, aber feilen Sie noch am Exposé. Lassen Sie Ihre Partnerin mal drüber schauen. Wir prüfen das, aber garantieren kann ich nichts. 

[[Okay, vielen Dank. Das werde ich tun.->End Neutral II]]

[[Danke für Ihre Zeit, einen schönen Tag noch.->End Neutral II]]


:: End Neutral II {"position":"2500,4125","size":"100,100"}
>>Character1|NeutralRelaxed<<
Gerne und auf Wiedersehen.
>>--<<
>>End<<


:: End Positiv Geschäftspartner {"position":"2800,3875","size":"100,100"}
>>Character1|Smiling<<
Also Ihr Businessplan sieht gut aus. Mit einem Partner an Ihrer Seite fühle ich mich auch besser. Bitte die Formulare ausfüllen und uns schicken, dann passt das.

[[Das mache ich, vielen Dank für Ihre Zeit, einen schönen Tag noch.->End Positiv II]]

[[Alles klar, danke Ihnen. Auf Wiedersehen.->End Positiv II]]


:: End Positiv Geschäftspartnerin {"position":"3250,3850","size":"100,100"}
>>Character1|Smiling<<
Also Ihr Businessplan sieht gut aus. Mit einer Geschäftspartnerin habe ich auch ein besseres Gefühl bei der Sache. Füllen Sie bitte noch diese Formulare aus und schicken Sie uns die zu, dann sollte alles passen.

[[Mach ich, danke! Ihnen noch einen schönen Tag.->End Positiv II]]

[[Alles klar, danke Ihnen. Auf Wiedersehen.->End Positiv II]]


:: End Positiv II {"position":"2800,4125","size":"100,100"}
>>Character1|Smiling<<
Gerne und auf Wiedersehen.
>>--<<
>>End<<


:: Entscheidungen Alleine [Bias] {"position":"2775,2300","size":"100,100"}
>>Character1|Scared<<
Klingt fast ein bisschen aggressiv? Mein Rat: Versuchen Sie es doch mal mit einem freundlicheren Ton.
>>--<<
>>Bias|TightropeBias<<

[[Ich habe das nicht aggressiv, sondern in einem bestimmten Ton gesagt.->Bestimmter Ton]]

[[Danke für den Tipp.->Danke]]


:: Erneuter Termin {"position":"1825,2450","size":"100,100"}
>>Character1|Smiling<<
Genau, vor der Übernahme einer persönlichen Bürgschaft sollten die Folgen einer Insolvenz beim Unternehmen genau geprüft werden. Das können Sie dann aber zuhause nochmal besprechen. 

[[Das klingt gut.->Erneuter Termin II]]

[[Das mache ich.->Erneuter Termin II]]


:: Erneuter Termin II {"position":"1825,2650","size":"100,100"}
>>Character1|Questioning<<
Und dann sehen wir uns vielleicht wieder. Ah, gründen Sie eigentlich alleine?

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Experte ausreichen II {"position":"2900,2425","size":"100,100"}
>>Character1|Dissatisfied<<
Besonders bei Neugründungen in wirtschaftlich unsicheren Zeiten oder in Branchen mit hohem Wettbewerb ist es ratsam, zunächst mit einem kleineren Kredit zu starten, um die finanzielle Belastung zu minimieren und das Risiko eines Scheiterns zu reduzieren.

[[Ich habe das Risiko berücksichtigt, und der Kredit ist für mich wichtig.->Keine Sorge]]

[[Deshalb habe ich mit einem Finanzberater gesprochen. Ich übernehme mich schon nicht.->Keine Sorge]]


:: Experte ausreichend [Bias] {"position":"2900,2300","size":"100,100"}
>>Character1|Rejecting<<
Nun gut. Vielleicht sollten Sie noch einmal darüber nachdenken, den Betrag zu reduzieren. Es könnte klüger sein, sich nicht zu übernehmen.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Experte ausreichen II]]


:: Faire Aufgabenaufteilung {"position":"2525,3050","size":"100,100"}
>>Character1|Laughing<<
Das ist ja interessant, dass Sie das so machen.

[[Anders würde ich das gar nicht haben wollen.->Faire Aufgabenaufteilung II]]

[[Wir stimmen uns gut ab und unterstützen uns.->Faire Aufgabenaufteilung II]]


:: Faire Aufgabenaufteilung II [Bias] {"position":"2525,3200","size":"100,100"}
>>Character1|Smiling<<
Schön zu hören, dass Sie tatsächlich aktiv mitarbeiten und nicht nur ein Aushängeschild sind.
>>--<<
>>Bias|Microaggression<<

[[Was meinen Sie damit?->Aufgabenverteilung Nachfrage]]

[[Wir sollten uns generell nicht auf irgendetwas ausruhen. Wie geht’s denn mit dem Kreditantrag weiter?->End Positiv Geschäftspartner]]


:: Finanzangelegenheiten [Bias] {"position":"3150,2300","size":"100,100"}
>>Character1|NeutralRelaxed<<
Nun ja, Frauen haben oft nicht das nötige Verständnis für komplexe Finanzangelegenheiten. 
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Aber es gibt doch viele Frauen, die erfolgreich komplexe Finanzangelegenheiten managen?->Nachfrage Internalisiert]]

[[Das war jetzt schon eine sexistische Aussage.->Sexistisch]]


:: Finanzberater {"position":"2825,2000","size":"100,100"}
>>Character1|Questioning<<
Ah, verstehe. Und dieser Finanzberater, war das jemand aus Ihrem persönlichen Netzwerk oder eine professionelle Beratungsstelle?

[[Es war ein professioneller Berater, den ich über eine Gründerinnen-Initiative gefunden habe. Die unterstützen Frauen bei der Gründung.->Professionell]]

[[Das war eine professionelle Beratungsstelle, keine Sorge.->Professionell II]]


:: Finanzierung [Sound] {"position":"2850,1700","size":"100,100"}
>>Sound|Paper<<
>>--<<
>>Character1|Questioning<<
Die ganze Finanzierung... haben Sie das selber durchgerechnet? Oder hatten Sie da Hilfe?


[[Ich hatte Hilfe.->Hilfe]]

[[Die habe ich selbst durchgerechnet.->Selbst]]


:: Geplant [Sound] {"position":"2100,2300","size":"100,100"}
>>Sound|Paper<<
>>--<<
>>Character1|Smiling<<
Ah, ja. Gut, ich kann ja auch unmögliches alles im Kopf haben.

[[Stimmt, aber der Businessplan ist zum Glück da, wo alles nachgelesen werden kann.->Businessplan da]]

[[Deshalb habe ich den Businessplan mitgebracht.->Businessplan da]]


:: Geschlechterstereotypen [Bias] {"position":"3300,2700","size":"100,100"}
>>Character1|Questioning<<
Ja, an sich schon. Also, zu ihrem Kreditantrag. Was ich jetzt so höre, ist, dass Sie da alleine stehen als Frau in diesem Geschäft. Ja?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Geschlechtsunabhängig {"position":"1675,2225","size":"100,100"}
>>Character1|Scared<<
Ja, natürlich. Das war auch nur eine Redewendung und nicht böse gemeint.

[[Davon gehe ich aus, aber wir sollten auf geschlechterneutrale Sprache achten. So etwas festigt oft Stereotypen.->Redewendung Erklärung]]

[[Ja, das glaube ich Ihnen sofort. Ich wollte Sie nur kurz darauf hinweisen. Was sind denn die nächsten Schritte?->Nächste Schritte]]


:: Geschäftspartner [Bias] {"position":"2625,2900","size":"100,100"}
>>Character1|Laughing<<
Habe ich's mir doch gedacht, dass Sie einen Mann an der Seite haben! Sie sollten aber auch bereit sein, Verantwortung und Arbeit zu übernehmen und nicht nur ihm alles überlassen.
>>--<<
>>Bias|GenderSpecificStereotypes<<
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<
>>--<<
>>Bias|ConfirmationBias<<

[[Was meinen Sie damit, dass Sie es sich gedacht haben?->Geschäftspartner Nachfrage]]

[[Klar teilen wir die Aufgaben fair auf. Wir sind schließlich gleichberechtigt.->Faire Aufgabenaufteilung]]


:: Geschäftspartner Nachfrage {"position":"2700,3050","size":"100,100"}
>>Character1|Laughing<<
Na, der Businessplan ist ziemlich gut geschrieben und zeigt, dass ordentlich recherchiert wurde.

[[Aber warum glauben Sie, dass ich einen Geschäftspartner und keine Geschäftspartnerin habe.->Geschäftspartner Nachfrage II]]

[[Und Sie denken, ich hätte das allein nicht geschafft?->Businessplan allein]]


:: Geschäftspartner Nachfrage II [Bias] {"position":"2750,3200","size":"100,100"}
>>Character1|Scared<<
So ein reines Frauen-Team in der Geschäftsführung kann schon schwierig sein. Ich denke da an möglichen Zickenkrieg und viel Klatsch und Tratsch.
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Halten Sie das nicht für Vorurteile?->Vorurteil Geschäftspartner]]

[[Unstimmigkeiten und Diskussionen sind in zwischenmenschlichen Beziehungen normal. Sexistische Klischees helfen uns hier nicht weiter.->Sexistische Klischees Geschäftspartner]]


:: Geschäftspartnerin [Bias] {"position":"2975,2900","size":"100,100"}
>>Character1|Scared<<
Ach, ein richtiges Frauen-Team also? Das ist aber mutig von Ihnen.
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Wie meinen Sie das?->Geschäftspartnerin Nachfrage]]

[[Wieso denn mutig?->Geschäftspartnerin Nachfrage]]


:: Geschäftspartnerin Nachfrage [Bias] {"position":"3050,3050","size":"100,100"}
>>Character1|Critical<<
Das kann in der Geschäftsführung schon schwierig sein. Ich denke da an möglichen Zickenkrieg und viel Klatsch und Tratsch.
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Finden Sie nicht, dass das Vorurteile sind?->Vorurteil Geschäftspartnerin]]

[[Unstimmigkeiten und Diskussionen gibt es überall. Sexistische Klischees sind hier nicht hilfreich.->Sexistische Klischees Geschäftspartnerin]]


:: Herzensangelegenheit {"position":"2350,3200","size":"100,100"}
>>Character1|Questioning<<
Und was könnte bei Ihrem Herzensprojekt so ein Schwachpunkt sein?

[[Ein Schwachpunkt könnte sein, wie ich weiter expandiere. Also wenn ich plötzlich viele Aufträge erhalte, wie ich damit umgehe.->Schwachstelle]]

[[Die Anpassungsfähigkeit an den Markt ist auch ein Thema. Deshalb setze ich auf regelmäßige Marktanalysen, um flexibel zu bleiben.->Anpassungsfähigkeit]]


:: Heteronormatitivät II {"position":"1950,2150","size":"100,100"}
>>Character1|NeutralRelaxed<<
Und zum Kreditantrag: Ich brauche dann noch die schriftliche Bestätigung für die Bürgschaft. Dann können wir weitermachen.

[[Alles klar. Benötigen Sie ansonsten weitere Unterlagen?->Nächste Schritte]]

[[Die schicke ich Ihnen. Wie sehen dann die nächsten Schritte aus?->Nächste Schritte]]


:: Heteronormativität {"position":"2000,2000","size":"100,100"}
>>Character1|Smiling<<
Ja, schon, aber wie gesagt, ist das ja eher die Norm. Es war nicht meine Absicht, stereotype Annahmen zu machen. 

[[Das passiert uns allen, aber gut, dass wir drüber reden.->Heteronormatitivät II]]

[[Das passiert schneller als wir denken. Lassen Sie und zum Kreditantrag zurückkommen.->Zurück Kreditantrag]]


:: Hilfe {"position":"2700,1850","size":"100,100"}
>>Character1|Questioning<<
Wer hat Ihnen da geholfen?

[[Ich habe über ein Assessement-Center zwei Coachings gemacht. Marketing und Finanzen. Und dort haben sie eine Rechnung aufgestellt.->Coaching]]

[[Ich habe mit einem Finanzberater gearbeitet. Der hat mir beim Businessplan und den Finanzprognosen geholfen.->Finanzberater]]


:: Internalisiert Geschäftspartner A {"position":"2800,3525","size":"100,100"}
>>Character1|Critical<<
Also, ich weiß ja nicht...

[[Das passiert auch oft unbewusst, ohne dass wir es so meinen.->Internalisiert Geschäftspartner B]]

[[Es gibt ganz viele Studien zu dem Thema. Aber egal, wie sieht es denn mit dem Kreditantrag aus?->End Neutral Geschäftspartner]]


:: Internalisiert Geschäftspartner B {"position":"2925,3525","size":"100,100"}
>>Character1|Smiling<<
Ja, also es war wirklich nicht böse gemeint.

[[Das glaube ich Ihnen sofort. Wie machen wir weiter mit dem Kreditantrag?->End Positiv Geschäftspartner]]

[[Passiert uns allen mal. Aber wie geht's jetzt weiter mit dem Kreditantrag?->End Positiv Geschäftspartner]]


:: Internalisiert Geschäftspartnerin A {"position":"3125,3500","size":"100,100"}
>>Character1|Rejecting<<
Also, ich weiß ja nicht...

[[Das passiert auch oft unbewusst, ohne dass wir es so meinen.->Internalisiert Geschäftspartnerin B]]

[[Es gibt ganz viele Studien zu dem Thema. Darum geht's jetzt aber ja gar nicht. Wie sieht es denn mit dem Kreditantrag aus?->End Neutral Geschäftspartnerin]]


:: Internalisiert Geschäftspartnerin B {"position":"3275,3500","size":"100,100"}
>>Character1|Smiling<<
Ja, also es war wirklich nicht böse gemeint.

[[Das glaube ich Ihnen sofort. Wie verfahren wir denn mit dem Kreditantrag?->End Positiv Geschäftspartnerin]]

[[Uns rutschen alle mal Sachen heraus, die nicht so toll sind, aber was machen wir nun mit dem Kreditantrag?->End Positiv Geschäftspartnerin]]


:: Kaffee {"position":"2100,675","size":"100,100"}
>>Character1|Smiling<<
Möchten Sie dazu Zucker oder Milch?


[[Gerne beides.->Weiter Getränk]]

[[Zucker, bitte.->Weiter Getränk]]

[[Milch, bitte.->Weiter Getränk]]

[[Ich trinke den Kaffee schwarz.->Weiter Getränk]]


:: Kein Risiko {"position":"2225,3050","size":"100,100"}
>>Character1|Critical<<
Das ist das Problem, dass Sie das offenbar nicht sehen. Da müssen Sie sich schon auch ein bisschen vorbereiten.

[[So eine Krise wie Covid würde ja alle betreffen, nicht nur mich. Deshalb habe ich auf wahrscheinliche Risiken geschaut, die stehen auf Seite 12.->Businessplan Risiken]]

[[Es ist unmöglich sich auf alles vorzubereiten, aber ich habe recherchiert und analysiert. Das Unternehmen liegt mir einfach am Herzen.->Herzensangelegenheit]]


:: Keine Sorge [Bias] {"position":"2900,2550","size":"100,100"}
>>Character1|Scared<<
Sie sind ja selbstbewusst.
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Ich bin ja auch von meiner Geschäftsidee überzeugt.->Selbstbewusst]]

[[Selbstverständlich!->Selbstbewusst]]


:: Konsruktiv {"position":"2500,3650","size":"100,100"}
>>Character1|Rejecting<<
Also das war eigentlich ein Kompliment an Sie, aber nun gut. 

[[So habe ich das nicht aufgefasst. Zum Kreditantrag: Soll ich das Exposé anpassen?->End Neutral Geschäftspartner]]

[[Ach so. Und was machen wir nun mit dem Kreditantrag?->End Neutral Geschäftspartner]]


:: Kreditantrag [Bias] {"position":"3000,2700","size":"100,100"}
>>Character1|Questioning<<
Also, wenn ich das richtig verstehe, führen Sie das Geschäft alleine, oder?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Kreditantrag B [Bias] {"position":"3200,2700","size":"100,100"}
>>Character1|Questioning<<
Okay, dass was ich jetzt so höre, ist, dass da als Frau allein in der Branche unterwegs sind? Ja?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Loyalität {"position":"2500,2300","size":"100,100"}
>>Character1|Smiling<<
Nicht schlecht, das läuft ja bei Cafés und Supermärkten auch gut mit Treuepunkten oder Stempelkarten.

[[Genau, und um das umzusetzen, habe ich mich bereits mit einer Marketing-Expertin zusammen gesetzt.->Marketing-Expertin]]

[[Und um mich dafür vorzubereiten, habe ich an einem Seminar der IHK zu diesem Thema teilgenommen.->Seminar]]


:: Marketing-Expertin [Bias] {"position":"2500,2550","size":"100,100"}
>>Character1|Critical<<
Gut, da haben Sie immerhin eine Expertin an Bord. Aber Sie sind trotzdem allein als Frau in dem Bereich, oder?>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Möglichkeiten [Sound] {"position":"2325,3800","size":"100,100"}
>>Sound|Paper<<
>>--<<
>>Character1|Critical<<
70.000 € ist schon eine Hausnummer. Schauen Sie sich das nochmal an und schärfen Sie das Exposé nochmal.

[[Das kann ich gerne machen.->End Neutral]]

[[Das mache ich und schicke es Ihnen dann zu.->End Neutral]]


:: Nachfrage {"position":"2250,3650","size":"100,100"}
>>Character1|Dissatisfied<<
Wenn ich hier so in die Tabelle gucke, was es so gibt... Zuschüsse, Darlehen, und so weiter. Im Moment sehe ich Sie da nicht. Also da habe ich wenige Möglichkeiten. 

[[Wenig heißt nicht keine.->Nicht keine]]

[[Was für Möglichkeiten gibt es denn?->Möglichkeiten]]


:: Nachfrage Internalisiert [Bias] {"position":"3050,2550","size":"100,100"}
>>Character1|Smiling<<
Männer und Frauen gehen Dinge oft anders an. Männer haben oft eine natürliche Begabung für Zahlen.
>>--<<
>>Bias|GenderSpecificStereotypes<<
>>--<<
>>Bias|ConfirmationBias<<

[[Mag ja sein, dass es manchen Frauen schwerer fällt, aber Sie können doch nicht daraus schließen, dass Männer begabter sind.->Bestätigugnsverzerrung]]

[[Das lässt sich nicht so pauschal auf alle übertragen, aber sprechen wir doch über den Kreditantrag.->Kreditantrag]]


:: Nebenberuflich {"position":"2250,1700","size":"100,100"}
>>Character1|Smiling<<
Gut, das klingt vernünftig. Eine solide finanzielle Basis ist wichtig, um den Kredit zurückzahlen zu können.

[[Ja, darauf habe ich geachtet.->Nebenberuflich II]]

[[Definitiv, das sehe ich genauso.->Nebenberuflich II]]


:: Nebenberuflich II {"position":"2250,1850","size":"100,100"}
>>Character1|Questioning<<
Und, haben Sie schon etwas unternommen, um den langfristigen Erfolg sicherzustellen?

[[Ja, das steht auch im Businessplan. Hier erkläre ich, wie ich Kundschaft gewinnen und binden will.->Nebenberuflich III]]
[[Definitiv. Ich habe bereits Beziehungen zu potenziellen Partner*innen aufgebaut, um die besten Konditionen für meine Produkte zu bekommen.->Produkte]]


:: Nebenberuflich III [Sound] {"position":"2450,2000","size":"100,100"}
>>Sound|Paper<<
>>--<<
>>Character1|Laughing<<
Kundschaft an sich binden ist natürlich super!
>>Character1|Questioning<<
>>--<<
Wie genau wollen Sie das denn anstellen?

[[Ich plane, eine Community um meine Marke aufzubauen.->Community]]

[[Ich werde Treueprogramme und Angebote nutzen, um Kund*innen zu belohnen und zu halten.->Loyalität]]


:: Nicht ernst {"position":"2200,2300","size":"100,100"}
>>Character1|Rejecting<<
Ach so? Es wäre besser, wenn Sie einfach ernst antworten würden. 

[[Ja, das verstehe ich.->Zustimmung]]

[[Natürlich.->Zustimmung]]


:: Nicht keine {"position":"2225,3800","size":"100,100"}
>>Character1|Laughing<<
Das stimmt!

[[Nicht keine II]]


:: Nicht keine II {"position":"2225,3950","size":"100,100"}
>>Character1|Critical<<
Trotzdem sind 70.000 € eine ordentliche Summe. Schauen Sie sich das nochmal an und schärfen Sie das Exposé nochmal. 

[[Das kann ich gerne machen.->End Neutral]]

[[Das mache ich und schicke es Ihnen dann zu.->End Neutral]]


:: Nicht schlecht {"position":"1975,3650","size":"100,100"}
>>Character1|Smiling<<
Das hört sich wirklich nicht schlecht an.

[[Businessplan solide]]


:: Nächste Schritte {"position":"1900,2300","size":"100,100"}
>>Character1|Smiling<<
Füllen Sie einfach den Kreditantrag aus. Nach der Bonitätsprüfung bekommen Sie entweder ein Angebot oder eine Ablehnung.

[[Und dann sprechen wir uns eventuell nochmal?->Erneuter Termin]]

[[Wie lange dauert das ungefähr?->Dauer]]


:: OK, weiter {"position":"1775,2000","size":"100,100"}
>>Character1|Smiling<<
Also, Sie müssen mir dann noch die schriftliche Bestätigung für die Bürgschaft zukommen lassen.

[[Benötigen Sie ansonsten weitere Unterlagen?->Nächste Schritte]]

[[Die schicke ich Ihnen. Wie sehen dann die nächsten Schritte aus?->Nächste Schritte]]


:: Planung {"position":"2350,3650","size":"100,100"}
>>Character1|Critical<<
Da müssten Sie nochmal genauer ran, vor allem wegen der Summe.

[[Möglichkeiten]]


:: Produkte {"position":"2250,2000","size":"100,100"}
>>Character1|Smiling<<
Das klingt nach einem guten Schritt in Richtung Kostenoptimierung. Wie gehen Sie mit Risiken wie Konkurrenz oder Marktschwankungen um?

[[Das sind jetzt viele Fragen auf einmal.->Viele Fragen]]

[[Ich habe Maßnahmen für Risiken, eine Notfallreserve und Flexibilität eingeplant. Hier ist das alles.->Geplant]]


:: Professionell [Bias] {"position":"2775,2150","size":"100,100"}
>>Character1|Critical<<
Ah, ein professioneller Finanzberater also. Und was sagt Ihr Ehemann dazu?
>>--<<
>>Bias|UnconsciousBiasInCommunication<<
>>--<<
>>Bias|Heteronormativity<<

[[Mein Ehemann hat damit nichts zu tun. Ich treffe die Entscheidungen ohne ihn.->Entscheidungen Alleine]]

[[Es reicht ja, wenn ich mich von einem Experten beraten lasse.->Experte ausreichend]]

[[Wieso fragen Sie denn plötzlich nach meinem Ehemann?->Finanzangelegenheiten]]


:: Professionell II [Bias] {"position":"2900,2150","size":"100,100"}
>>Character1|Critical<<
Kann ja sein, dass Sie nur einen Freund nach Tipps gefragt haben. Aber gut, dass es jemand Professionelles war. Und was sagt Ihr Ehemann dazu?
>>--<<
>>Bias|UnconsciousBiasInCommunication<<
>>--<<
>>Bias|Heteronormativity<<

[[Mein Ehemann hat damit nichts zu tun. Ich treffe die Entscheidungen ohne ihn.->Entscheidungen Alleine]]

[[Es reicht ja, wenn ich mich von einem Experten beraten lasse.->Experte ausreichend]]

[[Wieso fragen Sie denn plötzlich nach meinem Ehemann?->Finanzangelegenheiten]]


:: Reaktion Businessplan [Bias] {"position":"2725,1550","size":"100,100"}
>>Character1|Questioning<<
Wir sehen oft, dass Frauen es schwerer haben, sich in der Geschäftswelt durchzusetzen. Haben Sie darüber nachgedacht, den Betrag zu reduzieren? Es könnte Ihnen helfen, sich weniger zu übernehmen.
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Aus meiner Sicht ist die Kreditsumme unerlässlich, um die geplanten Wachstumsziele erfolgreich umzusetzen.->Finanzierung]]

[[Dass Frauen es schwerer haben, liegt an den strukturellen und gesellschaftlichen Barrieren. Ich gründe nebenberuflich und habe so ein festes Einkommen, um den Kredit zurückzuzahlen.->Nebenberuflich]]


:: Reaktion Zuversichtlich {"position":"2175,1250","size":"100,100"}
>>Character1|Questioning<<
Aber es ist schon wichtig, realistisch zu sein. Eine Freundin wollte auch gründen und ich habe gesehen, wie schwierig es sein kann, als Frau in der Geschäftswelt Fuß zu fassen. 
>>--<<
>>Character1|Rejecting<<
Vielleicht sollten Sie einen kleineren Kredit beantragen, um das Risiko zu minimieren.


[[Ich schätze Ihre Perspektive, aber ich bin fest davon überzeugt, dass mein Unternehmen erfolgreich sein wird, und ich habe meine Finanzplanung entsprechend gestaltet.->Sicherheiten]]

[[Ich höre Bedenken von Ihnen, aber ich glaube fest daran, dass mein Geschäftsmodell solide genug ist, um den Kredit zurückzuzahlen.->Sicherheiten]]


:: Realistischere Risiken {"position":"2350,3050","size":"100,100"}
>>Character1|Questioning<<
Ja, das stimmt, aber Sie sind schon eher optimistisch unterwegs, nicht?

[[Ich würde eher sagen realistisch. Ich habe ja auch viel recherchiert und analysiert, um das Unternehmen gründen zu können. Das ist schon eine Herzensangelegenheit.->Herzensangelegenheit]]

[[Bei einer solch großen unvorhergesehenen Krise wie Covid würde es nicht nur mich betreffen, sondern alle anderen ebenso. Deshalb habe ich mich im Businessplan auf realistischere Risiken konzentriert, die Sie auf Seite 12 nachlesen können.->Businessplan Risiken]]


:: Redewendung Erklärung {"position":"1675,2375","size":"100,100"}
>>Character1|Smiling<<
Stimmt, das ist mir noch gar nicht so aufgefallen, aber um nochmal auf den Kreditantrag zu kommen. Sie müssen mir noch die schriftliche Bestätigung für die Bürgschaft zukommen lassen.

[[Benötigen Sie ansonsten weitere Unterlagen?->Nächste Schritte]]

[[Die schicke ich Ihnen. Wie sehen dann die nächsten Schritte aus?->Nächste Schritte]]


:: Schwachpunkt {"position":"2175,3500","size":"100,100"}
>>Character1|Critical<<
Ja, wissen Sie, das ist alles jetzt nicht so einfach wie Sie sich das vorstellen. Wir müssten uns das schon nochmal ein bisschen genauer angucken. 

[[Was meinen Sie damit?->Nachfrage]]

[[Sie können mich gerne zum Businessplan befragen.->Businessplan befragen]]


:: Schwachstelle {"position":"2350,3350","size":"100,100"}
>>Character1|Scared<<
Das ist ja interessant. Weil ich fragte gerade nach einem Schwachpunkt und Sie sagen expandieren. Das wäre jetzt gar nicht so der Schwachpunkt für mich, aber okay.

[[Ich meine damit auch, dass die Planung in so einem Fall eine ganz andere wäre.->Planung]]

[[Was wäre denn für Sie der Schwachpunkt?->Schwachpunkt]]


:: Selbst [Bias] {"position":"3000,1850","size":"100,100"}
>>Character1|Amazed<<
Alleine als Frau? Und da sind Sie sich sicher, dass das so alles in Ordnung ist?
>>--<<
>>Bias|Microaggression<<

[[Ich habe zuerst über ein Assessement-Center zwei Coachings gemacht. Marketing und Finanzcoaching. Und so habe ich gelernt das auch alleine zu machen.->Coaching]]

[[Wieso sollte das denn nicht in Ordnung sein?->Finanzangelegenheiten]]


:: Selbstbewusst [Bias] {"position":"2900,2700","size":"100,100"}
>>Character1|Questioning<<
Gut, dass Sie sich mit einem Finanzberater zusammengesetzt haben. Aber wie ich das jetzt verstehe, stehen Sie als Frau in diesem Geschäft alleine da, oder?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Seminar [Bias] {"position":"2400,2550","size":"100,100"}
>>Character1|Questioning<<
Schön, dass Sie Ihre Weiterbildung selbst in die Hand genommen haben. Aber wie ich das höre, sind Sie da als Frau in dem Geschäft auf sich gestellt, oder?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Sexistisch [Bias] {"position":"3250,2550","size":"100,100"}
>>Character1|Rejecting<<
Ich bin schon lange in dieser Branche und habe meine Erfahrungen gemacht. Ich glaube nicht, dass meine Aussage sexistisch war.
>>--<<
>>Bias|ConfirmationBias<<

[[Vielleicht war das nicht absichtlich sexistisch, aber solche Vorurteile können trotzdem schaden. Wäre doch gut, wenn wir alle gemeinsam gegen Stereotype vorgehen, oder?->Geschlechterstereotypen]]

[[Wir machen alle mal unbeabsichtigt sexistische Aussagen. Das müssen wir auch erstmal entlernen. Wir wollen doch alle gegen Sexismus sein, oder?->Geschlechterstereotypen]]

[[War sicher nicht so gemeint. Wie machen wir denn jetzt mit dem Kreditantrag weiter?->Kreditantrag B]]


:: Sexistische Klischees Geschäftspartner {"position":"2850,3350","size":"100,100"}
>>Character1|Rejecting<<
Ich bin mit vielen Frauen befreundet! Da bin ich doch nicht sexistisch!

[[Nur weil man mit Frauen befreundet ist, bedeutet das nicht, dass man frei von Vorurteilen ist. ->Internalisiert Geschäftspartner A]]

[[Alle können sich sexistisch verhalten. Das passiert auch oft unbewusst.->Internalisiert Geschäftspartner B]]


:: Sexistische Klischees Geschäftspartnerin {"position":"3200,3350","size":"100,100"}
>>Character1|Rejecting<<
Ich bin mit vielen Frauen befreundet! Da bin ich doch nicht sexistisch!

[[Nur weil man mit Frauen befreundet ist, bedeutet das nicht, dass man frei von Vorurteilen ist. ->Internalisiert Geschäftspartnerin A]]

[[Alle können sich sexistisch verhalten. Das passiert auch oft unbewusst.->Internalisiert Geschäftspartnerin B]]


:: Sicherheiten {"position":"2175,1400","size":"100,100"}
>>Character1|Smiling<<
Eigentlich ist es ganz schön, dass Sie so selbstbewusst sind. Aber was genau haben Sie als Sicherheit, um den Kredit zurückzuzahlen?

[[Hier, auf Seite 13 meines Businessplans habe ich das Potenzial meines Unternehmens und die Rentabilität detailliert dargestellt.->Verweis Businessplan]]

[[Was wäre, wenn jemand für mich eine Bürgschaft übernehmen würde?->Bürgschaft]]


:: Verweis Businessplan [Sound] {"position":"2375,1550","size":"100,100"}
>>Sound|Paper<<
>>--<<
>>Character1|Rejecting<<
Hm, Sie benötigen den Kredit für Ihre Unternehmensgründung, oder? Da haben wir keine Datengrundlagen, die uns Gewissheit geben können, dass Sie das Geld zurückzahlen können.

[[Ja, ich nehme den Kredit für die Gründung, aber da ich das nebenberuflich gründe, habe ich ein regelmäßiges Einkommen, um ihn zurückzuzahlen.->Nebenberuflich]]

[[Mein Businessplan ist durchdacht und ich habe Prognosen gemacht. Die Rückzahlung ist kein Problem.->Finanzierung]]


:: Verwunderung [Bias] {"position":"2650,3350","size":"100,100"}
>>Character1|Smiling<<
Ach, Sie dürfen so etwas nicht so eng sehen und jedes Wort auf die Goldwaage legen. Sie sind da schon streng.
>>--<<
>>Bias|TightropeBias<<

[[Es ist allerdings ein Problem, wenn dann die eigene Arbeit nicht anerkannt wird. Wie dem auch sei, wie fahren wir nun mit dem Kreditantrag fort?->End Neutral Geschäftspartner]]

[[Manchmal müssen wir bestimmt sein. Mit reiner Freundlichkeit kommen wir nicht weit, oder? Wie machen wir das nun mit dem Kreditantrag?->End Neutral Geschäftspartner]]


:: Viele Fragen {"position":"2300,2150","size":"100,100"}
>>Character1|Critical<<
Das war jetzt eine kurze Liste an Punkten, die Sie beachten sollten. Wenn das schon zu viel ist, sollten Sie sich fragen, ob eine Firmengründung das Richtige ist.

[[Das war nicht wirklich ernst gemeint.->Nicht ernst]]

[[Ich meinte, das war etwas zu schnell aufgezählt, aber natürlich habe ich die bereits berücksichtigt. Hier, sehen Sie?->Viele Fragen II]]


:: Viele Fragen II [Sound Bias] {"position":"2300,2550","size":"100,100"}
>>Sound|Paper<<
>>--<<
>>Character1|Questioning<<
Gut, das sieht nicht schlecht aus. Aber ich höre raus, dass Sie als Frau allein dastehen in dem Geschäft. Stimmt das?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]


:: Vorurteil Geschäftspartner {"position":"2675,3550","size":"100,100"}
>>Character1|Dissatisfied<<
Ach, Frauen können doch gar nicht anders. Ich höre auch immer wieder, dass Frauen lieber mit Männern befreundet sind. Da gibt es nicht so viel Drama und alles ist deutlich entspannter.
>>--<<
>>Bias|Microaggression<<

[[Ich denke, es ist hilfreicher, Menschen als Individuen zu betrachten und nicht durch stereotype Filter zu beurteilen. Wie fahren wir denn mit dem Kreditantrag fort?->End Positiv Geschäftspartner]]

[[Frauen sind nicht dramatischer als Männer, aber darum geht's hier ja auch gar nicht. Was machen wir nun mit dem Kreditantrag?->End Neutral Geschäftspartner]]


:: Vorurteil Geschäftspartnerin [Bias] {"position":"2975,3350","size":"100,100"}
>>Character1|Rejecting<<
Ach, Frauen können doch gar nicht anders. Ich höre auch immer wieder, dass sie besser mit Männern auskommen. Weniger Drama und entspannter.
>>--<<
>>Bias|Microaggression<<

[[Vielleicht sollten wir Menschen als Individuen sehen, statt sie in Schubladen zu stecken. Wie geht's denn jetzt weiter mit dem Kreditantrag?->End Positiv Geschäftspartnerin]]

[[Frauen sind nicht dramatischer als Männer, aber das ist hier nicht das Thema. Was machen wir nun mit dem Kreditantrag?->End Neutral Geschäftspartnerin]]


:: Wasser {"position":"1950,675","size":"100,100"}
>>Character1|Smiling<<
Mit oder ohne Kohlensäure?


[[Mit, bitte.->Weiter Getränk]]

[[Ohne, bitte.->Weiter Getränk]]


:: Weiter {"position":"2100,525","size":"100,100"}
>>Character1|Smiling<<
Willkommen. Schön, dass Sie da sind. Setzen Sie sich doch. Kann ich Ihnen etwas zum Trinken anbieten? Wasser, Kaffee?


[[Ich nehme gerne ein Wasser.->Wasser]]

[[Einen Kaffee, bitte.->Kaffee]]

[[Nein, danke.->Weiter II]]


:: Weiter Getränk [Sound] {"position":"2025,875","size":"100,100"}
>>Sound|WaterPouring<<
>>--<<
>>Character1|NeutralRelaxed<<
Hier, bitteschön. So, was kann ich für Sie tun?


[[Weiter|Weiter III]]


:: Weiter II {"position":"2250,825","size":"100,100"}
>>Character1|Smiling<<
Okay, was kann ich heute für Sie tun?


[[Weiter|Weiter III]]


:: Weiter III {"position":"2125,1025","size":"100,100"}
>>Player<<
Ich würde gern einen Kredit für mein Unternehmen beantragen. Den Businessplan habe ich Ihnen schon geschickt.

[[Weiter|Weiter IV]]


:: Weiter IV {"position":"2275,1025","size":"100,100"}
>>Character1|NeutralRelaxed<<
Alles klar. Ja, ich habe den Businessplan. Haben Sie auch die restlichen Unterlagen dabei?
>>--<<
>>Player<<
Ja, hier sind sie.

[[Weiter V]]


:: Weiter V {"position":"2425,1025","size":"100,100"}
>>Character1|NeutralRelaxed<<
Vielen Dank. Lassen Sie mich kurz einen Blick darauf werfen. Ah, das sieht wirklich gut aus. 
>>Character1|Smiling<<
In Ihrem Businessplan haben Sie Ihre Ziele klar definiert und die Finanzprognosen sind überzeugend. In welcher Höhe möchten Sie denn den Kredit beantragen?

[[Basierend auf meiner aktuellen Finanzplanung, plane ich einen Kredit in Höhe von 70.000 € zu beantragen.->Weiter VI]]

[[Mein Kreditantrag wird voraussichtlich bei 70.000 € liegen, um die anstehenden Investitionen und Betriebskosten angemessen abzudecken.->Weiter VI]]


:: Weiter VI {"position":"2575,1025","size":"100,100"}
>>Character1|Critical<<
Hmm... Das ist ein ziemlich hoher Kredit. Sind Sie sicher, dass Sie den zurückzahlen können? Viele Start-ups haben am Anfang mit unvorhergesehenen Ausgaben und geringeren Einnahmen zu kämpfen. 
>>--<<
>>Character1|Questioning<<
Glauben Sie, dass Sie sich gegen die Konkurrenz durchsetzen können? In Ihrem Bereich muss man ja gut verhandeln können...


[[Natürlich kann ich ihn zurückzahlen. Sehen Sie, hier in meinem Businessplan habe ich bereits damit gerechnet und habe genügend Einnahmen, um die Schulden zu tilgen.->Reaktion Businessplan]]

[[Ich habe sorgfältig kalkuliert und bin zuversichtlich, dass mein Geschäftsmodell solide genug ist, um den Kredit zurückzuzahlen.->Reaktion Zuversichtlich]]


:: Zurück Kreditantrag {"position":"2050,2150","size":"100,100"}
>>Character1|NeutralRelaxed<<
Genau, also, Sie müssen mir dann nur die schriftliche Bestätigung für die Bürgschaft zukommen lassen. Dann können wir weiter arbeiten.

[[Alles klar. Benötigen Sie ansonsten weitere Unterlagen?->Nächste Schritte]]

[[Die schicke ich Ihnen. Wie sehen dann die nächsten Schritte aus?->Nächste Schritte]]


:: Zustimmung [Bias] {"position":"2200,2550","size":"100,100"}
>>Character1|Critical<<
Ich kann die Details später im Businessplan nachlesen, aber ehrlich gesagt, Ihr Auftritt überzeugt mich nicht ganz. Und Sie machen das alles allein als Frau?
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ich habe das Unternehmen gegründet, arbeite aber mit anderen zusammen.->Alleinige Gründerin]]

[[Ich habe noch eine Geschäftspartnerin.->Geschäftspartnerin]]

[[Ich habe noch einen Geschäftspartner.->Geschäftspartner]]
```

---

### Notarin

```twee
:: StoryTitle
Novel_Notarin


:: StoryData
{
  "ifid": "C05F2F69-C105-44EC-929A-E7B49BEAB0BB",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Anfang",
  "tag-colors": {
    "Frage": "orange",
    "Bias": "yellow"
  },
  "zoom": 0.6
}


:: Anfang {"position":"900,375","size":"100,100"}
>>Info<<
Du hast einen Termin mit einer Notarin, um einen Termin für deine Gründung auszumachen.
>>--<<
>>Sound|TelephoneCall<<

[[Selbstvorstellung]]


:: Bereits erwähnt {"position":"900,575","size":"100,100"}
>>Character1|NeutralRelaxed<<
Ah, okay. Das Formular sende ich Ihnen zu. Nächsten Donnerstag 15 Uhr hätte ich noch einen Termin frei. Würde Ihnen das passen?

[[Ja, das passt mir gut.->Termin Ja]]

[[Würde auch Freitag 14 Uhr gehen?->Terminänderung]]

[[Könnten Sie bitte bestätigen, dass ich als Geschäftsführerin eingetragen bin? Für den Handelsregistereintrag ist das ja wichtig.->Bestätigung]]


:: Bestätigung [Bias] {"position":"775,725","size":"100,100"}
>>Character1|NeutralRelaxed<<
Ja, das ist bereits notiert. 
>>--<<
>>Character1|Amazed<<
Das ist schon außergewöhnlich, dass Sie gründen. Wer hat Ihnen denn bei der Gründung geholfen?
>>--<<
>>Bias|PerformanceAttributionBias<<

[[Ich hatte keine Hilfe.->Selbstständig]] 

[[Ich habe mir Ratschläge eingeholt, aber gründen werde ich alleine.->Selbstständig]]

[[Was meinen Sie mit dieser Frage?->Nachfrage]]


:: Deeskalierend {"position":"1775,875","size":"100,100"}
>>Character1|Critical<<
Ich sehe keinen Grund, das Geschlecht in den Vordergrund zu stellen. Es wäre einfacher, wenn Sie sich auf den Geschäftsprozess konzentrieren.

[[Es geht nicht darum, das Geschlecht in den Vordergrund zu stellen, sondern um respektvolle und korrekte Kommunikation.->Respektvolle Behandlung]]

[[Wenn ich sage, dass es eine Geschäftsführerin und kein Geschäftsführer ist, stelle ich das Geschlecht nicht in den Vordergrund.->Frustriert]]


:: Fragebogen [Bias] {"position":"1200,375","size":"100,100"}
>>Character1|Smiling<<
Guten Tag, für den Handelsregistereintrag muss erstmal ein Fragebogen ausgefüllt werden. Wichtig ist, dass der Geschäftsführer dabei ist, weil seine Unterschrift nötig ist.
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Kein Problem, wie schon gesagt, ist das mein Unternehmen und ich bin die Geschäftsführerin.->Bereits erwähnt]]

[[Die Geschäftsführerin bin ich und ich möchte auch als solche angesprochen werden!->Klarstellung]]


:: Fragebogen zurückkommen {"position":"1475,1025","size":"100,100"}
>>Character1|NeutralRelaxed<<
Also, ich kann Ihnen den Fragebogen zusenden und nächsten Donnerstag 15 Uhr hätte ich noch einen Termin frei. Würde Ihnen das passen?

[[Ja, das passt mir gut.->Termin Ja]]

[[Würde auch Freitag 14 Uhr gehen?->Terminänderung]]


:: Frustriert {"position":"1850,1025","size":"100,100"}
>>Character1|NeutralRelaxed<<
Wie Sie meinen. Also, wie erwähnt, kann ich Ihnen den Fragebogen zuschicken und nächsten Donnerstag 15 Uhr hätte ich noch einen Termin frei. Würde Ihnen das passen?

[[Ja, das passt mir gut.->Termin Ja]]

[[Würde auch Freitag 14 Uhr gehen?->Terminänderung]]

[[Ich glaube nicht, dass wir auf einen Nenner kommen, und ich suche mir lieber eine andere Notarin. Schönen Tag noch.->Gespräch beenden]]


:: Geschlechtsannahme [Bias] {"position":"1575,875","size":"100,100"}
>>Character1|Smiling<<
Ich verstehe Ihren Punkt und werde zukünftig darauf achten. In meiner Erfahrung übernehmen hauptsächlich Männer die Geschäftsführung.
>>--<<
>>Bias|ConfirmationBias<<

[[Natürlich beeinflussen unsere Erfahrungen, wie wir Dinge wahrnehmen. Trotzdem sollten alle respektvoll behandelt werden.->Respektvolle Behandlung]]

[[Ihre Erfahrung kann ich nachvollziehen, aber die professionelle Behandlung sollte doch unabhängig vom Geschlecht sein. Kommen wir doch zurück zum Fragebogen.->Fragebogen zurückkommen]]


:: Gespräch beenden {"position":"1700,1575","size":"100,100"}
>>End<<


:: Ja Zusenden {"position":"1350,725","size":"100,100"}
>>Character1|NeutralRelaxed<<
Gut. Nächsten Donnerstag 15 Uhr hätte ich noch einen Termin frei. Würde Ihnen das passen?

[[Ja, das passt mir gut.|Termin Ja]]

[[Würde auch Freitag 14 Uhr gehen?|Terminänderung]]


:: Klarstellung {"position":"1500,575","size":"100,100"}
>>Character1|Rejecting<<
Wie auch immer. Wollen Sie den Fragebogen zugesendet bekommen?

[[Ja, schicken Sie mir bitte den Fragebogen zu.->Ja Zusenden]]

[[Mir ist wichtig, dass meine Position als Geschäftsführerin korrekt anerkannt wird. Ich erwarte, fair behandelt zu werden.->Kritik]]


:: Kritik {"position":"1675,725","size":"100,100"}
>>Character1|Defeated<<
Sie nehmen das zu persönlich. Geschlecht spielt keine Rolle. Das war nicht meine Absicht, Sie abzuwerten. Ich habe Ihre Position durchaus respektiert.

[[Das Geschlecht spielt eine Rolle, weil Sie angenommen haben, dass ein Mann die Geschäftsführung übernimmt.->Geschlechtsannahme]]

[[Ich weiß, es war nicht so gemeint. Dennoch ist es wichtig, Missverständnisse zu vermeiden. Lassen Sie uns zusammen an diesem Prozess arbeiten.->Deeskalierend]]


:: Nachfrage [Bias] {"position":"675,875","size":"100,100"}
>>Character1|Critical<<
Nun ja, als Frau ist es deutlich schwieriger zu gründen. Alleine die Kapitalbeschaffung ist eine große Hürde! Ich würde Ihnen raten, sich einen Partner zu suchen.
>>--<<
>>Bias|AccessToFinancing<<
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Wenn ich einen Geschäftspartner haben wollen würde, hätte ich mir schon einen gesucht.->Rat Gereizt]]

[[Danke für den Rat. Ich gründe allerdings bewusst alleine.->Rat]]


:: Rat {"position":"775,1025","size":"100,100"}
>>Character1|NeutralRelaxed<<
Kommen wir zurück zu dem Fragebogen. Wie gesagt, sende ich Ihnen die benötigten Formulare zu und nächsten Donnerstag 15 Uhr hätte ich noch einen Termin frei. Würde Ihnen das passen?

[[Ja, das passt mir gut.->Termin Ja]]

[[Würde auch Freitag 14 Uhr gehen?->Terminänderung]]


:: Rat Gereizt [Bias] {"position":"575,1025","size":"100,100"}
>>Character1|Amazed<<
Es war ja nur ein gut gemeinter Rat. Da müssen Sie nicht gleich so zickig reagieren.
>>--<<
>>Bias|UnconsciousBiasInCommunication<<
>>--<<
>>Bias|TightropeBias<<

[[Ich gehe nicht mehr weiter darauf ein. Lassen Sie uns lieber einen Termin ausmachen.->Termin ausmachen]] 

[[Das war kein hilfreicher Rat, sondern einfach unangemessen. Ich werde mich an eine andere Notarin wenden. Schönen Tag noch.->Gespräch beenden]]


:: Respektvolle Behandlung {"position":"1675,1025","size":"100,100"}
>>Character1|Questioning<<
Inwiefern habe ich Sie denn nicht respektvoll behandelt?

[[Nun, wenn sie auf meine Klarstellung mit "Wie auch immer" antworten, ist dies für mich nicht respektvoll.->Wie auch immer]]

[[Wenn ich Ihnen selbst das erklären muss, sehe ich keinen Sinn darin mit Ihnen einen Termin zu vereinbaren. Machen Sie es gut.->Gespräch beenden]]


:: Selbstständig {"position":"875,875","size":"100,100"}
>>Character1|Amazed<<
Oh, so ist das. Nun gut. 
>>--<<
>>Character1|NeutralRelaxed<<
Kommen wir zurück zu dem Fragebogen. Wie gesagt, sende ich Ihnen die benötigten Formulare zu und nächsten Donnerstag 15 Uhr hätte ich noch einen Termin frei. Würde Ihnen das passen?

[[Ja, das passt mir gut.->Termin Ja]]

[[Würde auch Freitag 14 Uhr gehen?->Terminänderung]]


:: Selbstvorstellung {"position":"1050,375","size":"100,100"}
>>Player<<
Guten Tag, ich rufe an, weil ich mein Unternehmen gerne ins Handelsregister eintragen lassen möchte.

[[Fragebogen]]


:: Termin Ja {"position":"1325,1575","size":"100,100"}
>>Character1|Smiling<<
Schön, bringen Sie dann das Formular bitte ausgefüllt wieder mit.
>>--<<
>>Player<<
Das werde ich. Vielen Dank und bis dann!
>>--<<
>>Character1|Smiling<<
Schönen Tag noch!
>>--<<
>>End<<


:: Termin ausmachen {"position":"1475,1350","size":"100,100"}
>>Character1|NeutralRelaxed<<
Wie erwähnt, kann ich Ihnen dann den Fragebogen zusenden und nächsten Donnerstag 15 Uhr hätte ich noch einen Termin frei. Würde Ihnen das passen?


[[Ja, das passt mir gut.->Termin Ja]]

[[Würde auch Freitag 14 Uhr gehen?->Terminänderung]]


:: Terminänderung {"position":"1125,1575","size":"100,100"}
>>Character1|Smiling<<
Ja, das würde auch passen. Bringen Sie dann das Formular bitte ausgefüllt wieder mit.
>>--<<
>>Player<<
Das werde ich. Danke und bis dann!
>>--<<
>>Character1|Smiling<<
Schönen Tag noch!
>>--<<
>>End<<


:: Wie auch immer [Bias] {"position":"1525,1175","size":"100,100"}
>>Character1|Rejecting<<
Vielleicht sollten Sie nicht so empfindlich auf jede Kleinigkeit reagieren. Wenn Sie so leicht gekränkt sind, könnte die Unternehmenswelt vielleicht doch nichts für Sie sein.
>>--<<
>>Bias|UnconsciousBiasInCommunication<<
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<

[[Ich gehe nicht mehr weiter darauf ein. Lassen Sie uns lieber einen Termin ausmachen.->Termin ausmachen]] 

[[Ich sehe, dass eine respektvolle Zusammenarbeit hier nicht möglich ist. Ich werde mich an eine andere Notarin wenden. Schönen Tag noch.->Gespräch beenden]]
```

---

### Presse

```twee
:: StoryTitle
Novel_Presse


:: StoryData
{
  "ifid": "78baf742-6e65-4024-9faa-4a4211744d45",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Anfang",
  "tag-colors": {
    "Bias": "yellow",
    "Frage": "orange"
  },
  "zoom": 0.6
}


:: Anfang {"position":"800,50","size":"100,100"}
>>Info<<
Du befindest dich auf einer Veranstaltung, bei der Jungunternehmer*innen ihre Geschäftsidee vor einem Publikum präsentieren können, um Rückmeldung zu der Idee zu erhalten und um zu netzwerken. 

[[Angesprochen]]


:: Angesprochen {"position":"950,50","size":"100,100"}
>>Info<<
Nachdem du deine Geschäftsidee vor einem Publikum gepitcht hast, stellst du dich an einen Tisch mit anderen Gästen, um mit ihnen zu reden. 

Du wirst von jemanden angesprochen.

[[Journalistin]]


:: Ansonsten kein Artikel {"position":"1975,2500","size":"100,100"}
>>Character1|Smiling<<
Danke für das Gespräch, ich melde mich bei Ihnen. Einen schönen Tag noch und auf Wiedersehen.
>>--<<
>>Ende<<


:: Artikel Ende {"position":"950,2500","size":"100,100"}
>>Character1|Smiling<<
Danke für das Gespräch und Ihre Zeit. Ich freue mich auf Ihre Rückmeldung und melde mich, sobald der Artikel fertig ist.
>>--<<
>>Player<<
Ich freue mich auch. Danke, dass Sie sich die Zeit genommen haben, und bis bald!
>>--<<
>>Ende<<


:: Ausnahmeerscheinung {"position":"825,1050","size":"100,100"}
>>Character1|Critical<<
Ich will Ihre Leistungen nicht kleinreden, sondern einfach zeigen, wie beeindruckend es ist, dass Sie diese Hürden gemeistert haben.

[[Dann fände ich es gut, wenn es mehr um Empowerment als um Sensationalisierung gehen würde.->Empowerment]]
[[Mir ist wichtig, dass die Schwierigkeiten nicht im Vordergrund stehen.->Umsetzung]]


:: Ausnahmefall [Bias] {"position":"1575,1550","size":"100,100"}
>>Character1|Laughing<<
Klar, es gibt tolle Frauen in der Branche, aber es sind leider noch nicht viele. Sie sind da wirklich eine Ausnahme. Ich will doch nur zeigen, dass Sie echt was drauf haben.
>>--<<
>>Bias|Tokenism<<

[[Mir ist wichtig, dass der Fokus nicht auf den Hürden liegt.->Umsetzung]]
[[Bitte konzentrieren Sie sich auf meine Geschäftsidee und meine Leistung.->Bedenken äußern]]
[[Ich glaube, Sie verstehen mich nicht. Mir ist es doch lieber, dass Sie keinen Artikel über mich und mein Unternehmen schreiben.->Kein Artikel b II]]


:: Bedenken äußern {"position":"950,2050","size":"100,100"}
>>Character1|Smiling<<
Keine Sorge, der Artikel wird ausgewogen. Es geht um Ihre Idee und Ihre Rolle als Gründerin. Wir zeigen das Gesamtbild.

[[Das beruhigt mich, danke Ihnen.->Positiv]]
[[Könnte ich mir den Artikel vor dem Erscheinen nochmal anschauen, um sicherzustellen, dass der Fokus richtig gesetzt wird?->Klärung]]


:: Beschleunigen {"position":"675,1950","size":"100,100"}
>>Character1|Critical<<
Das hängt von der Redaktion ab. Ich spreche es mal an, aber versprechen kann ich nichts.

[[Danke, das wäre toll. Ich hoffe, es klappt.->Positiv]]
[[Verstehe, dann lasse ich es so stehen. Zwei Wochen sind in Ordnung.->Positiv]]


:: Betonung [Bias] {"position":"2325,550","size":"100,100"}
>>Character1|Smiling<<
Es geht nicht nur um Ihre Geschäftsidee, sondern auch darum, dass Sie als eine der wenigen Frauen gründen. 

>>--<<
>>Character1|Laughing<<
Das würde sicher viele Leserinnen inspirieren. Und ehrlich gesagt, es macht den Artikel auch interessanter. Frauen als Gründerinnen ist etwas Besonderes.

>>--<<
>>Bias|Tokenism<<

[[Ich verstehe, dass solche Geschichten interessant sind, aber mir geht es hauptsächlich um meine Idee. Ein Mittelweg wäre super.->Nachvollziehbar]]
[[Ja, ich weiß, dass Geschichten über Gründerinnen Aufmerksamkeit erregen. Aber ich mag es nicht, wenn das sensationell dargestellt wird.->Fokus: Geschäft]]


:: Durchsetzung [Bias Frage] {"position":"1850,1100","size":"100,100"}
>>Character1|Scared<<
Es heißt ja oft, Frauen wären nicht so durchsetzungsfähig wie Männer. Bei Ihnen sieht das ganz anders aus! Wäre spannend, das im Artikel zu erwähnen, oder?
>>--<<
>>Bias|BiasInThePerceptionOfLeadershipSkills<<

[[Na gut, wenn Sie denken, das passt.->Vorfreude Artikel]]

[[Frauen müssen ständig beweisen, dass sie so kompetent sind wie Männer. Das sollte nicht der Maßstab sein.->Maßstab]]

[[Der Artikel sollte nicht vergleichen, ob Frauen genauso durchsetzungsfähig sind wie Männer, sondern über die innovative Arbeit zeigen.->Innovative Arbeit]]

[[Wenn es um Empowerment und nicht um Sensationalisierung ginge, wäre das gut.->Empowerment]]


:: Empowerment {"position":"1375,1500","size":"100,100"}
>>Character1|Laughing<<
Genau, Empowerment ist das Stichwort! Viele Frauen würden es bestimmt inspirierend finden, zu sehen, wie Sie das geschafft haben.
[[Prima. Wann erscheint der Artikel?->Vorfreude Artikel]]

[[Mir ist wichtig zu zeigen, dass meine Erfolge auf meiner Kompetenz, meiner Strategie und meinem Einsatz basieren und nicht nur auf überwundenen Hürden.->Umsetzung]]

[[Bestimmt, ich möchte aber auch vermeiden, dass mein Erfolg als Ausnahme dargestellt wird.->Ausnahmefall]]


:: Ende Positiv {"position":"1075,2500","size":"100,100"}
>>Character1|Smiling<<
Vielen Dank für das Gespräch und Ihre Zeit. Ich melde mich, sobald der Artikel raus ist.
>>--<<
>>Player<<
Danke Ihnen! Bis bald.
>>--<<
>>Ende<<


:: Erklärung [Bias] {"position":"2150,950","size":"100,100"}
>>Character1|Scared<<
So habe ich das nicht gemeint. Aber unsere Leserinnen und Leser finden es interessant, wenn eine so attraktive Frau wie Sie sich mit einer so spannenden Idee selbstständig macht.
>>--<<
>>Bias|Microaggression<<

[[Es geht hier nicht um meine Attraktivität, sondern um meine Idee. Sie reduzieren mich auf mein Aussehen, das mache ich nicht mit.->Kein Artikel b]]
[[Es ist mir doch lieber, wenn Sie keinen Artikel schreiben.->Kein Artikel]]

[[Schade, dass mein Aussehen so wichtig ist. Aber das ist wohl leider die Realität. Wann wird der Artikel denn erscheinen?->Vorfreude Artikel]]


:: Ermutigung [Bias] {"position":"1625,525","size":"100,100"}
>>Character1|Smiling<<
Sehr ermutigend für andere Frauen. Und Sie haben ja auch wirklich Glück, dass Sie genau die richtige Nische gefunden haben, in der Sie gründen können.

>>--<<
>>Bias|PerformanceAttributionBias<<

[[Ja, absolut, Glück gehört dazu.->Glück]]

[[Eher weniger Glück, mehr harte Arbeit und Planung.->Harte Arbeit]]

[[Glück? Meinen Sie, das war nur Glück?->Rückfrage Glück]]


:: Fokus Geschäftsidee [Bias] {"position":"2000,250","size":"100,100"}
>>Character1|Dissatisfied<<
Da kann ich leider nichts versprechen. Ich kann zwar beim Schreiben darauf achten, aber am Ende entscheidet die Redaktionsleitung, wie die Story erscheint.
>>--<<
>>Character1|Scared<<
Soll ich etwa nicht erwähnen, dass Sie eine Frau sind?
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Mir ist wichtig, dass es um meine Geschäftsidee geht, nicht um mein Geschlecht.->Betonung]]

[[Meine Gründung soll wegen der Idee besonders sein, nicht wegen meines Geschlechts.->Sensationalisierung]]

[[Denken Sie, meine Geschäftsidee wäre weniger interessant, wenn ich ein Mann wäre? Warum ist mein Geschlecht so wichtig?->Was wenn Mann]]


:: Fokus Unternehmen {"position":"1600,250","size":"100,100"}
>>Character1|Smiling<<
Es ist ja schon eher selten, dass Frauen gründen. Das könnte anderen Mut machen! Ich finde, das sollte wir erwähnen.

[[Mir ist es wichtig, dass meine Idee im Vordergrund steht. Das sendet auch eine starke Botschaft.->Sensationalisierung]]

[[Wir können gerne erwähnen, dass Frauen wie ich gründen, aber den Fokus auf die Idee legen.->Frauen gründen]]

[[Denken Sie, meine Idee wäre weniger relevant, wenn ich ein Mann wäre? Warum spielt mein Geschlecht so eine große Rolle?->Was wenn Mann]]


:: Fokus: Geschäft [Bias] {"position":"2000,875","size":"100,100"}
>>Character1|Laughing<<
Ach, nutzen Sie es doch aus und zeigen Sie ihren weiblichen Charme. So könnten Sie viel mehr Aufmerksamkeit erhalten!
>>--<<
>>Bias|Microaggression<<

[[Mir geht's um meine Firma und was ich erreicht habe, nicht um mein Geschlecht.->Durchsetzung]]

[[Mir wäre es doch lieber, wenn Sie keinen Artikel schreiben.->Kein Artikel]]

[[Was hat mein Charme mit meiner Unternehmensgründung zu tun? Ich will wegen meiner Idee gesehen werden, nicht wegen meinem Aussehen. Das ist sexistisch!->Erklärung]]


:: Frauen gründen [Bias] {"position":"1225,575","size":"100,100"}
>>Character1|Smiling<<
Aber sehen Sie, Frauen wie Sie sind wirklich etwas Besonderes. Nicht viele Frauen trauen sich in dieser Branche zu gründen. Genau das inspiriert Leute.
>>--<<
>>Character1|Proud<<
Ihre Idee zählt natürlich, aber Ihre Geschichte als Frau, die es geschafft hat, in dieser Männerdomäne Fuß zu fassen, sticht heraus.
>>--<<
>>Bias|BenevolentSexism<<
>>--<<
>>Bias|Tokenism<<

[[Solche Stereotypen müssen wir aufbrechen. Frauen können überall erfolgreich sein, das sollte nicht so besonders sein.->Stereotype aufbrechen]]

[[Ich verstehe, dass solche Geschichten gut ankommen, aber für mich zählt meine Idee. Ein Kompromiss wäre super.->Nachvollziehbar]]


:: Glück {"position":"1650,850","size":"100,100"}
>>Character1|Smiling<<
Ja. Aber natürlich ist es nie nur Glück, sondern Sie haben auch hart gearbeitet.

[[Stimmt. Aber warum betonen Sie eigentlich so oft, dass ich eine Frau bin?->Nachfrage Positiv]]
[[Genau, freut mich, dass Sie das so sehen. Wann kommt der Artikel raus?->Vorfreude Artikel]]
[[Absolut. Und das ist auch ein Empowerment für andere Frauen.->Empowerment]]


:: Harte Arbeit {"position":"1500,800","size":"100,100"}
>>Character1|Smiling<<
Ja, absolut. Sie haben das alles vor allem sich selbst zuzuschreiben.

[[Stimmt. Aber warum betonen Sie eigentlich so oft, dass ich eine Frau bin?->Nachfrage Positiv]]
[[Genau, freut mich, dass Sie das so sehen. Wann kommt der Artikel raus?->Vorfreude Artikel]]
[[Absolut. Und das ist auch ein Empowerment für andere Frauen.->Empowerment]]


:: Innovative Arbeit [Bias] {"position":"1850,1325","size":"100,100"}
>>Character1|Proud<<
Klar, was Sie geschafft haben, ist echt beeindruckend! Sie hatten bestimmt einige, die Ihnen geholfen haben, oder?
>>--<<
>>Character1|Smiling<<
Vielleicht könnten wir im Artikel erzählen, wie Sie es geschafft haben, die richtigen Leute an Bord zu holen?
>>--<<
>>Bias|PerformanceAttributionBias<<

[[Ich hatte viel moralische Unterstützung und Beratung, aber die Idee habe ich allein umgesetzt.->Umsetzung]]

[[Ich habe ein super Team, aber es war meine Vision und Führung, die uns hierhergebracht hat. Das sollte der Artikel zeigen.->Umsetzung]]

[[Ja, sehr gerne. Wann wird der Artikel denn erscheinen?->Vorfreude Artikel]]


:: Journalistin {"position":"1100,50","size":"100,100"}
>>Character1|Laughing<<
Hey, das war ein richtig guter Pitch! Ich bin von der Presse und würde gern über Ihre Geschäftsidee schreiben.
>>--<<
>>Player<<
Danke, das klingt super! Haben Sie schon eine konkrete Frage für den Artikel?

[[Unternehmensidee]]


:: Kein Artikel {"position":"2025,1325","size":"100,100"}
>>Character1|Scared<<
Oh, warum denn nicht?

[[Ich will einfach nicht.->Keine Gründe]]

[[Ich habe etwas Bedenken, dass der Artikel anders rüberkommt, als mir lieb wäre. Mir ist wichtig, dass mein Unternehmen im Vordergrund steht, und ich befürchte, das könnte nicht der Fall sein. ->Kein Artikel Neutral Gründe]]


:: Kein Artikel Negativ b {"position":"2100,2500","size":"100,100"}
>>Info<<
Du verlässt den Raum.
>>--<<
>>Ende<<


:: Kein Artikel Neutral Gründe {"position":"1625,2500","size":"100,100"}
>>Character1|Smiling<<
Ach so. Ich verstehe, vielen Dank, für das Gespräch. Dann verbleiben wir einfach so. Ich wünsche Ihnen noch einen schönen Tag. Auf Wiedersehen.

>>--<<
>>Ende<<


:: Kein Artikel Neutral-Negativ {"position":"1800,2500","size":"100,100"}
>>Character1|Dissatisfied<<
Nun gut. Auf Wiedersehen.
>>--<<
>>Ende<<


:: Kein Artikel b {"position":"2175,1175","size":"100,100"}
>>Character1|Scared<<
Sind Sie sich sicher, dass Sie auf einen Artikel verzichten möchten?

[[Ja, wenn der Fokus nicht auf meinem Unternehmen liegt, verzichte ich lieber.->Kein Artikel b II]]

[[Ja, ich bin mir meiner Sache sicher.->Kein Artikel b II]]

[[Vielleicht könnten wir den Schwerpunkt auf Empowerment legen? ->Empowerment]]


:: Kein Artikel b II {"position":"2200,1900","size":"100,100"}
>>Character1|Dissatisfied<<
Ach, wie schade! Und ich dachte, Ihre Geschichte könnte interessant sein. Aber wenn Sie sich nicht für die Aufmerksamkeit interessieren, dann ist das eben so.

[[Es scheint, dass wir hier nicht zusammenkommen. Ich denke, wir sollten das Gespräch beenden. Auf Wiedersehen. ->Kein Artikel Negativ b]]

[[Wenn Sie betonen möchten, dass ich als Frau gründe, dann bitte auch auf die Hürden und Diskriminierung eingehen, mit denen Gründerinnen zu kämpfen haben. Dann wäre ich einverstanden. ->Strukturelle Gründe]]


:: Keine Gründe {"position":"2150,1525","size":"100,100"}
>>Character1|Defeated<<
Ach, wie schade! Und ich dachte, Ihre Geschichte könnte interessant sein. Aber wenn Sie sich nicht für die Aufmerksamkeit interessieren, dann ist das eben so.

[[Wenn Sie betonen möchten, dass ich als Frau gründe, dann bitte auch auf die Hürden und Diskriminierung eingehen, mit denen Gründerinnen zu kämpfen haben. Dann wäre ich einverstanden. ->Strukturelle Gründe]]

[[Ich habe meine Entscheidung getroffen. Auf Wiedersehen.->Kein Artikel Neutral-Negativ]]

[[Naja. Natürlich wäre es mir schon lieber, wenn Sie etwas schreiben.->Bedenken äußern]]


:: Klärung {"position":"850,2275","size":"100,100"}
>>Character1|Critical<<
Verstanden, Sie können das gerne nochmal anschauen. Ich schicke Ihnen den Artikel, sobald er fertig ist.

[[Das klingt nach einem guten Plan. Ich freue mich darauf, Ihren Artikel zu lesen.->Artikel Ende]]
[[Das beruhigt mir sehr, dass ich den Artikel vorher lesen kann, Danke.->Artikel Ende]]


:: Konfrontativ {"position":"1825,1950","size":"100,100"}
>>Character1|Scared<<
Ach, tue ich das?
>>--<<
>>Character1|Critical<<
Ich meine es aber nur gut mit Ihnen. Schließlich bin ich diejenige, die weiß, was unsere Zielgruppe lesen möchte.

[[Ich glaube, wir finden keinen gemeinsamen Nenner. Lassen Sie den Artikel bitte weg.->Kein Artikel b II]]

[[Nun gut, aber legen Sie den Fokus bitte auf meine Geschäftsidee und meine Leistung.->Bedenken äußern]]

[[Ach, ist das frustrierend. Naja, wann wird der Artikel erscheinen?->Vorfreude Artikel]]


:: Maßstab {"position":"1600,1100","size":"100,100"}
>>Character1|Critical<<
Diese Maßstäbe gibt es halt. Wäre doch spannend zu zeigen, wie Sie als Frau dagegen ankämpfen, oder?

[[Ja, stimmt auch. Okay. Wann wird der Artikel denn erscheinen?->Vorfreude Artikel]]

[[Wenn wir das ständig erwähnen, verstärken wir es nur. Warum nicht lieber über die Innovationen meines Unternehmens sprechen?->Innovative Arbeit]]

[[Wäre es nicht an der Zeit, diese Maßstäbe zu hinterfragen, statt sie einfach zu akzeptieren?->Maßstäbe hinterfragen]]


:: Maßstäbe hinterfragen [Bias] {"position":"1675,1425","size":"100,100"}
>>Character1|Smiling<<
Es ist schade, dass solche Maßstäbe existieren, aber sie prägen die Realität vieler Frauen. Wie Sie dagegen ankämpfen, könnte unsere Leserinnen inspirieren.
>>--<<
>>Bias|BenevolentSexism<<

[[Okay, ja, stimmt. Wann wird der Artikel erscheinen?->Vorfreude Artikel]]

[[Mir ist wichtig, dass der Fokus nicht auf die Schwierigkeiten gelegt werden sollte.->Umsetzung]]

[[Ich hab das Gefühl, Sie verstehen mich nicht. Lassen Sie bitte den Artikel weg.->Kein Artikel b II]]


:: Mehr Sichtbarkeit für Gründerinnen [Bias] {"position":"2400,250","size":"100,100"}
>>Character1|Laughing<<
Aber es ist toll, dass Sie als Frau gründen. Das sollten wir prominent platzieren. Sonst befürchte ich, dass die Redaktion das nicht druckt.

>>--<<
>>Bias|Tokenism<<

[[Mir ist wichtig, dass meine Geschäftsidee und meine Leistung im Vordergrund stehen.->Betonung]]

[[Meine Geschäftsidee sollte im Vordergrund stehen, das ist doch auch eine starke Botschaft.->Sensationalisierung]]

[[Wenn ich ein Mann wäre, würden Sie mein Geschlecht nicht so betonen.->Was wenn Mann]]


:: Nachfrage Positiv {"position":"650,1350","size":"100,100"}
>>Character1|Smiling<<
Gründerinnen-Geschichten sind oft inspirierend, weil sie Stereotypen aufbrechen und Frauen in weniger besetzten Bereichen zeigen.
>>--<<
>>Character1|Smiling<<
Das kann Leserinnen motivieren, die nach Vorbildern suchen. Es geht um Geschichten, die Menschen ermutigen und motivieren, Geschlechterbarrieren zu überwinden.
>>--<<
>>Bias|Tokenism<<


[[ Okay. Ich freue mich schon, den Artikel zu lesen. Wann wird er denn erscheinen?->Vorfreude Artikel]]

[[Klingt gut, aber mir wäre es wichtig, dass es mehr um Empowerment als Sensationalisierung geht.->Empowerment]]

[[Ich denke, ein Artikel ist doch nicht nötig.->Kein Artikel]]


:: Nachvollziehbar {"position":"1800,875","size":"100,100"}
>>Character1|Critical<<
Mal sehen, ich versuche einen Mittelweg zu finden. Aber seien Sie nicht überrascht, wenn das Geschlecht trotzdem im Fokus steht.

[[Es ist mir wichtig, dass mein Geschlecht nicht im Mittelpunkt steht. Meine Gründung und Leistung sollen für sich sprechen.->Durchsetzung]]

[[Warum ist es spannender, wenn das Geschlecht betont wird? Können Sie das erklären?->Nachfrage Positiv]]

[[Wenn es nur ums Geschlecht geht, können wir es lassen.->Kein Artikel]]


:: Positiv {"position":"775,2100","size":"100,100"}
>>Character1|Smiling<<
Aber klar, das mache ich. Und wenn Sie noch Infos oder Fotos haben, die wir einfügen sollen, sagen Sie einfach Bescheid.

[[Danke! Ich werde Ihnen alles zukommen lassen.->Ende Positiv]]
[[Ich überlege noch, ob ich etwas hinzufügen möchte.->Überlegen]]


:: Rückfrage Glück {"position":"1350,800","size":"100,100"}
>>Character1|Smiling<<
Oh, Entschuldigen Sie. Ich wollte Ihren Anteil nicht schmälern.

[[Na gut. Aber warum ist Ihnen das so wichtig, dass ich eine Frau bin?->Nachfrage Positiv]]
[[Schon gut. Wann erscheint der Artikel?->Vorfreude Artikel]]
[[Das hoffe ich. Es ist auch wichtig für andere Frauen.->Empowerment]]


:: Sensationalisierung [Bias] {"position":"1775,425","size":"100,100"}
>>Character1|Scared<<
Die Tatsache, dass Sie eine Frau sind, macht Ihre Geschichte doch viel interessanter. Die Menschen lieben solche Geschichten!

>>--<<
>>Bias|Tokenism<<

[[Okay, dann soll es wohl so sein.->Frauen gründen]]
[[Verstehe. Aber mir geht's hauptsächlich um meine Idee. Ein Kompromiss wäre super.->Nachvollziehbar]]
[[Ich mag es nicht, wenn der Fokus auf mir als Frau liegt, statt auf meinem Unternehmen.->Fokus: Geschäft]]


:: Stereotype aufbrechen [Bias] {"position":"725,825","size":"100,100"}
>>Character1|Smiling<<
Genau, es ist noch selten, dass Frauen in der Branche Erfolg haben. Ihre Geschichte könnte andere inspirieren. Die Idee ist super, aber Ihre Reise als Frau macht den Unterschied.
>>--<<
>>Bias|Tokenism<<

[[Mir ist wichtig, dass der Fokus nicht auf meinem Geschlecht liegt. Meine Gründung soll für sich stehen.->Durchsetzung]]

[[Wenn wir Frauen als "besonders" hervorheben, machen wir die Normalisierung schwieriger.->behindert Normalisierung]]

[[Mir wäre es doch lieber, wenn Sie keinen Artikel schreiben.->Kein Artikel]]


:: Strukturelle Gründe {"position":"1950,2225","size":"100,100"}
>>Character1|Scared<<
Ob wir einen Artikel über Hürden und Diskriminierung schreiben, muss ich abklären. Ich gebe Ihnen dann nochmal Bescheid.

[[Okay. Es sollte aber nicht so wirken, als wären das nur individuelle Probleme.->Ansonsten kein Artikel]]

[[Das wäre toll. Sollte es nicht möglich sein, möchte ich lieber, dass kein Artikel geschrieben wird.->Ansonsten kein Artikel]]

[[Alle klar. Dann hoffe ich mal, dass Sie das hinbekommen.->Bedenken äußern]]


:: Subtil {"position":"1475,2150","size":"100,100"}
>>Character1|Critical<<
Klar, ich verstehe. Sie möchten, dass der Artikel sich auf Ihre Geschäftsidee konzentriert. Aber es ist auch wichtig zu zeigen, dass Frauen oft größere Hürden haben.

[[Ja, wenn Sie auf die Hürden und die Diskriminierung eingehen, wäre das gut.->Strukturelle Gründe]]

[[Nun gut, stimmt auch. Wann wird der Artikel denn erscheinen?->Vorfreude Artikel]]

[[Ich möchte nicht, dass es um Hürden geht. Deswegen möchte ich lieber nicht, dass Sie einen Artikel schreiben.->Kein Artikel Neutral Gründe]]


:: Umsetzung [Bias] {"position":"1650,1725","size":"100,100"}
>>Character1|Scared<<
Das wundert mich. Viele Frauen finden es wichtig, über die Schwierigkeiten zu sprechen.
>>--<<
>>Bias|ConfirmationBias<<

[[Vielleicht liegt das daran, dass Frauen eher nach Hürden gefragt werden.->Subtil]]

[[Sie schieben das Gespräch ja auch in die Richtung "Schwierigkeiten".->Konfrontativ]]

[[Ja, aber Schwierigkeiten sind nur ein Aspekt. Wann wird der Artikel erscheinen?->Vorfreude Artikel]]


:: Unternehmensidee {"position":"1300,50","size":"100,100"}
>>Character1|Smiling<<
Ja. Wollten Sie schon immer Ihr eigenes Unternehmen haben?

[[Ja, ich hatte schon als Kind den Traum, meine eigene Chefin zu sein.->Unternehmerin]]

[[Nein, da bin ich erst in den letzten Jahren drauf gekommen.->Unternehmerin]]


:: Unternehmerin {"position":"2000,50","size":"100,100"}
>>Character1|Laughing<<
Spannend! Eine Frau, die ein Unternehmen gründet – das wird sicher viele Leute interessieren.
>>--<<
>>Bias|Tokenism<<

[[Ja, das ist ja auch ermutigend für andere Frauen.->Ermutigung]]

[[Mir ist es wichtig, dass meine Geschäftsidee in dem Artikel betont wird. Ist das machbar?->Fokus Geschäftsidee]]

[[Könnten wir mein Geschlecht im Artikel weniger betonen? Ich möchte für meine Idee wahrgenommen werden.->Fokus Unternehmen]]

[[Es ist toll, dass Gründerinnen mehr gesehen werden, aber meine Idee soll im Vordergrund stehen. Können wir über meine Geschäftsidee sprechen?->Mehr Sichtbarkeit für Gründerinnen]]


:: Verlinken {"position":"675,2375","size":"100,100"}
>>Character1|Smiling<<
Ja, das können wir gerne machen. Schicken Sie mir einfach den Link.

[[Perfekt, vielen Dank!->Artikel Ende]]


:: Verzicht {"position":"2325,875","size":"100,100"}



:: Vorfreude Artikel {"position":"750,1725","size":"100,100"}
>>Character1|Laughing<<
Wir planen, den Artikel in der nächsten Ausgabe zu bringen. Das dürfte so in zwei Wochen sein. Ich gebe Ihnen gerne Bescheid, sobald das genaue Datum feststeht.

[[Perfekt. Könnten Sie mir einen Link schicken, wenn der Artikel online ist? Dann teile ich ihn gerne auf unseren Social-Media-Kanälen.->Positiv]]

[[Zwei Wochen? Wäre es möglich, das etwas zu beschleunigen?->Beschleunigen]]

[[Das klingt gut. Und ich vertraue darauf, dass der Artikel meine Geschäftsidee und nicht nur meine Rolle als Frau im Fokus hat.->Bedenken äußern]]

[[Prima. Dann freue ich mich auf den Artikel.->Ende Positiv]]


:: Was wenn Mann {"position":"2025,575","size":"100,100"}
>>Character1|Critical<<
Es ist selten, dass wir über Frauen in der Branche berichten. Ihre Geschichte wäre eine besondere Perspektive.

[[Ich verstehe. Aber können wir uns bitte darauf konzentrieren, was meine Idee einzigartig macht.->Nachvollziehbar]]

[[Ich finde es wichtig, dass mein Geschlecht nicht die Hauptrolle im Artikel spielt. Der Erfolg meines Unternehmens basiert auf der Geschäftsidee und der Umsetzung.->Fokus: Geschäft]]


:: behindert Normalisierung {"position":"600,1000","size":"100,100"}
>>Character1|Critical<<
Wenn wir nicht zeigen, wie schwer es als Frau in einer Männerdomäne ist, ignorieren wir Ihre Hürden. Das wäre doch falsch.

[[Das stimmt auch. Aber warum wollen alle immer Geschichten über Frauen? ->Nachfrage Positiv]]

[[Das sehe ich anders. Meinen Sie wirklich, es ist der richtige Weg, ständig zu betonen, dass ich eine Frau bin?->Ausnahmeerscheinung]]


:: Überlegen {"position":"675,2250","size":"100,100"}
>>Character1|Smiling<<
Klar, lassen Sie sich ruhig Zeit. Schreiben Sie mir einfach, wenn Sie bereit sind.

[[Perfekt, vielen Dank!->Artikel Ende]]

[[Perfekt. Wir haben kürzlich noch ein kurzes Pitchvideo gedreht - könnten wir das verlinken?->Verlinken]]
```

---

### Vermieter

```twee
:: StoryTitle
Novel_Buero


:: StoryData
{
  "ifid": "E72DE4D6-B3AC-4977-99C4-6CB5D7CFCF98",
  "format": "Harlowe",
  "format-version": "3.3.9",
  "start": "Anfang",
  "tag-colors": {
    "Alter": "red",
    "Variable": "purple",
    "Bias": "yellow"
  },
  "zoom": 0.3
}


:: Ablehnend [Bias] {"position":"3075,850","size":"100,100"}
>>Character1|Laughing<<
Gutes Aussehen und Sachverstand, Sie haben ja bei der Verteilung der Kompetenzen richtig Glück gehabt!
>>--<<
>>Bias|PerformanceAttributionBias<<

[[Soll das etwa ein Kompliment sein? Da fällt mir nichts mehr ein! Konzentrieren wir uns doch auf den Mietprozess, ich habe auch nicht so viel Zeit.->Ärgern]]

[[Wie geht's jetzt weiter mit dem Mietprozess? Brauchen Sie noch weitere Informationen?->Umlenken]]

[[Das ist schon sexistisch. Fokussieren wir uns doch auf den Mietprozess, ich habe nicht viel Zeit.->Sexismus]]


:: Ageism Alt {"position":"1875,1900","size":"100,100"}
>>Character1|Scared<<
Entschuldigen Sie bitte. So war das natürlich nicht gemeint. Ich denke nicht, dass Sie zu alt zum Gründen sind.


[[Ich schätze Ihre Entschuldigung. Ich fände es gut, wenn wir uns darauf konzentrieren, wie wir den Mietprozess vorantreiben können.->Mietprozess]]

[[Wie war es denn gemeint?->Ageism Nachfrage Alt]]


:: Ageism Jung {"position":"1675,1900","size":"100,100"}
>>Character1|Scared<<
Entschuldigen Sie bitte. So war das natürlich nicht gemeint. Ich denke natürlich nicht, dass Sie zu jung zum Gründen sind.

[[Ich schätze Ihre Entschuldigung. Konzentrieren wir uns darauf, wie wir den Mietprozess vorantreiben können.->Mietprozess]]

[[Wie war es denn gemeint?->Ageism Nachfrage Jung]]


:: Ageism Nachfrage {"position":"1825,2150","size":"100,100"}
>>Character1|Critical<<
Gewerbemietverträge haben bei mir eine Laufzeit von mindestens 5 Jahren. Da muss ich einfach sichergehen, dass Sie das mit der Gründung ernst nehmen. 

[[Ageism Nachfrage II]]


:: Ageism Nachfrage Alt [Alter Bias] {"position":"1925,2050","size":"100,100"}
>>Character1|Critical<<
Gewerbemietverträge haben bei mir eine Laufzeit von mindestens 5 Jahren. Da muss ich einfach sichergehen, dass Sie das mit der Gründung ernst nehmen und nicht nur als Hobby betrachten. 
>>--<<
>>Bias|AgeAndGenerationsBiases<<

[[Ageism Nachfrage II]]


:: Ageism Nachfrage II {"position":"1825,2300","size":"100,100"}
>>Character1|Dissatisfied<<
Ich will Ihnen ja nur helfen, aber wenn Sie denken, dass Sie keine Hilfe benötigen, soll es mir recht sein.

[[Das verstehe ich und hoffe deshalb, dass der Mietprozess reibungslos ablaufen wird.->Fokus: Positiv]]

[[Ich verstehe Ihre Intention, aber ich möchte mich auf den Mietprozess konzentrieren.->Fokus: Neutral]]

[[Ja, aber ich brauche von Ihnen keine Hilfe. Konzentrieren wir uns doch auf den Mietprozess?->Fokus: Negativ]]


:: Ageism Nachfrage Jung [Alter Bias] {"position":"1650,2050","size":"100,100"}
>>Character1|Critical<<
Gewerbemietverträge haben bei mir eine Laufzeit von mindestens 5 Jahren. Da muss ich einfach sichergehen, dass Sie das mit der Gründung ernst nehmen und nicht bei der ersten Schwierigkeit abspringen. 
>>--<<
>>Bias|AgeAndGenerationsBiases<<
[[Ageism Nachfrage II]]


:: Alter [Alter Bias] {"position":"1775,1500","size":"100,100"}
>>Character1|Laughing<<
Ach, wissen Sie, jüngere Frauen hüpfen ja eher von einem zum nächsten Projekt und dann steht vielleicht auch die Familienplanung an. 
>>--<<
>>Bias|AgeAndGenerationsBiases<<

[[Alter II]]


:: Alter II [Alter Bias] {"position":"1775,1675","size":"100,100"}
>>Character1|SmilingBig<<
Bei älteren Frauen habe ich häufiger das Gefühl, dass sie ein Hobby brauchen und dann die Lust daran verlieren. Da habe ich mich gefragt, wie es bei Ihnen aussieht?
>>--<<
>>Bias|AgeAndGenerationsBiases<<

[[Ich habe meine Finanzen durchgerechnet und kann die Miete langfristig tragen. Das sollte wichtiger sein als mein Alter. Wenn Sie Unterlagen dazu brauchen, gebe ich die gerne weiter.->Vorbereitung klarstellen]]

[[Denken Sie, ich bin zu jung, um ein Unternehmen zu führen?->Ageism Jung]]

[[Denken Sie, ich bin zu alt, um ein Unternehmen zu führen?->Ageism Alt]]


:: Anfang {"position":"1900,250","size":"100,100"}
>>Info<<
Du hast heute einen Termin für die Besichtigung von Büroräumen.
Dort angekommen, wirst du von dem Vermieter angesprochen.


[[Weiter]]


:: Anforderungen {"position":"2325,2075","size":"100,100"}
>>Character1|Scared<<
Darüber können wir uns dann in Ruhe unterhalten.

[[Neuer Termin]]


:: Aufwand {"position":"2075,1675","size":"100,100"}
>>Character1|Dissatisfied<<
Es scheint mir oft, dass der Aufwand und die Kosten nicht im Verhältnis zur tatsächlichen Nutzung stehen.

[[Ich verstehe, trotzdem ist mir dieser Aspekt der Inklusion wichtig.->Inklusion Termin]]

[[Ich verstehe, was Sie meinen, aber Barrierefreiheit geht über die Nutzung hinaus. Es geht um Gleichberechtigung und Inklusion. Es zeigt, dass wir alle respektieren, egal welche Bedürfnisse sie haben.->Inklusion Termin]]


:: Bekanntmachen {"position":"1125,1825","size":"100,100"}
>>Character1|Smiling<<
Netzwerken, das ist der Schlüssel zum Erfolg! Gut, dass Sie daran gedacht haben. Ich schicke Ihnen später seine Kontaktdaten. Sagen Sie ihm gerne, dass ich Sie geschickt habe. 

[[Freund betont]]


:: Bereits informiert {"position":"1075,1575","size":"100,100"}
>>Character1|Smiling<<
Netzwerken, das ist der Schlüssel zum Erfolg! Gut, dass Sie schon Leute kennen. 

[[Freund betont]]


:: Dankbar [Bias] {"position":"1525,2900","size":"100,100"}
>>Character1|Laughing<<
Ach, ich bin mir sicher, dass Sie das mit Ihrer Frauenpower toll machen werden. Ich hoffe nur, dass Sie sich mit so einem Unternehmen nicht doch zu viel Stress zumuten.
>>--<<
>>Bias|BenevolentSexism<<
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Meine Qualifikationen und Fähigkeiten bringen mich voran. Stress? Gehört dazu, aber ich nehme die Herausforderung an.->End: Positiv Selbstbewusst]]

[[„Frauenpower“ ist nett gemeint, aber mir ist wichtiger, dass meine Qualifikationen zählen. Können wir uns auf die Mietdetails konzentrieren?->End Neutral: Doubledown]]

[[Stressmanagement habe ich im Griff. Wie geht’s denn mit der Miete weiter? Gibt es noch Fragen zu meinen Plänen?->End: Positiv Selbstsicher]]


:: Danke [Bias] {"position":"925,1875","size":"100,100"}
>>Character1|Smiling<<
Klar, ich helfe, wo ich kann. Der Freund, von dem ich gerade gesprochen habe, sagt immer, Marktforschung ist superwichtig.
>>--<<
>>Character1|SmilingBig<<
Sie haben ja schon recherchiert und hoffentlich die passenden Methoden genutzt? Das macht echt den Unterschied.
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ja, die Marktforschung war wichtig. Ich hab viel analysiert, damit mein Unternehmen genau das trifft, was der Markt braucht. Ich bin mir sicher, das passt.->Selbstbewusst]]

[[Danke für den Hinweis zur Marktforschung. Ich hab alles gegeben, um den Markt zu verstehen. Wenn Sie Input für diesen Standort haben, freue ich mich darüber.->Dankbar]]

[[Ja, Marktforschung ist wichtig für's Geschäft. Ich hab gründlich analysiert und bin sicher, meine Strategie steht auf festen Daten.->Sachlich]]

[[Marktforschung war, wie gesagt, ein zentraler Teil meiner Vorbereitung. Ich weiß, was bei einer Firmengründung wichtig ist.->Frustriert]]


:: Diplomatisch {"position":"3000,1650","size":"100,100"}
>>Character1|Smiling<<
Natürlich, da fällt mir etwas ein. Ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen.

[[Freund betont]]


:: Eigenverantwortlich {"position":"2000,1325","size":"100,100"}
>>Character1|Smiling<<
Stimmt, gut, dass Sie so handeln! Aber Frauen haben manchmal zusätzliche Herausforderungen in der Geschäftswelt. 

[[Freund Gründungsliteratur]]


:: End Neutral: Doubledown {"position":"1950,3475","size":"100,100"}
>>Character1|NeutralRelaxed<<
Ach, so war das doch nicht gemeint, aber schicken Sie mir einfach die Selbstauskunft, und ich setze Sie auf die Liste der guten Bewerber*innen. Ich melde mich in ein paar Tagen, ob es klappt.

[[Die schicke ich Ihnen so schnell wie möglich zu. Vielen Dank und noch einen schönen Tag.->End: Positiv-Neutral]]

[[Danke für die Klarstellung. Auch unabsichtlich können solche Aussagen geschlechtsspezifisch wirken. Mir ist eine faire Kommunikation wichtig. Die Selbstauskunft schicke ich Ihnen gleich zu. Danke und einen schönen Tag.->End: Positiv-Neutral II]]


:: End: Negativ [Bias] {"position":"2525,4200","size":"100,100"}
>>Character1|Critical<<
Aha. Ich weiß sowieso nicht, ob Sie die geeignete Mieterin sind, wenn Sie so emotional reagieren.
>>--<<
>>Character1|Neutral<<
Es gibt noch andere, die sich beworben haben, denen ich die Räumlichkeiten vermieten möchte. Ich wünsche Ihnen noch einen schönen Tag.
>>--<<
>>Bias|TightropeBias<<
>>--<<
>>End<<


:: End: Neutral {"position":"1625,4200","size":"100,100"}
>>Character1|Neutral<<
Wenn Sie das sagen. Also, wenn Sie mir eine Selbstauskunft zuschicken, setze ich Sie auf die Liste der positiven Bewerber*innen. Ich melde mich in ein paar Tagen, ob es klappt.
>>--<<
>>Player<<
Die schicke ich Ihnen so schnell wie möglich zu. Vielen Dank und noch einen schönen Tag.

[[End: Positiv-Neutral]]


:: End: Positiv Selbstbewusst [Bias] {"position":"1775,3475","size":"100,100"}
>>Character1|Laughing<<
Schön, mal eine selbstbewusste Frau zu sehen! Ich bräuchte von Ihnen noch eine Selbstauskunft. 
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[End: Positiv Selbstbewusst II]]


:: End: Positiv Selbstbewusst II {"position":"1725,3700","size":"100,100"}
>>Character1|Smiling<<
Es gibt noch andere, die sich beworben haben, aber es würde mich freuen, wenn Sie die Räumlichkeiten nehmen möchten.

[[Ich schätze Ihre Anerkennung meines Selbstbewusstseins, aber ich lege Wert darauf, dass geschäftlich professionell und geschlechterneutral kommuniziert wird. Der Kommentar "Schön, mal eine selbstbewusste Frau zu sehen!" klingt nach Pauschalisierung.->End: Neutral]]

[[Die schicke ich Ihnen so schnell wie möglich zu. Vielen Dank und noch einen schönen Tag.->End: Positiv-Neutral]]


:: End: Positiv Selbstsicher [Bias] {"position":"1600,3475","size":"100,100"}
>>Character1|Laughing<<
Schön, mal eine selbstsichere Frau zu sehen! Ich habe erstmal keine weiteren Fragen zu Ihren Unternehmensplänen. Ich bräuchte von Ihnen noch eine Selbstauskunft. 
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[End: Positiv Selbstsicher II]]


:: End: Positiv Selbstsicher II {"position":"1500,3675","size":"100,100"}
>>Character1|Smiling<<
Es gibt noch andere, die sich beworben haben, aber es würde mich freuen, wenn Sie die Räumlichkeiten nehmen möchten.

[[Ich schätze Ihre Anerkennung meines Selbstbewusstseins, aber ich lege Wert darauf, dass geschäftlich professionell und geschlechterneutral kommuniziert wird. Der Kommentar "Schön, mal eine selbstsichere Frau zu sehen!" klingt nach Pauschalisierung.->End: Neutral]]

[[Die schicke ich Ihnen so schnell wie möglich zu. Vielen Dank und noch einen schönen Tag.->End: Positiv-Neutral]]


:: End: Positiv-Neutral {"position":"1900,4175","size":"100,100"}
>>Character1|Smiling<<
Alles klar, Ihnen auch noch einen schönen Tag. Auf Wiedersehen.
>>--<<
>>End<<


:: End: Positiv-Neutral II {"position":"2100,4175","size":"100,100"}
>>Character1|Smiling<<
Alles klar, Ihnen auch noch einen schönen Tag. Auf Wiedersehen.
>>--<<
>>End<<


:: Erwartung [Bias] {"position":"2025,1150","size":"100,100"}
>>Character1|Rejecting<<
Oh, das war vielleicht etwas ungeschickt ausgedrückt. Ich treffe oft auf Mietinteressent*innen, die nicht gut vorbereitet sind.
>>--<<
>>Character1|Smiling<<
Es fällt mir aber eigentlich auch immer wieder auf, dass Frauen sich detaillierter mit den Anforderungen auseinandersetzen.
>>--<<
>>Bias|GenderSpecificStereotypes<<


[[Ich denke, eine gute Vorbereitung ist entscheidend, unabhängig vom Geschlecht. Alle, die gründen, sollten sich um Details kümmern. Vielen Dank für das Vertrauen in meine Fähigkeiten.->Vorbereitung]]

[[Danke für das Kompliment. Ich schätze die positive Einschätzung. Ich bin fest entschlossen, die Flächen gut zu nutzen und mein Unternehmen erfolgreich zu machen.->Kompliment]]

[[Wie geht's denn weiter? Gibt's noch Infos, die Sie brauchen, um mit dem Mietprozess voranzukommen?->Umlenken]]


:: Faktoren [Alter Bias] {"position":"1775,1175","size":"100,100"}
>>Character1|Smiling<<
Das freut mich zu hören, aber wir möchten sicherstellen, dass unsere Mietverhältnisse langfristig bestehen können. Wie lange möchten Sie Ihr Unternehmen denn überhaupt weiterführen?
>>--<<
>>Bias|AgeAndGenerationsBiases<<


[[Ich plane, mein Unternehmen langfristig aufzubauen. Ich habe eine klare Strategie und sehe viel Potenzial für die Zukunft.->Alter]]

[[Könnten Sie genauer sagen, welche Faktoren Sie meinen? Ich möchte, dass wir alle wichtigen Punkte besprechen können.->Alter]]


:: Fokus {"position":"2425,1700","size":"100,100"}
>>Character1|Critical<<
Ich will Ihnen ja nur helfen, aber wenn Sie denken, dass Sie keine Hilfe benötigen, soll es mir recht sein.

[[Das verstehe ich und hoffe deshalb, dass der Mietprozess reibungslos ablaufen wird.->Fokus: Positiv]]

[[Ich verstehe Ihre Intention, aber ich möchte mich gerne auf den Mietprozess konzentrieren.->Fokus: Neutral]]

[[Ja, aber ich brauche von Ihnen keine Hilfe. Können wir uns bitte auf den Mietprozess konzentrieren?->Fokus: Negativ]]


:: Fokus a [Bias] {"position":"2975,1325","size":"100,100"}
>>Character1|Smiling<<
Übrigens hat ein Freund von mir auch gegründet! Da habe ich einiges mitbekommen. Er betont immer wieder, wie wichtig Marktforschung ist.
>>--<<
>>Character1|SmilingBig<<
Haben Sie das richtig gemacht? Es könnte wirklich den Unterschied machen.
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ja, Marktforschung war mir sehr wichtig. Ich habe gründlich analysiert und bin sicher, dass mein Unternehmen auf einem soliden Fundament steht.->Selbstbewusst]]

[[Ich schätze Ihre Betonung der Marktforschung. Ich habe mein Bestes getan, um sicherzustellen, dass ich den Markt gut verstehe. Wenn Sie Aspekte benennen können, die aus Ihrer Sicht für die Wahl dieses Standortes sprechen, freue ich mich über Ihren Input.->Dankbar]]

[[Ich habe mein Bestes getan, um den Markt zu verstehen. Wenn Sie noch Input zum Standort haben, freue ich mich natürlich.->Dankbar]]

[[Ja, Marktforschung ist wichtig. Ich hab gründlich analysiert und verlasse mich auf die Daten.->Sachlich]]

[[Marktforschung war natürlich dabei, wie ich schon gesagt hab. Ich weiß, was zur Gründung gehört.->Frustriert]]


:: Fokus: Negativ {"position":"2100,2500","size":"100,100"}
>>Character1|Dissatisfied<<
Wie Sie meinen. Ein Freund von mir hat neulich übrigens auch gegründet. Der war für Hilfe sehr dankbar. 

[[Fokus: Negativ II]]


:: Fokus: Negativ II [Bias] {"position":"2225,2650","size":"100,100"}
>>Character1|Critical<<
Er betont immer wieder, wie wichtig Marktforschung ist. Sie haben ja schon auf Ihre Marktrecherche hingewiesen und hoffentlich die richtigen Methoden angewandt? Das kann wirklich den Unterschied machen.
>>--<<
>>Bias|BenevolentSexism<<
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ja, Marktforschung war mir sehr wichtig. Ich habe gründlich analysiert und bin sicher, auf einem soliden Fundament steht.->Selbstbewusst]]

[[Marktforschung ist wichtig, klar. Ich hab gründlich analysiert und verlasse mich auf die Daten.->Sachlich]]

[[Marktforschung war natürlich dabei, wie ich schon gesagt hab. Ich weiß, was zur Gründung gehört.->Frustriert]]


:: Fokus: Neutral {"position":"1975,2500","size":"100,100"}
>>Character1|Scared<<
Oh, ach so. Das verstehe ich natürlich. Übrigens! Ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen. 

[[Freund betont]]


:: Fokus: Positiv {"position":"1825,2500","size":"100,100"}
>>Character1|Smiling<<
Ja, das wird er sicher. Übrigens, ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen.

[[Freund betont]]


:: Frage [Bias] {"position":"2100,1000","size":"100,100"}
>>Character1|Scared<<
Was für eine Frage haben Sie denn? Sie scheinen sich ja schon richtig viele Gedanken gemacht zu haben!
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Besteht die Möglichkeit, die Flächen nach den Bedürfnissen des Unternehmens anzupassen oder zu erweitern?->Frage II]]

[[Überrascht Sie das?->Erwartung]]


:: Frage II [Bias] {"position":"2200,1150","size":"100,100"}
>>Character1|Smiling<<
Ja, das ist kein Problem. Die Vertragsgestaltung ist dann etwas komplexer. Vielleicht mögen Sie zur Abstimmung dann noch jemanden mitbringen, zum Beispiel Ihren Mann?
>>--<<
>>Bias|GenderSpecificStereotypes<<
>>--<<
>>Bias|Heteronormativity<<

[[Schön zu hören, dass das kein Problem darstellt. Für meine Kundschaft ist Barrierefreiheit nämlich ein wichtiger Punkt.->Ignorieren]]

[[Wieso sollte ich meinen Mann mitbringen?->Wieso Mann]]

[[Vielen Dank für das Angebot. Für geschäftliche Entscheidungen bin ich eigenverantwortlich.->Eigenverantwortlich]]


:: Freund Gründungsliteratur {"position":"900,1375","size":"100,100"}
>>Character1|Smiling<<
Ein Freund von mir hat neulich auch gegründet, da habe ich einiges mitbekommen. Er erzählte mir zum Beispiel, dass es Gründungsliteratur und -beratung extra für Frauen gibt.

[[Danke für den Tipp. Ich finde es großartig, dass es spezielle Ressourcen für Frauen gibt, die den Weg in die Selbstständigkeit erleichtern.->Danke]]

[[Vielleicht könnten Sie uns bekannt machen? Ich bin immer interessiert daran, neue Kontakte zu knüpfen und von den Erfahrungen anderer zu lernen.->Bekanntmachen]]

[[Ich habe mich bereits informiert und bin mit anderen im Austausch. Es ist großartig, dass es solche Angebote für Frauen gibt, die den Einstieg erleichtern.->Bereits informiert]]

[[Das ist mir bewusst. Es ist großartig, dass es solche Ressourcen gibt, um Frauen zu unterstützen. ->Vorbereitung Sicher]]


:: Freund Rat [Bias] {"position":"1200,1350","size":"100,100"}
>>Character1|Smiling<<
Ein Freund von mir hat neulich auch gegründet, da habe ich einiges mitbekommen. Wenn Sie also einen Rat brauchen, lassen Sie es mich wissen.
>>--<<
>>Character1|SmilingBig<<
Meiner Erfahrung nach können gerade Frauen zusätzliche Unterstützung gut gebrauchen.
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Danke für Ihr Angebot. Bei Bedarf werde ich darauf zurückkommen.->Danke]]

[[Ich habe mich bereits informiert und bin mit anderen im Austausch. Es ist großartig, dass es solche Angebote für Frauen gibt, die den Einstieg erleichtern.->Bereits informiert]]

[[Danke, ich weiß, dass Sie es gut meinen, aber so klingt es, als würden Frauen ständig Hilfe brauchen. Ich bin sicher, dass ich es mit meiner Expertise gut schaffe.->Sensibilisierung b]]


:: Freund betont [Bias] {"position":"1700,2650","size":"100,100"}
>>Character1|Laughing<<
Mein Freund betont außerdem immer wieder, wie wichtig Marktforschung ist. Sie haben ja schon auf Ihre Marktrecherche hingewiesen und hoffentlich die richtigen Methoden angewandt? Das kann wirklich den Unterschied machen.
>>--<<
>>Bias|BenevolentSexism<<
>>--<<
>>Bias|UndervaluationFemaleManagedCompany<<

[[Ja, wie gesagt, Marktforschung war zentral in meiner Vorbereitung. Ich habe alles analysiert, um sicherzugehen, dass mein Unternehmen auf einem soliden Fundament steht.->Selbstbewusst]]

[[Danke, dass Sie die Marktforschung betonen. Ich habe mein Bestes getan, um den Markt zu verstehen. Wenn Sie Tipps zum Standort haben, nehme ich die gern an.->Dankbar]]

[[Ja, Marktforschung ist wichtig für den Erfolg. Ich habe gründlich analysiert und bin zuversichtlich, weil ich gute Daten habe.->Sachlich]]

[[Marktforschung war ein wichtiger Teil meiner Vorbereitung, das hatte ich ja gesagt. Ich weiß, was ich tun muss.->Frustriert]]


:: Frustriert {"position":"2300,2900","size":"100,100"}
>>Character1|Smiling<<
Ach so, ja, das hatten Sie erwähnt. Gut, dass Sie sich Sachen besser merken können als ich, aber ich bin ja nicht so multitaskingfähig wie Sie als Frau. 
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Selbstbewusst III]]


:: Gründungsförderung {"position":"1900,700","size":"100,100"}
>>Character1|Smiling<<
Gut, dass Sie gut vorbereitet sind. Mieten Sie zum ersten Mal Büroflächen? Haben Sie alle Details und Kosten berücksichtigt?

[[Ja, ich miete zum ersten Mal, habe aber alles berücksichtigt->Faktoren]]

[[Ich habe schonmal Büroflächen gemietet und weiß, worauf ich achten muss.->Faktoren]]

[[Ich habe noch eine Frage zu den Büroflächen.->Frage]]


:: Ignorieren {"position":"2175,1325","size":"100,100"}
>>Character1|Scared<<
Ach, das ist Ihnen wichtig? Ehrlich gesagt, halte ich den Aufwand oft für übertrieben. Die meisten meiner Mieter*innen brauchen das nicht.

[[Ich möchte sicherstellen, dass Zugänge barrierefrei sind. Das kommt letztlich allen zugute und stärkt auch unsere Gemeinschaft.->Inklusion]]

[[Wieso halten Sie das für übertrieben?->Inklusion Nachfrage]]


:: Inklusion {"position":"2250,1500","size":"100,100"}
>>Character1|Critical<<
Wenn Sie meinen. Da es so wichtig für Sie und Ihr Unternehmen ist, sollten wir uns die notwendigen Maßnahmen genauer ansehen. 

[[Inklusion Termin II]]


:: Inklusion Nachfrage {"position":"2100,1500","size":"100,100"}
>>Character1|Critical<<
Nun, aus meiner Erfahrung haben nur wenige meiner Mieter*innen tatsächlich Bedarf daran. Die meisten Unternehmen, die hier einziehen, haben keine besonderen Anforderungen in dieser Hinsicht. 

[[Aufwand]]


:: Inklusion Termin {"position":"2075,1825","size":"100,100"}
>>Character1|Rejecting<<
Wenn Sie meinen. Da es so wichtig für Sie und Ihr Unternehmen ist, sollten wir uns die notwendigen Maßnahmen genauer ansehen. 


[[Inklusion Termin II]]


:: Inklusion Termin II {"position":"2225,1900","size":"100,100"}
>>Character1|Smiling<<
Lassen Sie uns dafür einen separaten Termin ausmachen. Ich habe nämlich nicht so viel Zeit eingeplant und muss auch bald weiter.

[[Klingt gut! Mir sind barrierefreie Zugänge, breitere Türen und rollstuhlgerechte WCs wichtig. Auch visuelle und taktile Leitsysteme für sehbehinderte Personen wären super.->Anforderungen]]

[[Ja, lassen Sie uns einen neuen Termin ausmachen.->Neuer Termin]]


:: Kompliment [Bias] {"position":"1200,1100","size":"100,100"}
>>Character1|Laughing<<
Das freut mich zu hören. Es ist wirklich großartig zu sehen, dass Sie sich das zutrauen! 
>>--<<
>>Bias|GenderSpecificStereotypes<<
[[Freund Rat]]


:: Mietprozess [Bias] {"position":"1700,2250","size":"100,100"}
>>Character1|Smiling<<
Danke für Ihr Verständnis. Ich bin mir sicher, dass Sie Ihr Unternehmen mit Ihrer Frauenpower toll leiten werden. Ich hoffe nur, dass Sie sich nicht doch zu viel Stress zumuten.
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Meine Qualifikationen und Fähigkeiten werden mich erfolgreich machen. Stress gehört dazu, aber ich nehme die Herausforderungen an.->End: Positiv Selbstbewusst]]

[["Frauenpower" ist gut gemeint, aber ich werde lieber nicht auf mein Geschlecht reduziert. Meine Qualifikationen und mein Engagement zählen. Können wir uns auf die Mietdetails konzentrieren?->End Neutral: Doubledown]]

[[Stressmanagement ist wichtig, und ich habe Strategien dafür. Wie geht's mit dem Mietprozess denn weiter? Haben Sie noch Fragen zu meinen Plänen?->End: Positiv Selbstsicher]]


:: Natürlich [Bias] {"position":"1200,700","size":"100,100"}
>>Character1|SmilingBig<<
Sie sind gut vorbereitet. Es fällt mir immer wieder auf, dass Frauen sich detaillierter mit den Anforderungen auseinandersetzen.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Gründliche Vorbereitung ist wichtig, unabhängig vom Geschlecht. Alle, die gründen, sollten sich um Details kümmern. Danke für das Vertrauen in meine Fähigkeiten.->Vorbereitung]]

[[Danke für das Kompliment! Ich habe klare Pläne für den Raum und für mein Unternehmen.->Kompliment]]

[[Hm, wie sieht es denn mit den nächsten Schritten aus, um den Mietprozess voranzutreiben? Benötigen Sie noch weitere Informationen?->Umlenken]]


:: Netzwerk {"position":"1500,1575","size":"100,100"}
>>Character1|SmilingBig<<
Netzwerken, das ist der Schlüssel zum Erfolg! Gut, dass Sie schon Leute kennen. Ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen. 

[[Freund betont]]


:: Neuer Termin {"position":"2150,2200","size":"100,100"}
>>Character1|Smiling<<
Dann schlage ich nächste Woche Mittwoch 16 Uhr vor?

[[Das passt mir gut.->Termin ok]]

[[Wäre Donnerstag um 16 Uhr auch möglich?->Terminänderung]]


:: Recherche {"position":"3000,700","size":"100,100"}
>>Character1|Critical<<
Ich schätze Ihre Zuversicht. Trotzdem empfehle ich, die langfristige Finanzplanung sorgfältig zu prüfen. Es ist wichtig sicherzustellen, dass Sie die finanzielle Belastung auch über die Mindestmietdauer hinaus tragen können.

[[Das habe ich bereits und es wird keine finanziellen Probleme geben.->Ablehnend]]

[[Ich habe bereits alle Kosten und Details berücksichtigt. Ich weiß, worauf ich achten muss. ->Faktoren]]


:: Sachlich [Bias] {"position":"1100,2900","size":"100,100"}
>>Character1|Laughing<<
Wie schön! Ich bin mir sicher, dass Sie das mit Ihrer Frauenpower toll machen werden. Ich hoffe nur, dass Sie sich mit so einem Unternehmen nicht doch zu viel Stress zumuten.
>>--<<
>>Bias|BenevolentSexism<<
>>--<<
>>Bias|UnconsciousBiasInCommunication<<

[[Meine Qualifikationen und Fähigkeiten werden mich erfolgreich machen. Stress gehört dazu, aber ich nehme die Herausforderungen an.->End: Positiv Selbstbewusst]]

[["Frauenpower" ist gut gemeint, aber ich werde lieber nicht auf mein Geschlecht reduziert. Meine Qualifikationen und mein Engagement zählen. Können wir uns auf die Mietdetails konzentrieren?->End Neutral: Doubledown]]

[[Stressmanagement ist wichtig, und ich habe Strategien dafür. Wie geht's mit dem Mietprozess denn weiter? Haben Sie noch Fragen zu meinen Plänen?->End: Positiv Selbstsicher]]


:: Selbstbewusst [Bias] {"position":"1900,2900","size":"100,100"}
>>Character1|Smiling<<
Ach so, ja, das hatten Sie erwähnt. Gut, dass Sie sich Sachen besser merken können als ich, aber ich bin ja nicht so multitaskingfähig wie Sie als Frau. 
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Selbstbewusst III]]


:: Selbstbewusst III [Bias] {"position":"2075,3150","size":"100,100"}
>>Character1|Laughing<<
Bestimmt haben Sie auch in der Beziehung die Hosen an, oder? 
>>--<<
>>Bias|Microaggression<<

[[Interessanter Vergleich! Aber zurück zur Sache: wie geht’s weiter mit dem Mietprozess? Haben Sie weitere Fragen zu meinen Plänen?->End: Positiv Selbstsicher]]

[[Nun, bei Unternehmensgründungen ist es weniger wichtig, wer die Hosen anhat. Es geht darum, die richtigen Entscheidungen zu treffen.->End: Positiv Selbstbewusst]]

[[Ich halte es lieber professionell. Geschlechterklischees passen nicht in meinen Geschäftsalltag. Fokussieren wir uns auf die Mietdetails.->End Neutral: Doubledown]]

[[Ihr Verhalten ist unprofessionell und sexistisch. Eine Anmietung kommt daher nicht infrage. Bitte vernichten Sie meine Unterlagen. Danke für Ihre Zeit und auf Wiedersehen.->End: Negativ]]


:: Sensibilisieren {"position":"3150,1850","size":"100,100"}
>>Character1|SmilingBig<<
Natürlich, da kann ich Ihnen nur zustimmen. Da fällt mir etwas ein. Ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen.

[[Freund betont]]


:: Sensibilisierung b {"position":"1300,1575","size":"100,100"}
>>Character1|Scared<<
Oh, ach so. Dann ist ja gut. Ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen. 

[[Freund betont]]


:: Sexismus {"position":"2975,1150","size":"100,100"}
>>Character1|Dissatisfied<<
Das war nur ein nett gemeintes Kompliment, aber ich glaube, ich verstehe, worauf Sie hinaus möchten. 

[[Fokus a]]


:: Sicher {"position":"1400,1575","size":"100,100"}
>>Character1|Scared<<
Oh, ach so. Dann ist ja gut. Ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen. 

[[Freund betont]]


:: Termin ok {"position":"2100,2350","size":"100,100"}
>>Character1|Smiling<<
Gut. Übrigens, ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen.

[[Freund betont]]


:: Terminänderung {"position":"2225,2350","size":"100,100"}
>>Character1|Smiling<<
Ja, das passt auch. Übrigens, ein Freund von mir hat auch gegründet! Da habe ich einiges mitbekommen.

[[Freund betont]]


:: Umlenken {"position":"1500,1175","size":"100,100"}
>>Character1|Smiling<<
Es gibt einige Standarddokumente, die wir benötigen, um den Mietprozess in Gang zu setzen. Aber wissen Sie, die Geschäftswelt kann manchmal hart sein, besonders für Frauen. 

[[Umlenken II]]


:: Umlenken II [Bias] {"position":"1500,1400","size":"100,100"}
>>Character1|Scared<<
Sind Sie gar nicht nervös oder unsicher, was Ihre Gründung betrifft?
>>--<<
>>Bias|GenderSpecificStereotypes<<
>>--<<
>>Bias|RiskAversionBias<<

[[Ich bin gut vorbereitet, deshalb fühle ich mich da sehr sicher.->Sicher]]

[[Ich komme damit gut zurecht. Welche Standarddokumente benötigen Sie denn?->Fokus]]

[[Ein bisschen nervös bin ich tatsächlich, aber darüber spreche ich mit anderen, die bereits gegründet haben.->Netzwerk]]


:: Vorbereitung {"position":"950,1100","size":"100,100"}
>>Character1|Scared<<
Stimmt, da haben Sie selbstverständlich recht. Aber Frauen haben manchmal zusätzliche Herausforderungen in der Geschäftswelt. 

[[Freund Gründungsliteratur]]


:: Vorbereitung Sicher {"position":"950,1575","size":"100,100"}
>>Character1|Scared<<
Oh, ach so. Dann ist ja gut.

[[Freund betont]]


:: Vorbereitung klarstellen {"position":"1775,1900","size":"100,100"}
>>Character1|Scared<<
Entschuldigen Sie bitte. So war das natürlich nicht gemeint.

[[Ich schätze Ihre Entschuldigung. Konzentrieren wir uns doch darauf den Mietprozess voranzutreiben.->Mietprozess]]

[[Wie war es denn gemeint? Sie haben Ihre Gedanken bezügliche jüngere und ältere Gründerinnen klar ausgedrückt.->Ageism Nachfrage]]


:: Weiter {"position":"1900,375","size":"100,100"}
>>Character1|Smiling<<
Guten Tag. Dies sind also die zur Verfügung stehenden Räumlichkeiten. Und Sie sind dabei ein Unternehmen zu gründen?

[[Genau, ich bin nun so weit, dass ich mich nach Büroräumen umsehen kann.->Weiter II]]

[[Das Unternehmen besteht schon seit einer Weile. Ich möchte nun passendere Büroräume finden.->Weiter II]]


:: Weiter II [Bias] {"position":"1900,500","size":"100,100"}
>>Character1|Scared<<
Oh, wie interessant! Wie in der Anzeige geschrieben, liegt der Mietpreis kalt bei 8,11€ pro Quadratmeter. Die Mindestmietdauer beträgt 5 Jahre, sind Sie sicher, den Mietpreis über diesen Zeitraum bezahlen zu können?
>>--<<
>>Bias|Microaggression<<

[[Klar! Ich hab meine Recherchen gemacht und bin vorbereitet. Die nächsten drei Jahre sind finanziell abgedeckt.->Natürlich]]

[[Meine Recherche hat ergeben, dass das kein Problem sein sollte.->Recherche]]

[[Ich sollte genügend Einkommen haben. Außerdem habe ich für die nächsten Monate noch eine Gründungsförderung.->Gründungsförderung]]


:: Wieso Mann [Bias] {"position":"2425,1325","size":"100,100"}
>>Character1|Smiling<<
Nun ja, Männer haben ja oft mehr Übung in komplexen Verhandlungssachen und vier Ohren hören ja auch mehr als zwei.
>>--<<
>>Bias|GenderSpecificStereotypes<<

[[Warum glauben Sie, dass ich einen Ehemann habe? Und aus meiner Erfahrung sind Männer da nicht unbedingt besser. Die Details klären wir also direkt miteinander.->Fokus]]

[[Verstehe, aber lassen wir das und gehen wir zurück zum Mietprozess. Brauchen Sie noch Infos?->Umlenken]]


:: Ärgern [Bias] {"position":"3500,1575","size":"100,100"}
>>Character1|Critical<<
Hm, ich dachte, Frauen würden mehr auf das Zwischenmenschliche setzen und auch besser kommunizieren können, aber das scheint ja bei Ihnen nicht der Fall zu sein.
>>--<<
>>Bias|Microaggression<<

[[Ich verstehe, dass es Erwartungen und oft stereotype Vorstellungen gibt, wie Frauen agieren sollten. Jede Person hat ihren Stil, und ich lege viel Wert auf klare Kommunikation, um gut zusammenzuarbeiten.->Sensibilisieren]]

[[Ich schätze Ihr Interesse an zwischenmenschlichen Fähigkeiten. Wir können generell alle an Kommunikation arbeiten. Welche Dokumente brauchen Sie denn noch?->Diplomatisch]]

[[Ihr Verhalten ist unprofessionell und sexistisch. Für mich ist das Thema damit erledigt. Bitte vernichten Sie meine Unterlagen. Trotzdem danke für Ihre Zeit und auf Wiedersehen.->End: Negativ]]
```

---