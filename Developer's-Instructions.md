# Introduction

In this document we describe how to set up a development environment for TRAC D.A.P. 

The code of included in this repository covers TRAC Engine written in Java and an API wrapper (TRAC Runtime) written in Python, therefore both Java and Python environments are needed to cover all elements. 

The recommended software for development of the code from this repository includes:
- Jet Brain's IntelliJ IDEA - runtime version 17+, Community Edition - see: https://www.jetbrains.com/idea/download/
- OpenJDK Temurin - see: https://adoptium.net/
- Python 3.11 - see: https://www.python.org/downloads/
- Python's `venv` module - see: https://docs.python.org/3/library/venv.html
- git (any implementation)

Please, note, that we will not cover installation of above mentioned packages in this document. For installation instructions search the websites mentioned by each of the packages.

## Configuration of the local environment

To start working on development of TRAC D.A.P. you need to: 
- install the software mentioned above in the introduction
- in the working directory, using command line (`cmd.exe` in Windows or bash in Linux):
> - clone the repository from GitHub.com: `git clone https://github.com/finos/tracdap.git`
> - create a `venv` environment: `python -m venv tracvenv`
> - activate the `venv` environment: `tracvenv\Scripts\activate.bat` (in Windows) or `tracvenv/Scripts/activate` (in Linux)
> - install required packages in the `venv` environment: `pip install -r tracdap\tracdap-runtime\python\requirements.txt` (in Windows) or `pip install -r tracdap/tracdap-runtime/python/requirements.txt` (in Linux)
- open IntelliJ IDE, open `tracdap` folder as a new project and follow the steps:
> - use `dev/ide/copy_settings.bat` (in Windows) or `dev/ide/copy_settings.sh` (in Linux) to copy run configurations to `.idea` folder, which make them available in the run configurations menu of the IDE
> - set up SDK for tracdap-runtime module: 
> > - open Project Structure window (click tracdap-runtime > Python folder in project tree and select File > Project Structure or press F4)
> > - in the Project Structure window make sure, that tracdap-runtime-py module is marked on the list of Modules
> > - in the Dependencies tab, in Module SDK drop down menu select "Add SDK" and then "Python SDK..."
> > - in the Add Python Interpreter window select "Existing environment" and provide the path to Python interpreter in the `venv` environment, for instance: `C:\Users\user_name\tracvenv\Scripts\python.exe`








