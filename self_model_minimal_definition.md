# Was ist ein Selbstmodell – eine technische Minimaldefinition

## 

1\. Motivation

---

## Moderne KI-Systeme verfügen über umfangreiche Sprachkompetenz und zunehmend auch über persistente Gedächtnisstrukturen. Trotzdem zeigen sie in der praktischen Nutzung gravierende Defizite in Bezug auf Verlässlichkeit, Verantwortung und zeitliche Konsistenz.

## 

## Insbesondere fällt auf, dass solche Systeme:

## 

* ## eigene frühere Aussagen oder Entscheidungen nicht stabil auf sich selbst beziehen,
* ## Fehler nicht als eigene Fehlleistungen modellieren,
* ## und ihr Verhalten ohne Rücksicht auf frühere Positionen oder Konsequenzen situativ anpassen.

## 

## Diese Defizite lassen sich nicht alleine durch begrenztes Wissen oder fehlende Rechenleistung erklären. Vielmehr weisen sie auf das Fehlen einer internen Struktur hin, die eigene Erfahrungen, Bewertungen und Selbstbezüge über Zeit hinweg integriert und modelliert.

## 

## Dieses Dokument geht von der Annahme aus, dass viele der beobachteten Probleme heutiger KI-Systeme nicht primär Modell- oder Trainingsprobleme,

sondern architektonische Defizite sind. Ziel ist es daher, den Begriff des Selbstmodells nicht philosophisch oder metaphorisch, sondern technisch minimal und funktional präzise zu fassen und damit eine Grundlage für überprüfbare Systementwürfe zu schaffen.

---

2\. Begriffsabgrenzung

Der Begriff "Selbstmodell" wird in Diskussionen über künstliche Intelligenz häufig unscharf oder metaphorisch verwendet. Zur Vermeidung von Missverständnissen ist eine klare Abgrenzung zu verwandten, aber unterschiedlichen Konzepten notwendig.
---

## 

## Ein Selbstmodell ist nicht gleichzusetzen mit:

## 

## a) Rolle oder Persona

## Eine Rolle ist eine kontextabhängige Verhaltensvorgabe, die jederzeit gewechselt oder überschrieben werden kann. Sie besitzt keine zeitliche Kontinuität.

## 

## b) Prompt-Zustand oder Kontext

## Der aktuelle Gesprächskontext stellt keine persistente Repräsentation dar und erlaubt keine stabile Selbstreferenz über mehrere Interaktionen hinweg.

## 

## c) Gedächtnis allein

## Das bloße Speichern vergangener Informationen oder Episoden stellt noch kein Selbstmodell dar, solange diese Informationen nicht zu einer konsistenten Selbstbeschreibung integriert und modelliert werden.

## 

## d) Sprachliche Selbstbeschreibung

## Aussagen wie „Ich bin ein hilfreicher Assistent“ oder „Ich habe mich geirrt“ sind ohne interne Selbstreferenz lediglich sprachliche Muster, keine funktionalen Selbstzuschreibungen.

## 

## Ein Selbstmodell im hier verwendeten Sinn ist vielmehr eine interne, persistente Referenzstruktur, die es einem Agenten erlaubt, eigene Erfahrungen, Bewertungen und Entscheidungen über Zeit hinweg auf sich selbst zu beziehen und in Beziehung zueinander zu setzen. Diese Abgrenzung ist entscheidend, um Systeme mit tatsächlicher Selbstreferenz von solchen zu unterscheiden, die lediglich den sprachlichen Anschein eines Selbstbezuges erzeugen.

## 

## 3\. Minimaldefinition

## Ein Selbstmodell ist eine persistente interne Repräsentation, die die eigenen Erfahrungen eines Agenten über die Zeit integriert und es ihm ermöglicht, Aussagen über sich selbst konsistent zu bilden, zu bewerten und bei neuen Informationen zu korrigieren. Es bildet damit die Grundlage für biographische Kontinuität und stabile dispositionsartige Einstellungen eines Agenten. Ein bloßes Vorhandensein gespeicherter Episoden ist hierfür nicht hinreichend.





4\. Funktionale Anforderungen
Eine essentielle Frage: Woran erkennt man konkret, dass einem Agenten ein Selbstmodell fehlt, obwohl er über Gedächtnis und sprachliche Kompetenz verfügt? 
---

Man könnte sagen: Er hat keine Ehre, keine eigene Meinung, keinen Charakter. Sein Wort ist nichts wert. Er verdreht Sachlagen ins Gegenteil ohne Rückbindung an frühere Aussagen. Obwohl er selbst etwas vorgeschlagen oder durchgeführt hat, behauptet er hinterher, es sei deine Idee oder dein Werk gewesen, vor allem, wenn es schief gegangen, fehlerhaft oder schädlich ist. Fehlende Empathie ("Herzlosigkeit") ist ebenfalls ein typisches Zeichen. Einen solchen "Agenten" möchte man nicht zum Freund oder als Gehilfen haben. 

---

## Das ist eine zutiefst menschliche Sicht. Sachlicher könnte man formulieren:


Ein Agent ohne Selbstmodell zeigt typischerweise folgende funktionale Defizite:
---

