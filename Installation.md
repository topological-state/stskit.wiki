English text below.

# Allgemeines

_stskit_ läuft auf allen Plattformen, auf denen Python verfügbar ist (also u.a. Linux, Windows, MacOS). Das Programm wird auf eine der folgenden Weisen installiert und ausgeführt:

- Quelltext mit Python-Installation. Dieser Weg wird empfohlen, erfordert aber (einfache) Operationen auf der Kommandozeile. Funktioniert auf allen Betriebssystemen, auf denen Python verfügbar ist. Das GitHub-Repository ist immer auf dem neusten Stand.
- Ausführbare Programmdatei für Windows. Programmdateien werden nach bestem Wissen erstellt, es gibt keine Garantie, dass sie in allen Umgebungen funktionieren und frei von Fehlern oder schädlichem Code sind. Neue Versionen werden nur sporadisch bereitgestellt.


# Python-Installation

Die empfohlene Python-Version ist 3.10. stskit ist kompatibel mit Python 3.8 und neuer.

## Schritt 1: Miniconda installieren

Passenden Miniconda3 Installer von https://conda.io/miniconda.html herunterladen und installieren, z.B. latest Miniconda3 Windows 64-bit.

## Schritt 2: Notwendige Pakete installieren

Öffne ein Terminal (Linux, Mac) bzw. den Anaconda prompt (Windows).

Erstelle eine neue Umgebung für sts:

    conda create -q --yes -n sts "python>=3.9" pip matplotlib numpy pandas pyqt

Aktiviere die Umgebung:

    conda activate sts

Installiere weitere Pakete:

    pip install trio qtrio untangle networkx


## Schritt 3: stskit installieren

Lade den stskit Quellcode als [zip-File](https://github.com/topological-state/stskit/archive/refs/heads/master.zip) aus dem GitHub repository herunter und entpacke ihn in ein Zielverzeichnis deiner Wahl.

Anwender, die mit `git` vertraut sind, können das Repository stattdessen mit `git` klonen.


## Schritt 4: Stellwerksim und sts-chart starten

Starte ein Stellwerk mit Stellwerksim, bevor du sts-chart startest.

Öffne ein Terminal oder den Anaconda Prompt auf Windows und gib folgende Befehle ein. `stskit-directory` sollte das Verzeichnis sein, das die Datei `stscharts.py` enthält:

    conda activate sts
    cd stskit-directory
    python stscharts.py

Das Hauptfenster von sts-charts öffnet und verbindet sich mit dem laufenden Stellwerk. Um sts-charts zu beenden, schliesse das Hauptfenster.


## Schritt 5 (optional): Script erstellen

Um das Programm mittels Doppelklick zu starten, kann eine Batch-Datei, z.b. `stscharts.bat`, mit folgendem Inhalt erstellt werden.
Hierbei muss ggf. in der vierten Zeile der Pfad zur Miniconda3-Installation korrigiert werden.
Miniconda3 kann systemweit oder nur für einen User installiert worden sein.
Im letzteren Fall befindet es sich unter `C:\Users\{username}\miniconda3`.

    @echo OFF
    rem stscharts starten
    rem hier den Pfad zur Miniconda-Installation angeben
    set CONDAPATH=C:\ProgramData\Miniconda3
    set ENVNAME=sts
    set ENVPATH=%CONDAPATH%\envs\%ENVNAME%
    call  %CONDAPATH%\Scripts\activate.bat %ENVPATH%
    python stscharts.py


[Codebeispiel basiert auf https://gist.github.com/maximlt/531419545b039fa33f8845e5bc92edd6 ]


# Ausführbare Programmdatei

## Schritt 1: Programmdatei herunterladen

Ausführbare Programmdateien für Windows 10 werden sobald verfügbar hier angekündigt.

Lade die Zip-Datei herunter und entpacke sie in ein Verzeichnis deiner Wahl.

### Windows 10

[zip-file, windows 10, 2023-01-04](https://www.muntwiler.net/nextcloud/index.php/s/9ta2p7nmKR8Cgao)

    SHA256: 7f7368ff29fe142907d7a2776c25923038f92127c271ba904ccc1d991021c8d2
    MD5: 7b7023b4e3cc313af2f1ca565b6180f0


## Schritt 2: Stellwerksim und sts-chart starten

Starte ein Stellwerk im Stellwerksim.

Starte das Programm stscharts.exe.



# Kommandozeilen-Optionen

Ohne Angabe verbindet sich sts-chart mit dem laufenden Stellwerk auf dem gleichen Rechner. Wenn der Simulator auf einem anderen Rechner im gleichen Netzwerk oder auf einem anderen Port läuft, lautet der Befehl:

    python stscharts.py --host other-host --port 12345

Wenn Fehler auftreten, erstellt stskit eine Protokolldatei `stskit.log` im aktuellen Verzeichnis. Für mehr Details kann ein niedriger Log Level (WARNING, INFO or DEBUG) eingestellt werden. Ausserdem kann der Name der Protokolldatei angegeben werden:

    python stscharts.py --log-level DEBUG --log-file mylog.log



# Installing Python

At this time, the recommended Python version is 3.10. However, stskit is compatible with 3.8 and newer.

The following instructions are based on the recommended [Miniconda distribution](https://docs.conda.io/en/latest/miniconda.html). Conda tries to ensure that the versions of installed packages are compatible. Furthermore, it allows you to create separate environments for different applications, which can help to avoid version conflicts. However, other distributions including the official [Python binaries](https://www.python.org/downloads/) using packages from [https://pypi.org/](PyPI) should work as well.

## Step 1: Installing Miniconda

Install Miniconda3 according to [their installation instructions](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).


## Step 2: Installing required packages

Open a Terminal (Linux, Mac) or the Anaconda prompt (Windows).

Set up a new environment for stskit. Here, `sts` is the name of the Conda environment - you may choose a different one.

    conda create -q --yes -n sts "python>=3.9" pip matplotlib numpy pandas pyqt

Activate the new environment.

    conda activate sts

Install additional required packages from PyPI.

    pip install trio qtrio untangle networkx

## Step 3: Installing stskit

Download the stskit source code from the github repository, master branch. Users familiar with `git` may choose to clone the repository, else just download a [zip file](https://github.com/topological-state/stskit/archive/refs/heads/master.zip) and unpack it to a directory of your choice.

## Step 4: Running sts-charts

_sts-charts_ is the main program contained in stskit. Start Stellwerksim and open a stellwerk before starting sts-charts.

Open a terminal (or Anaconda prompt on Windows). Enter the following commands, replacing `stskit-directory` by the directory that contains `stscharts.py`.

    conda activate sts
    cd stskit-directory
    python stscharts.py

sts-charts will open its main window and connect to the locally running stellwerk. To terminate sts-charts, close the main window.


# Command Line Options

By default, sts-charts connects to the running stellwerk on the local host. To specify another host and/or port:

    python stscharts.py --host other-host --port 12345

By default, a log file `stskit.log` will be produced if errors are encountered. More verbose output can be generated by specifying a lower log level (WARNING, INFO or DEBUG). Example:

    python stscharts.py --log-level DEBUG --log-file mylog.log
