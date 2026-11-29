# ocp-cad-wrapper

This repo describes my setup how to use vi with build123d and how to visualize results with ocp-vscode.

We install the vim plugins vim-slime and vim-slime-cells that allows to send text cells from vim to an external REPL (Read-Eval-Print Loop). We use iPython installed in a python virtual environment that also has build123d installed.

We also use sceen as a terminal multiplexer. This repo provides scripts to start and stop the environment for this work flow.

This workflow has been tested under Mac OS but should also work under Linux. If you test under Windows and need changes please open an issue.

## Installation

Start by installing the vim plugins using your favorite plugin manager. For example for Vundle we have to add 

```
  Plugin 'jpalardy/vim-slime'
  Plugin 'klafyvel/vim-slime-cells'
```

to our list of installed plugins and run the installation of these plugins.

We also configure vim commands with 


```
  " vim-slime-cells
  filetype plugin on
  let g:slime_cell_delimiter = "^# %%"
  let g:slime_default_config = {"sessionname": "ocp", "windowname": "3"}
  let g:slime_dont_ask_default = 1
  let g:slime_bracketed_paste = 1
  let g:slime_no_mappings = 1
  nmap <C-c>v <Plug>SlimeConfig
  nmap <C-c><c-c> <Plug>SlimeCellsSendAndGoToNext
  nmap <C-c><c-Down> <Plug>SlimeCellsNext
  nmap <C-c><c-Up> <Plug>SlimeCellsPrev
```

Create a Python virtual environment and run

```
  pip install build123d
  pip install ocp-vscode
```

To install the latest non-released version you can run instead:

```
  pip install git+https://github.com/gumyr/build123d
  pip install git+https://github.com/bernhard-42/vscode-ocp-cad-viewer
```

When running vscode-ocp-cad-viewer from github you need to provide three-cad-viewer:

```
  cd /tmp
  git clone https://github.com/bernhard-42/vscode-ocp-cad-viewer
  cd vscode-ocp-cad-viewer
  yarn
  cp node_modules/three-cad-viewer/dist/three-cad-viewer.esm.js ~/.virtualenvs/build123d/lib/python3.12/site-packages/ocp_vscode/static/js
  mkdir ~/.virtualenvs/build123d/lib/python3.12/site-packages/ocp_vscode/static/css
  cp node_modules/three-cad-viewer/dist/three-cad-viewer.css ~/.virtualenvs/build123d/lib/python3.12/site-packages/ocp_vscode/static/css
```

Copy wrapper scripts to a directory within your PATH, for example:

```
  sudo cp tools/wrapper* /usr/local/bin/
```

These scripts assume that your Python virtual environment is under ~/.virtualenvs/build123d If you have a different location for your virtual environment you have to adapt wrapper_start.sh

## Run

cd to the directory where your build123d script is and run

```
  wrapper_start.sh
```

This will run a screen session in the background with the name ocp and several processes started:

- ocp-vscode in stand-alone mode
- a session that opens a browser window to the ocp-vscode server
- the iPython session

You can now open the build123d source code and send the content of the cells to the iPython server and see the results in the ocp-vscode viewer.

To bring down the work environment issue

```
  wrapper_stop.sh
```

## Example Session

To illustrate the work flow we will walk through an example session

```
  cd /tmp
  git clone https://github.com/bernhard-42/vscode-ocp-cad-viewer.git
  cp vscode-ocp-cad-viewer/examples/latest.py .
  wrapper_start.sh
  vi latest.py
```

In a new terminal connect to the screen session with

```
  screen -r
```

Go back to the vi session and type crtl-C C to send cells of code to the iPython session. Observe how the Python code gets interpreted and how the objects get rendered in the browser.
