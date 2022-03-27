***
## Architectural overview
![Architecture for the cluster](https://github.com/FelixDryselius/DE_project/blob/master/data_for_wiki/Architecture.png)

## Intro:
This page will instruct you in how to build the following cluster. The setup is not perfected and some aspects must be initiated by hand.

### Create the VMs needed for the setup
**The driver**
* Do not add separate volumes 
* Add "default security group" and a group that exposes port [27017, 27018, 27019] (default MongoDB ports)
* Add a SSH-key so you login
* Use "small flavor", and the rest of the standard settings
* Add the configuration file [driver_config.yaml](https://github.com/FelixDryselius/DE_project/blob/master/felix_test_area/Cloud-init_files_and_more/driver_config.yaml)
* When the VM has initiated add a public IP to it so you can login

**The master**
* Add separate volumes to be able to hold data before loading it into MongoDB
* Add "default security group" and a group that exposes port [27017, 27018, 27019] (default MongoDB ports)
* Add a SSH-key so you login
* Use "small flavor", and the rest of the standard settings
* Add the configuration file [master_config.yaml](https://github.com/FelixDryselius/DE_project/blob/master/felix_test_area/Cloud-init_files_and_more/master_config.yaml)

**The worker**
* Add separate volumes, roughly 40 GB
* Add "default security group" and a group that exposes port [27017, 27018, 27019] (default MongoDB ports)
* Add a SSH-key so you login
* Use "medium flavor", with high VCPU count
* Use the rest of the standard settings
* Add the configuration file [worker_config.yaml](https://github.com/FelixDryselius/DE_project/blob/master/felix_test_area/Cloud-init_files_and_more/worker_config.yaml)

### Edit your local machines config file
On your local machine edit the `~/.ssh/config` file with the information below. This will ensure that you can login to them by just using `ssh <PUBLIC_IP>`.
 
    # Driver VM
    Host <DRIVER_VM_PUBLIC_IP>
      User ubuntu
      # modify this to match the name of your key
      IdentityFile <PATH_TO_KEY>
      # Spark master web GUI
      LocalForward 8080 <MASTER_NODE_PRIVATE_IP>:8080
      # Spark applications
      LocalForward 4040 localhost:4040
      LocalForward 4041 localhost:4041
      LocalForward 4042 localhost:4042
      LocalForward 4043 localhost:4043
      LocalForward 4044 localhost:4044
      LocalForward 4045 localhost:4045
      LocalForward 4046 localhost:4046
      LocalForward 4047 localhost:4047
      LocalForward 4048 localhost:4048
      LocalForward 4049 localhost:4049
      LocalForward 4050 localhost:4050
      LocalForward 4051 localhost:4051
      LocalForward 4052 localhost:4052
      LocalForward 4053 localhost:4053
      LocalForward 4054 localhost:4054
      LocalForward 4055 localhost:4055
      LocalForward 4056 localhost:4056
      LocalForward 4057 localhost:4057
      LocalForward 4058 localhost:4058
      LocalForward 4059 localhost:4059
      LocalForward 4060 localhost:4060


### Creating access with SSH
Edit the [host file](https://github.com/FelixDryselius/DE_project/blob/master/felix_test_area/hosts) in this repo so that the IP addresses corresponds to your IP addresses.

Send this file to the driver using your private key and move it to /etc/hosts using `sudo mv ~/hosts /etc/hosts`



Send the `init_and_install_spark.sh` file to your VMs and then run the code to install everything that is needed (this might take a while). If you want to know how the `init_and_install_spark.sh` file works, please see the comments in it.

Link to [`init_and_install_spark.sh`](https://github.com/FelixDryselius/DE_project/blob/felix/felix_test_area/init_and_install_spark.sh)

On your local machine run the following command to transfer the `init_and_install_spark.sh` file to your VMs using:

`scp -i <PATH_TO_KEY> <SOURCE_OF_FILE> ubuntu@<PUBLIC_IP_OF_VM>:~/`

Then log in to your VMs and run the script using:

`. init_and_install_spark.sh`

### Step 4
On your master VM you have to add some configuration. Do this by running the following code (replace with your IP):

    touch /opt/spark/conf/spark-env.sh
    echo "SPARK_MASTER_HOST=<SPARK_MASTER_PRIVATE_IP>" >> /opt/spark/conf/spark-env.sh

### Step 5
Login to your master node VM and start the Spark master by typing:

    start-master.sh

Then, login to your worker node VM and start the Spark worker by typing (replace with your IP):

    start-worker.sh spark://<MASTER_NODE_PRIVATE_IP>:7077

You should now be able to go to a browser in your local machine and type **localhost:8080** and you should see the cluster with one worker attached.
