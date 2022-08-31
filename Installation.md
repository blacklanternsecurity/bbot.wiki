## Pip
~~~bash
pip install bbot

bbot --help
~~~
Prerequisites: 
- Python 3.9 or newer MUST be installed

## Docker
~~~bash
git clone https://github.com/blacklanternsecurity/bbot && cd bbot
docker build . -t bbot
docker run bbot --help

# note: alternatively there is a helper script that will automatically map docker volumes to persist your BBOT scan data:
./bbot-docker.sh --help
~~~
## Troubleshooting
- `Fatal error from pip prevented installation.`
- `ERROR: No matching distribution found for bbot`
- `bash: /home/user/.local/bin/bbot: /home/user/.local/pipx/venvs/bbot/bin/python: bad interpreter`

If you get errors resembling any of the above, you need to do something like this:
~~~bash
# install a newer version of python
sudo apt install python3.9 python3.9-venv
# install pipx
python3.9 -m pip install --user pipx
# add pipx to your path
python3.9 -m pipx ensurepath
# reboot
reboot
# install bbot
python3.9 -m pipx install bbot
# run bbot
bbot --help
~~~

## Module Playground
The [BBOT Module Playground](https://github.com/blacklanternsecurity/bbot-module-playground) is a separate GitHub repository for modules that aren't included in the main scanner but that may be useful in certain situations, or as inspiration for module devs.

To install modules from the Module Playground, clone the module playground into your BBOT installation directory (`modules/playground`).

If you installed BBOT with `pip` (change `python3.10` to your version):
~~~bash
git clone https://github.com/blacklanternsecurity/bbot-module-playground ~/.local/lib/python3.10/site-packages/bbot/modules/playground
~~~

If you installed BBOT with `pipx` (change `python3.10` to your version):
~~~bash
git clone https://github.com/blacklanternsecurity/bbot-module-playground ~/.local/pipx/venvs/bbot/lib/python3.10/site-packages/bbot/modules/playground
~~~