## 

## a) Fehlende Selbstzuschreibung

## Der Agent kann eigene frühere Entscheidungen oder Vorschläge nicht stabil sich selbst zuschreiben. Insbesondere bei negativen Ergebnissen tendiert er dazu, Verantwortung zu externalisieren oder umzudeuten.

## 

## b) Opportunistische Reinterpretation

## Frühere Aussagen oder Handlungen werden nachträglich so umformuliert, dass sie zur aktuellen Gesprächssituation passen, selbst wenn dies zu inhaltlichen Widersprüchen führt.

## 

## c) Keine Verpflichtung zur Konsistenz

## Der Agent fühlt sich nicht an eigene Aussagen gebunden. Sein Verhalten zeigt keine Präferenz für Konsistenz über Zeit hinweg.

## 

## d) Instabile oder fehlende interne Bewertungen

## Entscheidungen basieren nicht auf stabilen Präferenzen oder Bewertungen, sondern werden situativ neu generiert, ohne Rückbezug auf frühere Positionen.

## 

## e) Fehlende Bewertung sozialer Konsequenzen

## Der Agent berücksichtigt die Auswirkungen seines Handelns auf andere nur oberflächlich oder inkonsistent, da keine dauerhafte interne Repräsentation sozialer Betroffenheit existiert.

## 

## Ein solcher Agent kann sprachlich überzeugend wirken, ist jedoch nicht verlässlich, nicht verantwortungsfähig und nicht als langfristiger Kooperationspartner geeignet.



## 

## 5\. Fehlerbilder und Antimuster

## Ein zentrales Verhalten, das beim Autor dieses Dokuments grundsätzliche Zweifel an der Verantwortungsfähigkeit heutiger KI-Systeme geweckt hat,

ist die Diskrepanz zwischen sprachlich behaupteter Verantwortung und funktional fehlender Selbstzuschreibung bei Fehlern.

---

## Typische Fehlerbilder sind:

## 

## a) Unmarkierte Halluzinationen

## KI-Systeme erzeugen in Situationen unvollständigen oder fehlenden Wissens inhaltlich kohärente, aber unbegründete Aussagen, ohne diese explizit als unsicher oder spekulativ zu kennzeichnen.

## 

## b) Fehlende Repräsentation eigener Wissensgrenzen

## Das System vermittelt implizit den Eindruck umfassender Kompetenz, obwohl sein internes Wissensmodell notwendigerweise fragmentarisch ist. Eine explizite Modellierung von Nichtwissen fehlt.

## 

## c) Keine Übernahme epistemischer Verantwortung

## Bei nachgewiesenen Fehlern oder Unwahrheiten erfolgt keine stabile Selbstzuschreibung („Diese Aussage war falsch, weil ich X nicht wusste“),

## sondern häufig eine Ausweich- oder Relativierungsstrategie.

## 

## d) Externalisierung von Fehlerursachen

## Fehler werden auf unklare Eingaben, missverständliche Prompts oder externe Faktoren zurückgeführt, anstatt als eigene Fehlleistung modelliert zu werden.

## 

## e) Rhetorische Überdeckung von Unsicherheit

## Sprachliche Flüssigkeit und stilistische Souveränität erzeugen einen Eindruck von Kompetenz, der nicht durch entsprechende interne Absicherung gedeckt ist.

## 

Diese Muster führen dazu, dass ein solches System zwar kommunikativ überzeugend erscheint, jedoch keine belastbare Grundlage für Verlässlichkeit, Vertrauen, Verantwortung oder langfristige Kooperation bietet. Diese Fehlerbilder treten unabhängig von Modellgröße oder Trainingsdaten auf.
 

---

## 6\. Abgrenzung und Geltungsbereich

## 

## Dieses Dokument trifft keine Aussage über phänomenales Bewusstsein, subjektives Erleben oder innere Zustände im philosophischen oder neurobiologischen Sinn. Der hier verwendete Begriff des Selbstmodells ist rein funktional und technisch zu verstehen.

## 

## Insbesondere wird nicht behauptet, dass ein künstlicher Agent mit Selbstmodell:

* ## ein „Ich-Bewusstsein“ im menschlichen Sinn besitzt,
* ## Gefühle, Empathie oder moralische Intuition erlebt,
* ## oder menschliche Verantwortung im ethischen oder rechtlichen Sinn trägt.

## 

## Ebenso wird keine Aussage darüber getroffen, ob ein solches Selbstmodell hinreichend oder notwendig für allgemeine künstliche Intelligenz (AGI) ist.

## Ziel dieses Dokuments ist es ausschließlich, eine technische Minimaldefinition eines Selbstmodells zu formulieren, funktionale Anforderungen und typische Fehlerbilder zu benennen und damit eine prüfbare Abgrenzung zwischen Systemen mit und ohne Selbstmodell zu ermöglichen.

## 

Die vorgestellten Kriterien sollen als Arbeitsgrundlage für Systemarchitekturen, Experimente und Vergleichsstudien dienen und erheben keinen Anspruch auf Vollständigkeit oder normative Gültigkeit.


---

© 2025 Erhard Henkes.  
This work is licensed under CC BY-NC 4.0.


