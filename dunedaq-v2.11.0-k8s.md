*A prototype of dunedaq running in a kubernetes cluster*

## Getting started
Log on `np04-srv-015:`

```sh
mkdir dunedaq-k8s
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt dunedaq-v2.11.0-cs8
dbt-create.py dunedaq-v2.10.0-cs8 swdir
cd swdir/sourcecode
git clone https://github.com/DUNE-DAQ/restcmd.git
cd ../
git clone git@github.com:DUNE-DAQ/nanorc.git -b plasorak/k8s-dunedaq-v2.11.0
cd nanorc
pip install .
cd ../
mkdir runarea
daqconf_multiru_gen daq
curl -o frames.bin -O https://cernbox.cern.ch/index.php/s/7qNnuxD8igDOVJT/download
nanorc --pm k8s://np04-srv-015:31000 daq
[...]
boot partition-name
init
[...]
```

Potentially needed if software needs to be changed:
```
git clone git@github.com:DUNE-DAQ/pocket.git
cd pocket/images/daq_application/daq_area_cvmfs
```


### Logs
We all love application logs, here is how to get them:
First, open a new terminal window on the same host, then go to the pocket directory and do:
```sh
eval $(make env)
```
Now you have k8s in your PATH, so you can do:
`kubectl get pods -n <partition_name>`

Note: partition_name can be given as a parameter to the nanorc boot command: `boot --partition <partition_name>` and the default partition name seems to currently be "user-dunedaq"  The partition_name is used to create a namespace during the boot process.

For example, when partition_name is "user-dunedaq":
```sh
kubectl get pods -n user-dunedaq
NAME                         READY   STATUS    RESTARTS   AGE
dataflow0-84d77d48c9-mcbq9   1/1     Running   0          66s
...
```
And you can use the pod name with the `kubectl logs` command:
```sh
kubectl logs dataflow0-84d77d48c9-mcbq9 -n user-dunedaq
```
