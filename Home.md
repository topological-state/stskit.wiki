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

Das Hauptprogramm _sts-charts_ beinhaltet die folgenden grafischen Komponenten:

- Grafische und textuelle Fahrpläne
- Gleisbelegungsplan
- Einfahrts- und Ausfahrtstabellen
- Anschlussmatrix
- Ereignisticker
- Netzwerkgraf (in Entwicklung)

Der Fokus des Projekts liegt auf der Auswertung von Fahrplandaten und der aktuellen Betriebslage, um eine möglichst reibungslose Disposition der Gleisanlagen zu ermöglichen.
