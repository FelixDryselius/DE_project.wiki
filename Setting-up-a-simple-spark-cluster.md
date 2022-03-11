## A guide on how to create a basic spark cluster

## Intro and architectural overview
This is a non-optimized cluster that requires you to assign public IPs (floating IP) to both the master and the worker, furthermore the VMs will be initialized by hand and you have to update them both manually. 

### Step 1
Create two VMs, 
* Do not add separate volumes 
* Use "small flavor", "default security group", and the rest of the standard settings
* Assign both of them floating IPs

### Step 2
On your local machine edit the ~/.ssh/config file with the following information:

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