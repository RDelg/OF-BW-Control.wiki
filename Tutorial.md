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

Optionally, we can install the most recent OVS release from the LTS series. This release supports the protocol for configuring meters using `ovs-ofctl`:

    cd  $HOME/
    mininet/util/install.sh -V 2.3.2

Finally, we have to install Ryu Controller:

    git clone git://github.com/osrg/ryu.git 
    cd ryu; python ./setup.py install

## Using OF-BW-Control

First we have to copy the code:

    git clone https://github.com/RDelg/OF-BW-Control.git

Then we have to edit the line 25 of `Switch.py` and put the full directory of the file (you can use the command `pwd` to see it):

     with open('{Directory}/OF-BW-Control/subs.json') as data_file: 

After we run the topology with the `topo.py` script:

    sudo python topo.py

Next we run the Ryu application:

    ./ryu/bin/ryu-manager OF-BW-Control/Switch.py

Optionally we can run the `Rest.py` script instead `Switch.py`, which creates a REST API where we can view:

* The MAC table: it shows the MAC to port table using the url `{Controller IP}/mactable/{dpid}`
* The bandwidth used, allotated and requested for the registers users of the network. Url: `{Controller IP}/bandwidth/{dpid}`

Now we can check if it works doing a ping between all the hosts of Mininet with the commando `pingall` and doing some `iperf` tests between the hosts.