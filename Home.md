# sts-kit / sts-charts

![github-social-abstract](https://user-images.githubusercontent.com/51272421/209990308-0e1f7472-0f08-4e87-982a-f4a749d7bf4d.png)

## English

_stskit_ provides graphical data analysis tools such as graphical timetable, track allocation and connection matrix
that help you to play [Stellwerksim](https://www.stellwerksim.de) more efficiently.
[Stellwerksim](https://www.stellwerksim.de) is a collaborative online railroad traffic controller simulation game.

_stskit_ also implements a plugin client interface in Python that you can use in your own plugin development.

### Main features

The main program _sts-charts_ features the following visual components:

- Graphical and textual timetables
- Track allocation diagram
- Entrance/Exit tables
- Connection matrix
- Event ticker
- Network graph (experimental)

The project lays a focus on analyzing original schedule data, effective run times and (as low as possible) user configuration to visualize important data for efficient train disposition.

The plugin client interface exposes the complete Stellwerksim plugin interface in a Python object structure. All client-server communication is asynchronous, based on the [trio](https://trio.readthedocs.io/en/stable/index.html) library.

Like Stellwerksim, the user interface and documentation are in German.

## Deutsch

_stskit_ bietet grafische Darstellungen wie Bildfahrplan, Gleisbelegung und Anschlussmatrix zu [Stellwerksim](https://www.stellwerksim.de).
[Stellwerksim](https://www.stellwerksim.de) ist ein online Stellwerksimulatorspiel.
_stskit_ liest die Live-Daten des laufenden Spiels aus und wertet sie grafisch aus, um dich bei der Disposition bestmöglich zu unterstützen.

_stskit_ enthält eine Implementierung der Stellwerksim Plugin-Schnittstelle in Python, die du auch in eigenen Projekten verwenden kannst.


### Hauptmerkmale

- Grafische und textuelle Fahrpläne
  - Automatische Verspätungsprognose entlang der Zugketten
  - Korrekturmöglichkeiten und Erfassung von Abhängigkeiten (Anschlüsse, Kreuzungen, Überholungen)
- Gleisbelegungsplan
  - Warnung vor Gleis- und Sektorkonflikten
  - Hervorhebung von Kupplungsvorgängen
- Einfahrts- und Ausfahrtstabellen
  - Abschätzung der effektiven Ein- und Ausfahrtszeiten
- Anschlussmatrix
- Ereignisticker
- Asynchrone, objektorientierte Python-Schnittstelle für Stellwerksim-Plugins


Der Fokus des Projekts liegt auf der Auswertung von Fahrplandaten und der aktuellen Betriebslage, um eine möglichst reibungslose Disposition der Gleisanlagen zu ermöglichen.
Verspätungen werden entlang der Zugketten hochgerechnet und können vom Fdl korrigiert werden.


### Entwicklungsstand

In der aktuellen Version leistet mir _stskit_ jeweils wertvolle Dienste beim Spielen von Stellwerksim.
Das Programm hat allerdings noch einige Mängel, speziell was die Anwenderfreundlichkeit betrifft.
Wer den maximalen Nutzen ziehen will, wird nicht darum herum kommen, Konfigurationsdateien von Hand zu bearbeiten.
Ich hoffe trotzdem, dass das Programm für die einen oder anderen nützlich ist und bitte um Nachsicht und Geduld, wenn nicht alles reibungslos funktioniert.

Als Alleinentwickler kann ich leider keine Garantien abgeben und nicht auf alle individuellen Problemfälle eingehen.
Helft euch bitte auch untereinander, in den [Discussions](https://github.com/topological-state/stskit/discussions), 
im [STS-Forum](https://www.stellwerksim.de/forum/viewforum.php?f=96) oder im STS-Chat.
Offensichtliche Fehler könnt ihr unter [Issues](https://github.com/topological-state/stskit/issues) melden,
Wünsche in den [Discussions](https://github.com/topological-state/stskit/discussions).


#### Hauptsächliche Mängel

* Die Plugin-Schnittstelle kennt nur Gleise, keine Bahnhöfe. Die Zuordnung von Gleisen zu Bahnhöfen ist daher oft fehlerhaft und muss von Hand in Konfigurationsdateien korrigiert werden.
* Die Streckenberechnung ist in einigen Stellwerken fehlerhaft, z.B. in solchen mit Schnellfahrstrecken, die über unsichtbare Bahnsteige mit dem Stammnetz verbunden sind, ohne dass effektiv ein Gleis besteht.


#### Mitarbeit

* Erfahrene Python-, Matplotlib- und Qt-Entwickler dürfen sich gerne melden.
* Hosting von ausführbaren Programmdateien.
