*A prototype of dunedaq running in a kubernetes cluster*

## Getting started
Log on to a np04 cluster and run:
```
mkdir -p $HOME/.kube
cp -i /nfs/home/np04daq/np04-kubernetes/config $HOME/.kube/config
```

### Setup the nightly/release
Following this information at this [link](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools/#creating-a-work-area).
For example
```sh
mkdir dunedaq-k8s
cd dunedaq-k8s
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
dbt-create -c -n N22-06-27 swdir
```

### Clone pocket, daqconf and nanorc's k8s
Note that `pocket` and `nanorc` need no be in sourcecode!
```sh
# cd dunedaq-k8s
source ~np04daq/bin/web_proxy.sh -p
cd swdir/sourcecode
git clone https://github.com/DUNE-DAQ/daqconf.git -b plasorak/k8s-config
cd ../
dbt-workarea-env
dbt-build
git clone https://github.com/DUNE-DAQ/nanorc.git -b plasorak/pvc-dataflow
cd nanorc
pip install .
cd ../
git clone https://github.com/DUNE-DAQ/pocket.git
```
It is worth mentioning that the `dbt-workarea-env` command will set up spack, which is the DAQ build system. This makes some alterations to a low-level library in `LD_LIBRARY_PATH`, which can cause some utilities like `ssh`, `nano` and `htop` to not work (you would get a segfault when running them). To fix this, run `LD_LIBRARY_PATH=/lib64 [PROGRAM_NAME]`: this will manually reset the path to what it was before spack was set up. However, this should not be required in order to run any of the commands on this page.

### Build a `daq_app` image and distribute it
NOTE: You need to be on `np04-srv-{015,016,026}` for this to work, if you are not, setup the daqenv above from above in the usual way):
```sh
# cd dunedaq-k8s
cd pocket/images/daq_application/daq_area_cvmfs/
./build_docker_image username-image-name
```
You should change `username-image-name` to something appropriate containing your username.
If you get an error message that starts with "Got permission denied while trying to connect to the docker daemon socket", then it is likely that your account is not in the docker group (this can be checked with `groups`). You can ask to be added in #np04-sysadmin, on the DUNE slack workspace.

After that, you should be able to see your image:
```sh
docker images
REPOSITORY                 TAG          IMAGE ID       CREATED        SIZE
...
username-image-name        N22-06-27    3e53688480dc   9 hours ago    1.79GB
...
```

Next, login to the local docker image repository (you'll only ever need to do that once):
```sh
docker login np04docker.cern.ch
```
Username is `np04daq` and password is available upon request to Pierre Lasorak or Bonnie King.

You need to then push the image to the NP04 local images repo:
```sh
./harbor_push username-image-name:N22-06-27
```

And that's it!

Note: if the instructions after `docker login` didn't work, you can always do it manually:
```sh
docker save --output username-image-name-N22-06-27.tar username-image-name:N22-06-27
```
That command will create a tar file with the image. Next, you need to `ssh` on `np04-srv-016` and `np04-srv-026` (and `np04-srv-015` if you are not already on it) and `cd` where the tar file is and do:
```sh
docker load --input username-image-name-N22-06-27.tar
```
and check that docker images is correct (you can check size, and, I've just realised, the `IMAGE ID`):
```sh
docker images
REPOSITORY                 TAG             IMAGE ID       CREATED        SIZE
username-image-name        N22-06-27   3e53688480dc   9 hours ago    1.79GB
...
```

### Generate a configuration
```sh
cd ../../../../ # go back to swdir
mkdir runarea
cd runarea
daqconf_multiru_gen --use-k8s --image np04docker.cern.ch/dunedaq-local/username-image-name:N22-06-27 --output-path raw-data-storage --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq
```
If you didn't manage to upload the image on the repository, you should do:
```
daqconf_multiru_gen --use-k8s --image username-image-name:N22-06-27 --output-path raw-data-storage --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq
```

In the example above, you should rename `np04docker.cern.ch/dunedaq-local/username-image-name:N22-06-27` or `username-image-name:N22-06-27` to whichever image name you have generated.

### Run nanorc
... after unsetting the proxy.
```sh
source ~np04daq/bin/web_proxy.sh -u
nanorc --pm k8s://np04-srv-015:31000 daq partition-name
nanorc> [...]
nanorc> boot
nanorc> init
nanorc> [...]
```


## K8s dashboard, logs and monitoring
### K8s dashboard
Hop on http://np04-srv-015:31001/ (after setting up web SOCKS proxy to `lxplus` if you are not physically at CERN) to check the status of the cluster. Note you will need to select the partition you fed at `boot`. You'll be able to see if the pods are running or not, and where.

### Log on a node (for whatever reason)
From `np04-srv-015` do:
```
kubectl exec -n partition-name --stdin --tty dataflow0 -- /bin/bash
```
to log on the pod which run the dataflow app. The app runs in `/dunedaq/run` (which is where the data file will be too in this particular example).

### Logs
To get the log, open a new terminal window on `np04-srv-015`, on which k8s is already installed, and do:

```sh
$ kubectl get pods -n partition-name
```

Note: `partition-name` is given as a parameter to the nanorc command.
```sh
$ kubectl get pods -n partition-name
NAME        READY   STATUS    RESTARTS   AGE
dataflow0   1/1     Running   0          66s
...
```
And you can use the pod name with the `kubectl logs` command:
```sh
$ kubectl logs dataflow0 -n partition-name
```

If by any "chance" something terrible happened with your pod and it core dumped for example, the k8s may either try to restart it, or give up. You can still view the stdout/stderr logs by doing:

```sh
$ kubectl logs dataflow0 -n partition-name --previous
```

### Monitoring and Grafana
Go to http://np04-srv-009:3000/ and select your partition on the left.

## Caveat list by decreasing order of importance:
 - labelling/affinity to assign pod: readout app is assigned to the node supplied by daqconf (unless that host is `localhost`); other apps have anti-affinity with readout app, which means they won't run on the same node.

## "Feature" list:
 - For now the output data files will appear on the `/data?/pvc-XXX` during the run, and after the run they are moved in their corresponding `/data` folder.
 - `daq_apps` live in pod (not deployment), with k8s pod restart policy of "Never".
 - mounts `cvmfs` in the pod (`dunedaq` and `dunedaq-development` if the image has a version that resembles nightly, i.e. starts with N).
 - ... Many more to discover...