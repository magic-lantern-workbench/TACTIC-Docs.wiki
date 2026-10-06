Welcome to the TACTIC-Docs wiki!

This page provides information on how to build the TACTIC documentation. These instructions are for the Ubuntu 24.04.3 LTS 64-bit
host development platform.

# Dependencies

* python3
* pip
* venv
* mkdocs
* mkdocs-material

# Details

## Install the Source

`````
git clone git@github.com:magic-lantern-workbench/TACTIC-Docs.git
`````

This method installs the theme locally along with its primary dependencies like MkDocs and Markdown.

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

## Set up a Virtual Environment (Optional but recommended)

Use the following if **venv** is not installed:

`````
sudo apt install python3.12-venv
`````

## Create and activate an isolated environment for your project:

`````
python -m venv venv
source venv/bin/activate
`````