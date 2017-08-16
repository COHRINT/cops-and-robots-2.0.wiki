Provided in the repository is a shell script, `install.sh`, that should be run to install the necessary dependencies in order to run the experiment. Many of these dependencies are Python modules and do not require a root-level install. Instead they are installed in a Python virtual environment in order to avoid potential conflicts between module versions across projects, and to more effectively sandbox the Cops and Robots 2.0 project.

#### Virtual environment
The install script will install virtualenv in order to create Python virtual environments. It will then create a virtual environment named 'cnr2' in a directory named '~/.virtualenvs', create an alias in the user's bashrc file, and install the required Python packages into that environment. The environment must be subsequently activated in order for Python to be able to find the required packages. This can be done by running `$ cnr2` in a terminal.

**Note:** the virtual environment must be activated for every terminal window or tab opened.

The virtual environment can be deleted in its entirety by deleting the direction of the same name in ~/.virtualenvs.

#### Dependencies
This may not be an up to date list of all dependencies for the project. In order to find the most up to date list of dependencies, consult the install script.

##### System
* python-pip
* python-pyqt5

##### Python
* virtualenv
* PyYAML
* scipy
* matplotlib