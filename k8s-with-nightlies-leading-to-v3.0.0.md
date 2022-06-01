*A prototype of dunedaq running in a kubernetes cluster*

## Getting started
Log on `np04-srv-015` and run:
```
mkdir -p $HOME/.kube
cp -i /nfs/home/np04daq/np04-kubernetes/config $HOME/.kube/config
```

### Setup the nightly
You should use UPS build:
```sh
mkdir dunedaq-k8s
cd dunedaq-k8s
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
dbt-create -c -n N22-05-25-cs8 swdir
```
### Clone pocket, daqconf and nanorc's k8s
Note that `pocket` and `nanorc` need no be in sourcecode!
```sh
# cd dunedaq-k8s
source ~np04daq/bin/web_proxy.sh -p
cd swdir/sourcecode
git clone https://github.com/DUNE-DAQ/daqconf.git -b plasorak/k8s
cd ../
dbt-workarea-env
dbt-build
git clone https://github.com/DUNE-DAQ/nanorc.git -b plasorak/k8s-np04-cluster
cd nanorc
pip install .
cd ../
git clone https://github.com/DUNE-DAQ/pocket.git
```

### Build a `daq_app` image and distribute it
```sh
# cd dunedaq-k8s
cd pocket/images/daq_application/daq_area_cvmfs/
./build.sh ../../../../ # this path is the location of dunedaq-k8s/swdir
```
After that, you should be able to see your image:
```sh
docker images
REPOSITORY                   TAG             IMAGE ID       CREATED        SIZE
pocket-daq-area-cvmfs        N22-05-25-cs8   3e53688480dc   9 hours ago    1.79GB
...
```

Next, login to the local docker image repository:
```sh
docker login np04docker.cern.ch
```
Username is `np04daq` and password is available upon request to Pierre Lasorak.

You need to then tag the image so that it will use the local image repo:
```sh
docker tag pocket-daq-area-cvmfs:N22-05-25-cs8 np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-27-cs8
docker push np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-27-cs8
```

And that's it!

Note: if the instructions after `docker login` didn't work, you can always do it manually:
```sh
docker save --output pocket-daq-area-cvmfs_N22-05-25-cs8.tar pocket-daq-area-cvmfs:N22-05-25-cs8
```
That command will create a tar file with the image. Next, you need to `ssh` on `np04-srv-016` and `np04-srv-026`  (and `np04-srv-015` if you are not already on it) and `cd` where the tar file is and do:
```sh
docker load --input pocket-daq-area-cvmfs_N22-05-25-cs8.tar
```
and check that docker images is correct (you can check size, and, I've just realised, the `IMAGE ID`):
```sh
docker images
REPOSITORY                   TAG             IMAGE ID       CREATED        SIZE
pocket-daq-area-cvmfs        N22-05-25-cs8   3e53688480dc   9 hours ago    1.79GB
...
```

### Generate a configuration
```sh
cd ../../../../ # go back to swdir
mkdir runarea
cd runarea
daqconf_multiru_gen --image  np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-25-cs8 --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq
```
If you didn't manage to upload the image on the repository, you should do:
```
daqconf_multiru_gen --image  pocket-daq-area-cvmfs:N22-05-25-cs8 --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq
```

In the example above, you should rename `np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-25-cs8` or `pocket-daq-area-cvmfs:N22-05-25-cs8` to whichever image name you have generated.

### Run nanorc
... after unsetting the proxy.
```sh
source ~np04daq/bin/web_proxy.sh -u
nanorc --pm k8s://np04-srv-015:31000 daq
nanorc> [...]
nanorc> boot partition-name
nanorc> init
nanorc> [...]
```


## K8s dashboard, logs and monitoring
### K8s dashboard
Hop on http://np04-srv-015:31001/ (after setting up web SOCKS proxy to `lxplus` if you are not physically at CERN) to check the status of the cluster. Note you will need to select the partition you fed at `boot`. You'll be able to see if the pods are running or not, and where.

### Log on a node (for whatever reason)
From `np04-srv-015` do:
```
kubectl exec -n plasorak --stdin --tty dataflow0 -- /bin/bash
```
to log on the pod which run the dataflow app. The app runs in `/dunedaq/run` (which is where the data file will be too in this particular example).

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
 - labelling/affinity to assign pod: readout app is assigned to the node supplied by daqconf (unless that host is `localhost`); other apps have anti-affinity with readout app, which means they won't run on the same node.
 - seems to only work if nanorc runs on `np04-srv-015` (sigh, I've fixed this so many times).
 - image generation doesn't work with `spack` builds.


## "Feature" list:
 - For now the output data file won't appear on the host, they are found in `/dunedaq/run` of the pod in which dataflow runs.
 - `daq_apps` live in pod (not deployment), with k8s pod restart policy of "Never".
 - mounts `cvmfs` in the pod (`dunedaq` and `dunedaq-development` if the image has a version that resembles nightly, i.e. starts with N).
 - `boot.json` was changed, because `k8s` won't allow variable expension with curly brackets, it only work with parenthesis, which of course doesn't work with `sshpm`... So now, nanorc is in charge of *all* variable expension.
 - ... Many more to discover...