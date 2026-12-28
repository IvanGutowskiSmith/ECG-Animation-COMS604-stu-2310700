# ECG Animation COMS604 stu 2310700

A pre-generated 2310700HtmlAnimation.html file is present in this directory to view the animation without installing dependencies and can be opened in any browser

## Prerequisite dependencies
Clone this GitHub repository to your local machine and get latest from main

Open project folder in visual studio code and ensure the following are installed:

- Install [Python 3.13](https://www.python.org/downloads/)  - the version is use is 3.13.1

- Via VsCode 'Extensions' menu: install [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) published by Microsoft: 


- Also install [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) published by Microsoft 


## Required packages

Via VsCode Terminal install the following packages

Via 'Terminal > New Terminal' run:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install ipykernel nbformat numpy pandas plotly wfdb
```
This will create a local Python environment and install the required packages


## Run the animation

1. Open [heartBeatMonitorJupyterNotebook.ipynb](heartBeatMonitorJupyterNotebook.ipynb)
2. Click 'Select Kernel' in the top right, choose 'Python Environments', and select `.venv`
3. Click 'Run All'
