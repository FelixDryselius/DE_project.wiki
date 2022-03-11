
***
## Intro and architectural overview
This is a non-optimized cluster that requires you to assign public IPs (floating IP) to both the master and the worker, furthermore the VMs will be initialized by hand and you have to update them both manually. 

### Step 1
Create two VMs, 
* Do not add separate volumes 
* Use "small flavor", "default security group", and the rest of the standard settings
* Assign both of them floating IPs

### Step 2
On your local machine edit the `~/.ssh/config` file with the information below. This will ensure that you can login to them by just using `ssh <PUBLIC_IP>`.

    # Your master node
    Host <MASTER_NODE_PUBLIC_IP>
      User ubuntu
      \# modify this to match the name of your key
      IdentityFile <PATH_TO_KEY>
      \# Spark master web GUI
      LocalForward 8080 <MASTER_NODE_PRIVATE_IP>:8080
  
    # Your worker node
    Host <WORKER_NODE_PUBLIC_IP>
      User ubuntu
      IdentityFile <PATH_TO_KEY>

### Step 3
Send the `init_and_install_spark.sh` file to your VMs and then run the code to install everything that is needed (this might take a while). If you want to know how the `init_and_install_spark.sh` file works, please see the comments in it.

Link to [`init_and_install_spark.sh`](https://github.com/FelixDryselius/DE_project/blob/felix/felix_test_area/init_and_install_spark.sh)

On your local machine run the following command to transfer the `init_and_install_spark.sh` file to your VMs:
`scp -i <PATH_TO_KEY> <SOURCE_OF_FILE> ubuntu@<PUBLIC_IP_OF_VM>:~/`

Log in to them and run the script using:

`. init_and_install_spark.sh`

### Step 4
On your master VM you have to add some configuration. Do this by running the following code:

    touch /opt/spark/conf/spark-env.sh
    echo "SPARK_MASTER_HOST=<SPARK_MASTER_PRIVATE_IP>" >> /opt/spark/conf/spark-env.sh
