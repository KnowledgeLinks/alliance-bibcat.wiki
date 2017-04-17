
1. Download and install the latest Python 3 distribution (currently 3.6) from the 
   [Python website](https://www.python.org/downloads/).
1. Create and Activate a Python Virtual Environment for Development

       python -m py3-dev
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

1. Make an `instance` directory