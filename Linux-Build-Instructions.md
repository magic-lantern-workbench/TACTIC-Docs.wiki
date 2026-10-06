This page provides information on how to build the TACTIC documentation. These instructions are for the Ubuntu 24.04.3 LTS 64-bit
host development platform.

# Dependencies

* python3
* pip
* venv
* mkdocs
* mkdocs-material

# Install Source

Use the **magiclantern** branch to install the TACTIC-Docs project. The main branch is currently broken and is no longer being supported
by Southpaw Technology.

`````
git clone git@github.com:magic-lantern-workbench/TACTIC-Docs.git
cd TACTIC-Docs
git checkout magiclantern
`````

# Install the Dependencies

This method installs the mkdocs theme locally along with its primary dependencies like MkDocs and Markdown.

## Verify Python & Pip

Ensure you have Python and Pip installed by running these commands in your terminal.

`````
python --version
pip --version
`````

Use the following if **pip** is not installed:

`````
sudo apt install python3-pip
`````

## Set up a Virtual Environment (Optional)

Use the following if **venv** is not installed:

`````
sudo apt install python3.12-venv
`````

## Create and activate an isolated environment for your project

`````
cd TACTIC-Docs
python -m venv venv
source venv/bin/activate
`````

This will activate the virtual python environment. Your shell prompt should change to show that you are now working in the venv.
For example, the prompt should look something like:

* (venv) msm@msm-XPS-15-9560:~/Projects/MagicLanternWorkbench/TACTIC-Docs$

## Install the **material** Theme

`````
pip install mkdocs-material
`````

This installs the material theme in the venv.

# Build Details

Use **mkdocs** to build the documentation.

## Quick Start

To build the Quick Start guide, do the following

`````
cd TACTIC-Docs/quick-start
mkdocs build
`````

To server the Quick Start guide, execute

`````
cd TACTIC-Docs/quick-start
mkdocs serve
`````

By default, the configuration is set up to serve the pages on _http://localhost:9000/tactic/community/link/docs/_.

## Developer

To build the Developer guide, do the following

`````
cd TACTIC-Docs/developer
mkdocs build
`````

To server the Developer guide, execute

`````
cd TACTIC-Docs/developer
mkdocs serve
`````

By default, the configuration is set up to serve the pages on _http://localhost:9000_