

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

There's a python script which uses translate-locally's json to download models into `~/.lemonade/models` and saves the json in `~/.config/lemonade/models.json`.

```bash
python3 scripts/model_manager.py fetch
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

The author is working on UI via the usual ibus. Until possible the following is the way.

Please change hardcode at the following and repeat install instructions :

https://github.com/jerinphilip/lemonade/blob/f33be84126cae91f209db67dd72f3488a934c6ad/lemonade/ibus/lemonade_engine.cpp#L84


The languages are loaded from `src`, `trg` keys in entries of https://translatelocally.com/models.json. 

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
