*A prototype of dunedaq running in a kubernetes (kind) cluster*

BEWARE: At least one step of these instructions require sudo rights, specifically the firewall configuration.

## Getting started

```sh
mkdir pocket-daq
cd pocket-daq
POCKDAQDIR=$PWD
```

## Prepare a daq workarea with modified `restcmd`
This version of `restcmd` allows sending the command notification to a different host from the sender.
```sh
cd $POCKDAQDIR
source  /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt dunedaq-v2.8.0
dbt-create.sh dunedaq-v2.8.0 dunedaq-k8s
cd dunedaq-k8s
cd sourcecode
git clone https://github.com/DUNE-DAQ/restcmd.git -b thea/k8s
cd ..
dbt-workarea-env
dbt-build.sh
```

## Install nanorc
(for later use)
This version of `nanorc` is modified to interface to the `kind` control plane to manage the daq processes.
```sh
pip install -U https://github.com/DUNE-DAQ/nanorc/archive/thea/k8s.tar.gz
```


## Create the daq_application docker image
```sh
# Back to `pocket-daq`
cd $POCKDAQDIR
git clone https://github.com/DUNE-DAQ/pocket.git -b thea/daq_application

cd pocket/images/daq_application/cvmfs_import

# Builds a docker image importing the `dunedaq-k8s` dbt work area
./build.sh ../../../../dunedaq-k8s

```
Now the image `pocket-daq:v0.1.0` image should have been created.
Time to start the cluster....

```sh
# Start the cluster
cd $POCKDAQDIR/pocket
SERVICES=opmon,ers make setup.local

## Make your shell use binaries (`kubectl`, ...) that pocket ships with
eval $(make env)

# Load the new docker image into the cluster registry
kind load docker-image pocket-daq-cvmfs:v0.1.0 --name pocketdune
```

*NOTE 1*: The `pocket-daq` image needs to be reloaded every time the cluster is restarted.  
*NOTE 2*: don't forget to initialize the `ers` database before moving on. Navigate to the ERS address - `http://<pocket hostname>:30080` - in a web browser, click "Apply Migrations", then reload.

## Networking

If a firewall is running, it needs to be tweaked to allow the daq apps to report status changes back to `nanorc`

Use `docker network ls` to find the network named `kind`
```txt
--(~)--> docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
71246ea5c5d7        bridge              bridge              local
24580441c323        host                host                local
7fa13261749f        kind                bridge              local
3e5da2d00bba        none                null                local
```

The `ID` should match a bridge network interface on the host called something like `br-<id>` in `ifconfig`.
Find it and use the following command to put it in the trusted zone.

```sh
sudo firewall-cmd --permanent --zone=trusted --change-interface=br-7fa13261749f
sudo firewall-cmd --reload
```

If firewalld is not running, the above command is not needed.

## Generate a mdapp configuration

```sh
cd $POCKDAQDIR/dunedaq-k8s
python -m minidaqapp.nanorc.mdapp_multiru_gen mdapp_4proc
```

and tweak the `boot.json` environment section to point `erskafka` to the right place and set the partition name.

```json
    "env": {
        "DUNEDAQ_ERS_DEBUG_LEVEL": "getenv:-1",
        "DUNEDAQ_ERS_ERROR": "erstrace,throttle,lstdout,erskafka(kafka-svc.kafka-kraft:9092)",
        "DUNEDAQ_ERS_FATAL": "erstrace,lstdout,erskafka(kafka-svc.kafka-kraft:9092)",
        "DUNEDAQ_ERS_INFO": "erstrace,throttle,lstdout,erskafka(kafka-svc.kafka-kraft:9092)",
        "DUNEDAQ_ERS_STREAM_LIBS": "erskafka",
        "DUNEDAQ_ERS_VERBOSITY_LEVEL": "getenv:1",
        "DUNEDAQ_ERS_WARNING": "erstrace,throttle,lstdout,erskafka(kafka-svc.kafka-kraft:9092)",
    },
```

## FINALLY

`nanorc mdapp_4proc`

```
shonky rc> boot -p my-partition
[17:03:34] INFO     Resolving the kind gateway
           INFO     kind network gateway: 172.19.0.1
           INFO     Creating p0 namespace
           INFO     Creating p0:dataflow daq application (port: 3333)
           INFO     Creating p0:hsi daq application (port: 3333)
           INFO     Creating p0:ruemu0 daq application (port: 3333)
           INFO     Creating p0:trigger daq application (port: 3333)
           INFO     Creating nanorc responder service p0:nanorc for 172.19.0.1:56789
           INFO     Creating nanorc responder endpoint
                                 Apps
┏━━━━━━━━━━┳━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━┓
┃ name     ┃ host        ┃ alive ┃ pings ┃ last cmd ┃ last succ. cmd ┃
┡━━━━━━━━━━╇━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━┩
│ dataflow │ dataflow.p0 │ True  │ False │ None     │ None           │
│ hsi      │ hsi.p0      │ True  │ False │ None     │ None           │
│ ruemu0   │ ruemu0.p0   │ True  │ False │ None     │ None           │
│ trigger  │ trigger.p0  │ True  │ False │ None     │ None           │
└──────────┴─────────────┴───────┴───────┴──────────┴────────────────┘
```

The pods will take some time to come up. `nanorc` queries the control plane and waits for the application to open the command port (3333).
The scheduling of the applications can be followed on the pocket dashboard at `http://localhost:31001`.

After a while, status should report...
```
                                 Apps
┏━━━━━━━━━━┳━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━┓
┃ name     ┃ host        ┃ alive ┃ pings ┃ last cmd ┃ last succ. cmd ┃
┡━━━━━━━━━━╇━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━┩
│ dataflow │ dataflow.p0 │ True  │ True  │ None     │ None           │
│ hsi      │ hsi.p0      │ True  │ True  │ None     │ None           │
│ ruemu0   │ ruemu0.p0   │ True  │ True  │ None     │ None           │
│ trigger  │ trigger.p0  │ True  │ True  │ None     │ None           │
└──────────┴─────────────┴───────┴───────┴──────────┴────────────────┘
```

At that point `init` can be issued.

At that point a few informational `ers` issues should appear on both Grafana and the ERS issue collector.

*Note*: don't forget to set the correct partition name in the dunedaq grafana dashboard to be able to see the ers issue flowing in.

## Destroying the cluster

To destroy when you are finished, run 

```bash
$ make destroy.local
```

This will delete the cluster entirely, along with any state.