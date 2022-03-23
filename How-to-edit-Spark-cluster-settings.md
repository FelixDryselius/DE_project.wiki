## How to edit the spark cluster settings

In order to edit the Spark cluster you need to know about two config files. They can be found on __both__ the workers and the Spark master and the are located under: 

`/usr/local/spark/conf/`

### The "workers" file
`/usr/local/spark/conf/workers`

This file is only relevant on the master node and this file tells Spark what worker nodes to start. Add either `worker1`, `worker2`, or both to start either worker1, worker2, or both.


### The "environment" file
`/usr/local/spark/conf/spark-env.sh`

This one sets a lot of features for the spark cluster and is very important. The file is based on a template so it's easy to see what you can add. __NOTE__ that this file affects the local machine so change it accordingly by being on the right VM.

To add a setting change it accordingly. 
Below is an example of how to set how many cores are available for the local worker, for example change


    ...
    # - SPARK_WORKER_CORES, to set the number of cores to use on this machine
    ...

To:

    ...
    SPARK_WORKER_CORES=1
    ...

To set the number of cores available for the machine. This serting must be changed to enable scalability test.