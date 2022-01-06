## 1. Getting Started - Establishing Your Development Environment

This tutorial was written using Python 3.9.5, but the code should work for Python 3.9.1+, which is available on all major operating systems. As a set of Jupyter Notebooks, this tutorial helps establish the 

### Virtual environments

Virtual environments help avoid the code of a Python project to break due to third-party libraries or packages being updated, by allowing to create a separate environments that contain only the packages that that the project needs in the versions that it needs. This also makes it easier to share the project with others, and to have multiple versions of the same package installed for different projects without interfering with each other. 

#### _venv_

The `venv` module in Python 3 allows to create a virtual development environment following these steps:

_Windows_
- Create a folder for the project (e.g., using the `mkdir` command).
- Change the current directory to the newly created one (e.g., using the `cd` command).
- Type the command `python -m venv gender_hub_env` to create an environment in the project folder. 
- Activate the new environment by writing on the powershell terminal of VisualStudio Code
```
gender_hub_env/Scripts/Activate.ps1
```

Note that, after the virtual environment has been activated, `(sdg_api_env)` appears in front of the command line prompt:
```
(gender_hub_env) PS C:...\gender_data_portal_v2> ...>
```
- After finishing using the environment, deactivate it by writing
```
(gender_hub_env) PS C:\...> deactivate
```

### Installing Python packages in the environment

- The `requirements.txt` file in the repository contains all the packages needed to work through this tutorial. Make sure the virtual environment `(gender_hub_env)` is activated before running the following command:

```
((gender_hub_env)) $ pip install -r requirements.txt
```
### Launching JupyterLab

- Type the following to launch a window in the default browser:
```
(gender_hub_env) PS C:\...> jupyter lab
```

### Validate project setup

Using the File Browser pane on the JupyterLab IDE, double-click on the `notebooks` folder and work with the desired jupyter notebook.

