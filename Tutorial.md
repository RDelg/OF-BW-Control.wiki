# OF-BW-Control Tutorial

Welcome to the OpenFlow BandWidth Control tutorial.

## Pre-Requisites
* [Ryu Controller](https://github.com/osrg/ryu)
* [CPqD Switch](https://github.com/CPqD/ofsoftswitch13)
* [Mininet](https://github.com/mininet/mininet)

### Installation

First we have to install [Mininet](http://mininet.org/download/).

Mininet uses [Open vSwitch (OVS)](http://openvswitch.org/) by default, but OVS doesn't support meters, so we have to install [CPqD Switch](https://github.com/CPqD/ofsoftswitch13).

The easiest way is using the `install.sh` script in Mininet folder:

    cd  $HOME/
    mininet/util/install.sh -n3f

Optionally, we can install the most recent OVS release from the LTS series. This release supports the protocol for configuring meters using `ovs-ofctl`.

Again we are going to use the `install.sh` script:

    cd  $HOME/
    mininet/util/install.sh -V 2.3.2

Finally, we have to install Ryu Controller:

    git clone git://github.com/osrg/ryu.git 
    cd ryu; python ./setup.py install

