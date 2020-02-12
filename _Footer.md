Die intelligente Spracherkennung – automatische Zeichensetzung




























Ein Jugendforscht Projekt von Antonios Schinarakis und Jonathan Gärtner
Inhaltsverzeichnis

1. Einleitung
2. Motivation
3. Lösungsansätze
4. theoretische Grundlagen
4.1 Neuronale Netze
4.2 Spracherkennung
4.3 NLP
4.4 POS
5. Durchführung
5.1 Test Spracherkennungen
5.2 Unser Programm
5.2 Test an Menschen
6. Ergebnisse
7. Interpretation und Ausblick
8. Quellen






















1. Einleitung:
In unserem Projekt ist es das Ziel eine Spracherkennung zu entwickeln, die automatisch Satzzeichen wie .,!?. Das soll in verschiedenen Etappen erreicht werden:

1. Automatisches setzen der Punkte.
2. Analyse der gefundenen Sätze, um Kommas zu finden.
3. Wenn das geschafft wurde  eine Stimmanalyse um die Punkte ggf. zu Ausruf- oder Fragezeichen zu ändern.

Wir erhoffen uns davon dadurch das Diktieren natürlich zu gestalten und es auch zu vereinfachen, da momentan die Spracherkennungen scheinbar zufällig entscheiden, ob sie einen . oder das Wort Punkt ausgeben. Man kann annehmen das dieses Problem heutzutage jedem der Spracherkennungen benutzt bekannt ist. Teilweise geht die Bequemlichkeit und die Zeitersparnis (solange man nicht sehr schnell tippt) dadurch verloren das man später den gesamten Text noch einmal korrigieren muss. Das sollte man zwar in jeden Fall noch einmal tun, doch ist es etwas anderes sich den Inhalt überprüfen zu wollen oder auf Zeichensetzung zu schauen. Ein weiterer Vorteil wird sein das wir eine offline Spracherkennung verwenden wollen wodurch die Daten nicht mehr zu Google und Co wandern würden.
Dieses Projekt gibt es so auch noch nicht das einzige was wir finden konnten (und unserem Projekt ähnlich war), war eine frühe Beta von Google, die man nur in eigenen Programmen nutzen kann und auch nur für US Englisch verfügbar ist. (link). Es gibt auch andere Projekte in diese Richtung, allerdings alle nur im englischen und viele mit sog. Seq2seq KNN diese haben oftmals eine geringe Genauigkeit und „wiederholen“ oft nur Dinge die sie im Training „gezeigt“ bekommen haben.
Folgende Punkte lassen uns aus der Menge hinaus schauen:
1. Wir machen es im Deutschen
2. Wir übergeben dem Netz nicht die Worte (das hätte die Schwierigkeit das man nur begrenzt viele Wörter der KNN zuführen kann), sondern nur tags d.h. statt Brot bekommt das KNN NN für Nomen übergeben. Das schränkt die Kombinationen deutlich ein
Zum taggen auch POS (Part of Speech) mehr in Kapitel 4
Das wollen wir durch die Verwendung künstlicher neuronaler Netze (KNN) zu erreichen. Genaueres in Kapitel 3 und 4.

2. Motivation:
Die Idee dieses Projekt zu gestalten kam uns aufgrund der oben formulierten Fragestellung. Damit kann man hoffentlich vielen Menschen das Leben etwas vereinfachen. Die meisten Menschen sind wortgewandter wenn sie sprechen (z.B. wegen Schreibfaulheit). Auch die Formulierung fällt in der Regel leichter wenn man spricht. Unserer Meinung gibt es deshalb zwei Punkte die man verbessern könnte um die Effizienz zu erhöhen.
1. Automatische Zeichensetzung, wie wir es in unserem Projekt schaffen wollen
2. Eine Steuerungs-Oberfläche mit Echtzeit Eingriffsmöglichkeiten bspw. Schaltflächen für das Löschen des letzten Wortes (zumindest bei Google wird das jetzt schon unterstützt), Schaltflächen für .,!? (auch unser Programm wird nicht fehlerfrei seien) und Möglichkeiten wie „lösche die letzten 20 (30, …) Sekunden“ falls mal sich versprochen und/oder gestottert hat.
Wir wollen jetzt erst mal den ersten Punkt bearbeiten, da dieser uns hilfreicher und interessanter vorkommt.

