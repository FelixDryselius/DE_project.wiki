## How to tart and stop the cluster 

There are scripts that can start and stop the Spark cluster from the master VM in the following folder `/usr/local/spark/sbin/`

To stop the cluster just run `stop-all.sh`

To start the cluster (the number of workers are set in `/usr/local/spark/conf/workers`) just run `start-all.sh`