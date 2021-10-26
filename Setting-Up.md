

Clone the repository

```bash
git clone https://github.com/jerinphilip/lemonade
cd lemonade && git submodule update --init --recursive

apt-get install libboost-all-dev libssl-dev  # todo remove
apt-get install libglib2.0-dev libibus-1.0-dev # this is required.


mkdir build
cd build
cmake .. \
    -DCMAKE_INSTALL_PREFIX=../dist \
    -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache 

make install # this will install an xml file to /usr/share/ibus/component/lemonade.xml 
             # rest of the binaries/libs needn't pollute /usr/*
```