3. Lösungsansätze:
Grundsätzlich bitten sich zwei Möglichkeiten an:
1. Sprachanalyse, die Pause zwischen Sätzen sollte (bei normalen Menschen) länger seien, als zwischen zwei Wörtern, allerdings ist diese Pause bei allen Menschen unterschiedlich.
2. Textanalyse: Nach dem die Sprache bereits in Text umgewandelt wurde (speech to text (stt)) kann eine Textanalyse durchgeführt werden bspw. Mit KNN welche besonderst dafür prädestiniert ist.

Es wurde gegen Punkt 1 entschieden, da dieser Zeitabstand bei allen Menschen unterschiedlich ist, es also erst vor Beginn eine „Einpegelung“ bräuchte.
Außerdem haben wir uns für Punkt 2 entschieden, da er und interessanter scheint und auch das nötige know-how zu teilen bereits vorhanden ist.
Folgende Roadmap ist angedacht:

1. Finden einer Open-source offline Spracherkennungen (dieser Punkt wurde unser immer wichtiger je weiter wir über das Projekt nachdachten)
2. Feature extraction aus Text um ein KNN damit zu trainieren
3. Trainieren selbigen Netzes
4. Auswertung der Ergebnisse und Vergleich mit Menschen (wie leistungsfähig unser KNN ist im Vergleich zu Menschen)
4. Was ist ein künstliches neuronales Netz? - Wenn man auf die Straße geht und dort Leute fragt, am besten noch mit dem Begriff KI dann wird man so ziemlich alles zwischen unserem Untergang und einer kompletten Utopie hören. Das ist natürlich beides (zumindest im Momemt) weit an der Wahrheit vorbei. Einfach gesagt ist ein künstliches neuronales Netz eine Simulation eines biologischen neuronalen Netzes und noch einfacher gesagt ein Programm das selbst lernt. Das tut es durch Anpassung interner „Gewichte“ sie Funktionsweise soll im Nachfolgenden Kapitel geklärt werden. Nachdem allgemein auf KNN (künstliche neuronale Netze) eingegangen wurde gibt es eine Einführung über Spracherkennungen und NLP (natrual language processing) sowie POS (part of speech)
4.1: Es ist sehr schwierig etwas allgemein über künstliche neuronale Netze zu sagen, da es heute so viele unterschiedliche gibt. Hier ein paar Dinge die sich bspw. Zwischen den verschiedenen Typen unterscheiden:
Verknüpfung (wie die Neuronen miteinander verbunden sind)
Lernverfahren (Das dürften wir alle kennen bspw. In der Schule überwachtes Lernen: Sie kriegen das Bild einer Katze und bekommen gesagt das es eine Katze ist. Überwachtes Lernen bspw. Wenn ein Kind sprechen lernt. Man bekommt viel Input und muss selbst Klassifikations Möglichkeiten finden. Außerdem gibt es noch Mischformen und das „verstärkende Lernen“. In diesem Projekt wird nur überwachtes Lernen verwendet)
Art der Backpropagation (hier vor allem die Verteilung von ΔE d.h. die Verteilung des Gesamtfehlers (Differenz zwischen erwarteten y und Ausgabe ŷ) . In den heutigen KNN gibt es so viele Neuronen das man irgendwie festlegen muss wie ΔE auf die einzelnen Neuronen verteilt wird)
Dimensionen (also Anzahl und Tiefe der KNNs)
Aktivierungsfunktion (Mit dieser wird entschieden ob ein Signal weitergegeben wird oder nicht. Je nach Aktivierungsfunktion gibt es auch zwischen Zustände. Eine klassische Aktivierungsfunktion wäre sigmoide)




5.1 Rhasspy zamia speech snips.ai google sphinx
8. Bücher:
Neuronale Netze programmieren mit Python
Deep Learning Kochbuch
Neuronale Netze selbst programmieren