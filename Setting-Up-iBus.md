

### Clone the repository

```bash
git clone https://github.com/jerinphilip/lemonade
cd lemonade && git submodule update --init --recursive
```

### Installing Dependencies

#### From apt

```bash
apt-get install libboost-all-dev libssl-dev  # todo remove; this is temporary for WSServer
apt-get install libglib2.0-dev libibus-1.0-dev # this is required.
```

#### MKL

We require MKL to run bergamot-translator on CPU, otherwise the program will crash without any way to know. Follow instructions at:

* https://github.com/eddelbuettel/mkl4deb

### Building and installing lemonade ibus

```bash
mkdir build
cd build

# it is not required to put the binaries in /usr
cmake .. \
    -DCMAKE_INSTALL_PREFIX=../dist \ 
    -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache 

make -j2
sudo make install # this will install an xml file to /usr/share/ibus/component/lemonade.xml 
             # rest of the binaries/libs needn't pollute /usr/*
```

The ibus-daemon scans `/usr/share/component/ibus/` for engine xmls and loads it into its registry. Currently it seems to only read from the `/usr/share/...`, hence the need for sudo to install. Other binaries etc will be installed in `../dist` and launched.

### Download models locally

It's easier to use the python-module to download models etc required into your local machine:

You can find the minimal python-bindings to create a local-translation service
in [bindings/python](./bindings/python) folder. 
It is recommended to use a virtual-environment for installation. To install:

```bash
python3 setup.py bdist_wheel
python3 -m pip install --force-reinstall dist/bergamot-*.whl
```

In addition to bindings to the library which you may use for-your use-cases, a
command-line interface is provided along with an entry-point which you may use
to download models, and translate input text as demonstrated below.

```bash
$ $ bergamot download
Getting inventory from https://translatelocally.com/models.json....Done.
Downloading and extracting cs-en-base into .../home/jerin/.local/share/lemonade/models/csen.student.base Done.
Downloading and extracting cs-en-tiny into .../home/jerin/.local/share/lemonade/models/csen.student.tiny11 Done.
Downloading and extracting en-cs-base into .../home/jerin/.local/share/lemonade/models/encs.student.base Done.
Downloading and extracting en-cs-tiny into .../home/jerin/.local/share/lemonade/models/encs.student.tiny11 Done.
Downloading and extracting en-de-base into .../home/jerin/.local/share/lemonade/models/ende.student.base Done.
Downloading and extracting en-de-tiny into .../home/jerin/.local/share/lemonade/models/ende.student.tiny11 Done.
Downloading and extracting es-en-tiny into .../home/jerin/.local/share/lemonade/models/esen.student.tiny11 Done.
Downloading and extracting en-es-tiny into .../home/jerin/.local/share/lemonade/models/enes.student.tiny11 Done.
Downloading and extracting et-en-tiny into .../home/jerin/.local/share/lemonade/models/eten.student.tiny11 Done.
Downloading and extracting en-et-tiny into .../home/jerin/.local/share/lemonade/models/enet.student.tiny11 Done.
Downloading and extracting is-en-tiny into .../home/jerin/.local/share/lemonade/models/isen.student.tiny11 Done.
Downloading and extracting nb-en-tiny into .../home/jerin/.local/share/lemonade/models/nben.student.tiny11 Done.
Downloading and extracting nn-en-tiny into .../home/jerin/.local/share/lemonade/models/nnen.student.tiny11 Done.
Downloading and extracting de-en-base into .../home/jerin/.local/share/lemonade/models/deen.student.base Done.
Downloading and extracting de-en-tiny into .../home/jerin/.local/share/lemonade/models/deen.student.tiny11 Done.
```

List available models:

```bash
$ bergamot ls
The following models are available:

    1. cs-en-base Czech-English base
    2. cs-en-tiny Czech-English tiny
    3. en-cs-base English-Czech base
    4. en-cs-tiny English-Czech tiny
    5. en-de-base English-German base
    6. en-de-tiny English-German tiny
    7. es-en-tiny Spanish-English tiny
    8. en-es-tiny English-Spanish tiny
    9. et-en-tiny Estonian-English tiny
   10. en-et-tiny English-Estonian tiny
   11. is-en-tiny Icelandic-English tiny
   12. nb-en-tiny Norwegian (Bokmal)-English tiny
   13. nn-en-tiny Norwegian (Nynorsk)-English tiny
   14. de-en-base German-English base
   15. de-en-tiny German-English tiny
```

Run a local translation to check if any issues:

```bash
$ echo "Hello World." | bergamot translate -m en-de-tiny # translate from stdin
Hallo Welt.

```

### Setting up lemonade on iBus

Inorder for the integrated GNOME entries to be populated, I have often had to kill iBus and restart the daemon. Sometimes logging out of GNOME Session and starting again is required. 

```bash
killall ibus-daemon
ibus-daemon -dRxv
```

* Go to **Settings** > **Language and Region**

![Input Method Choose](https://user-images.githubusercontent.com/727292/138954048-14f67c83-5677-4c2b-b49b-9efc68335382.png)

* Search for "lemonade", add it among input sources. If you don't see this entry, try logging out of GNOME and back in again.

![image](https://user-images.githubusercontent.com/727292/138954473-ae6c8b66-96ba-4365-a253-31c3ebb4440e.png)

You can command line verify if ibus has loaded the engine correctly by looking for it

```bash
ibus read-cache | grep "lemonade"
```
If there's output in the XML it means IBUS integration is aware of lemonade engine.

* Now on the top-right in GNOME there'll be a drop-down allowing to choose from Input methods. Choose lemonade.

![image](https://user-images.githubusercontent.com/727292/138954544-ae8d8097-af0d-4890-a747-39957ca984fb.png)


### TroubleShooting

##### How do I change language directions?

Use the UI on top-right corner in GNOME. 

![image](https://user-images.githubusercontent.com/727292/147886051-973d7647-a2c2-4f15-83ba-353244462353.png)


##### I don't have control over ibus, no idea what is happening

iBus logs are set to write at `~/.lemonade/ibus.log`, which may have some useful information. The author checks for issues by using lemonade-server and lemonade-client which uses the same underlying library (some abort which might go undetected in ibus logs)

```bash

./lemonade-server --port 1618 --max-models 4 --num-workers 4 # in one window

# in another-window
./lemonade-client --url localhost:1618 --source English --target German 

#^ You may spawn multiple clients and translate with multiple models in play.
```

##### I rebuilt the code and installed, how do I get the engine to work with new binary?

```
sudo make install
killall ibus-daemon; ibus-daemon -dRxv # Kill existing, respawn
# Choose from menu items again.
```

![image](https://user-images.githubusercontent.com/727292/138954544-ae8d8097-af0d-4890-a747-39957ca984fb.png)
