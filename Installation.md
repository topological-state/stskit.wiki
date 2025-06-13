English text [[below|installation#installing-python]].

# Allgemeines

_STSkit_ läuft auf allen Plattformen, auf denen Python verfügbar ist (also u.a. Linux, Windows, MacOS). 
Es gibt zwei Wege, das Programm einzurichten und auszuführen:

1. Quelltext mit [[Python-Installation|installation#python-installation]]. Dieser Weg wird empfohlen, erfordert aber (einfache) Operationen auf der Kommandozeile. Funktioniert auf allen Betriebssystemen, auf denen Python verfügbar ist. Das GitHub-Repository ist immer auf dem neusten Stand.
2. [[Ausführbare Programmdatei|installation#ausführbare-programmdatei]] für Windows. Programmdateien werden nach bestem Wissen erstellt, es gibt keine Garantie, dass sie in allen Umgebungen funktionieren und frei von Fehlern oder schädlichem Code sind. Die Programmversion ist oft etwas älter, da neue Versionen nur sporadisch veröffentlicht werden. Der Programmstart dauert etwas länger als bei der Quelltext-Variante.


# Python-Installation

Die folgende Anleitung gilt für STSdispo Version 2 (Repository-Branch _version2_).

> STSdispo Version 2 verwendet ein neues Konfigurationsschema. Die alten Konfigurationsdaten werden automatisch migriert. Es wird empfohlen, ein Backup der alten Konfigurationsdateien zu erstellen.

Die empfohlene Python-Version ist 3.12. STSkit ist kompatibel mit Python 3.10-3.12.
Zur Installation wird uv verwendet.


## Schritt 1: uv installieren

Passenden uv Installer von https://docs.astral.sh/ herunterladen und starten.
Andere Paketmanager (conda, pip) können verwendet werden, werden aber hier nicht beschrieben.


## Schritt 2: STSkit herunterladen

Quellcode als [zip-File](https://github.com/topological-state/stskit/archive/refs/heads/version2.zip) aus dem GitHub-Repository herunterladen und in ein Zielverzeichnis deiner Wahl entpacken.

Anwender, die mit `git` vertraut sind, können das Repository klonen:

```
git clone -b version2 https://github.com/topological-state/stskit.git
```


## Schritt 3: Stellwerksim starten

Stellwerksim mit einem beliebigen Stellwerk starten.


## Schritt 4: STSdispo starten

Terminal (bzw. Powershell auf Windows) öffnen und ins oben angelegte stskit-Verzeichnis wechseln. 
Das Verzeichnis muss die Datei `pyproject.toml` enthalten.

```
uv run stsdispo.py
```

uv lädt die notwendigen Python-Pakte herunter und startet das Programm.
Das Hauptfenster von STSdispo öffnet und verbindet sich mit dem laufenden Stellwerk.

Nach der ersten Installation sind zum Starten nur die Schritte 3-4 nötig.


# Ausführbare Programmdatei

## Schritt 1: Programmdatei herunterladen

Ausführbare Programmdateien für Windows werden unter [Releases](https://github.com/topological-state/stskit/releases) veröffentlicht.
Lade die Zip-Datei `stsdispo.zip` herunter und entpacke sie in ein Verzeichnis deiner Wahl.


## Schritt 2: Stellwerksim und STSdispo starten

1. Starte ein Stellwerk im Stellwerksim.
1. Starte das Programm `stsdispo.exe`.


# Kommandozeilen-Optionen

Ohne Angabe verbindet sich STSdispo mit dem laufenden Stellwerk auf dem gleichen Rechner. Wenn der Simulator auf einem anderen Rechner im gleichen Netzwerk oder auf einem anderen Port läuft, können die folgenden Optionen angegeben werden:

```
--host other-host --port 12345
```

Wenn Fehler auftreten, erstellt STSdispo eine Protokolldatei `stskit.log` im aktuellen Verzeichnis. Für mehr Details kann ein niedriger Log Level (WARNING, INFO or DEBUG) eingestellt werden. Ausserdem kann der Name der Protokolldatei angegeben werden:

```
--log-level DEBUG --log-file mylog.log
```


# Installing Python

The following instructions apply to version 2 of STSdispo (`version2` branch in the repo).
The recommended Python version is 3.12. stskit is compatible with 3.10-3.12.

The following instructions are based on the recommended [uv package manager](https://docs.astral.sh/uv/). 
uv tries to ensure that the versions of installed packages are compatible. 
Other package managers (conda, pip) or the official [Python binaries](https://www.python.org/downloads/) using packages from [https://pypi.org/](PyPI) should work as well but will not be covered here.


## Step 1: Installing uv

Install uv according to [their installation instructions](https://docs.astral.sh/uv/).


## Step 2: Installing stskit

Download the STSkit source code from the Github repository, version2 branch. Users familiar with `git` may choose to clone the repository, all others should just download a [zip file](https://github.com/topological-state/stskit/archive/refs/heads/master.zip) and unpack it to a directory of their choice.

## Step 3: Running Stellwerksim

Start a Stellwerk of your choice.

## Step 4: Running STSdispo

Open a terminal (or Powershell on Windows) and switch to the directory that contains `pyproject.toml`. Then run STSdispo:

```
uv run stsdispo.py
```

STSdispo will open its main window and connect to the locally running stellwerk. To terminate STSdispo, close the main window.


# Command Line Options

By default, STSdispo connects to the running stellwerk on the local host. To specify another host and/or port:

```
--host other-host --port 12345
```

By default, a log file `stskit.log` will be produced if errors are encountered. More verbose output can be generated by specifying a lower log level (WARNING, INFO or DEBUG). Example:

```
--log-level DEBUG --log-file mylog.log
```