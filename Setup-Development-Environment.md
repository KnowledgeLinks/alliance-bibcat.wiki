
1. Download and install the latest Python 3 distribution (currently 3.6) from the 
   [Python website](https://www.python.org/downloads/).
1. Create and Activate a Python Virtual Environment for Development from your OS command-line

       python -m venv py3-dev
       source py3-dev/bin/activate # for Linux and MacOS
       py3-env\Scripts\activate # for Windows


1. Clone Alliance BIBCAT source code repository
 
       git clone https://github.com/KnowledgeLinks/alliance-bibcat

   Change to that directory

       cd alliance-bibcat

1. Init and Update the [BIBCAT](https://github.com/KnowledgeLinks/rdfw-bibcat) and 
   [RDFW](https://github.com/KnowledgeLinks/rdfframework) submodules

       git submodule init
       git submodule update

1. Change to the `development` branch and pull in latest changes
       
       git checkout -b development 
       git pull origin development

1. Install Python Dependencies using `pip`

       pip install -r requirements.txt 

1. Make an `instance` directory for development configuration

       mkdir instance

1. Create a `config.py` file

       touch config.py

1. Open `config.py` in a text editor and the following lines to the top of the file:

       import os
       import sys
       sys.path.append(os.path.abspath(os.path.dirname(__file__)))
       from example_instance.config import *
   
1. Add these [configuration](https://github.com/KnowledgeLinks/alliance-bibcat/wiki/Configuration) values to
   `config.py`