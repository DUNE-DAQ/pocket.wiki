*A prototype of dunedaq running in a kubernetes cluster*

## Getting started
Log on `np04-srv-015` and run:
```
$ mkdir -p $HOME/.kube
$ cp -i /nfs/home/np04daq/np04-kubernetes/config $HOME/.kube/config
```

### Setup the nightly
You should use dbt:
```sh
$ mkdir dunedaq-k8s
$ cd dunedaq-k8s
$ source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
$ setup_dbt dunedaq-v2.11.0-cs8 # or whatever latest is
$ dbt-create.py -c -n N22-05-25-cs8 swdir
```
### Clone pocket, daqconf and nanorc's k8s
Note that `pocket` and `nanorc` need no be in sourcecode!
```sh
# cd dunedaq-k8s
$ source ~np04daq/bin/web_proxy.sh
$ cd swdir/sourcecode
$ git clone https://github.com/DUNE-DAQ/daqconf.git -b plasorak/k8s
$ cd ../
$ dbt-workarea-env
$ dbt-build.py
$ git clone https://github.com/DUNE-DAQ/nanorc.git -b plasorak/k8s-np04-cluster
$ cd nanorc
$ pip install .
$ cd ../
$ git clone https://github.com/DUNE-DAQ/pocket.git # we just want develop
```

### Build a `daq_app` image and "distribute" it
```sh
# cd dunedaq-k8s
$ cd pocket/images/daq_application/daq_area_cvmfs/
$ ./build.sh ../../../../ # this path is the location of dunedaq-k8s/swdir
```
After that, you should be able to see your image:
```sh
$ docker images
REPOSITORY                                              TAG             IMAGE ID       CREATED        SIZE
pocket-daq-area-cvmfs                                   N22-05-24-cs8   3e53688480dc   9 hours ago    1.79GB
...
```
Note the instructions here are *temporary* before I understand how to use the registry:
```sh
$ docker save --output pocket-daq-area-cvmfs_N22-05-24-cs8.tar pocket-daq-area-cvmfs:N22-05-24-cs8
```
That command will create a tar file with the image. Next, you need to `ssh` on `np04-srv-016` and `np04-srv-026`  (and `np04-srv-015` if you are not already on it) and `cd` where the tar file is and do:
```sh
$ docker load --input pocket-daq-area-cvmfs_N22-05-24-cs8.tar
```
and check that docker images is correct (you can check size, and, I've just realised, the `IMAGE ID`):
```sh
$ docker images
REPOSITORY                                              TAG             IMAGE ID       CREATED        SIZE
pocket-daq-area-cvmfs                                   N22-05-24-cs8   3e53688480dc   9 hours ago    1.79GB
...
```

### Generate a configuration
```sh
# cd dunedaq-k8s
$ mkdir runarea
$ cd runarea
$ daqconf_multiru_gen --image  pocket-daq-area-cvmfs:N22-05-24-cs8 --ers-impl cern --opmon-impl cern daq
```
Where you should rename `pocket-daq-area-cvmfs:N22-05-24-cs8` to whichever image name you have generated.

Then, add some novel data to run on:
```sh
$ curl -o frames.bin -O https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download
```

### Run nanorc
... after unsetting the proxy.
```sh
$ source ~np04daq/bin/web_proxy.sh -u
$ nanorc --pm k8s://np04-srv-015:31000 daq
nanorc> [...]
nanorc> boot partition-name
nanorc> init
nanorc> [...]
```
## K8s dashboard, logs and monitoring
### K8s dashboard
Hop on http://np04-srv-015:31001/ (after setting up web SOCKS proxy to `lxplus` if you are not physically at CERN) to check the status of the cluster. Note you will need to select the partition you fed at `boot`. You'll be able to see if the pods are running or not, and where.

### Logs
To get the log, open a new terminal window on `np04-srv-015`, on which k8s is already installed, and do:

```sh
$ kubectl get pods -n partition-name
```

Note: `partition-name` is given as a parameter to the nanorc boot command: `boot partition-name`.
For example, when `partition-name` is "plasorak":
```sh
$ kubectl get pods -n plasorak
NAME        READY   STATUS    RESTARTS   AGE
dataflow0   1/1     Running   0          66s
...
```
And you can use the pod name with the `kubectl logs` command:
```sh
$ kubectl logs dataflow0 -n plasorak
```

If by any "chance" something terrible happened with your pod and it core dumped for example, the k8s may either try to restart it, or give up. You can still view the log by doing:

```sh
$ kubectl logs dataflow0 -n plasorak --previous
```

### Monitoring and Grafana
Go to http://np04-srv-009:3000/ and select your partition on the left.

## Caveat list by decreasing order of importance:
 - labelling/afinity to assign pod to node needs to be decided.
 - should use the image registry from Bonnie.
 - seems to only work if nanorc runs on `np04-srv-015` (sigh, I've fixed this so many times).
 - image generation doesn't work with `spack` builds.


## "Feature" list:
 - `daq_apps` live in pod (not deployment), but I think k8s still restarts them (there is probably a way for k8s to enforce it doesn't retry).
 - mounts `cvmfs` in the pod (`dunedaq` and `dunedaq-development` if the image has a version that resembles nightly, i.e. starts with N).
 - `daqconf` now transforms `--data-file` and `--output` to **absolute** path, and provides a list of `mount_dirs` into `boot.json`
 - iomanager connections configuration is more complicated than anticipated (incoming connections are not `0.0.0.0`, and unfortunately, this looks more complicated to implement than what I'd want).
 - `boot.json` was changed, because `k8s` won't allow variable expension with curly brackets, it only work with parenthesis, which of course doesn't work with `sshpm`... So now, nanorc is in charge of *all* variable expension.
 - ... Many more to discover...