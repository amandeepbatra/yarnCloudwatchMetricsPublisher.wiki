# Problem Statement:

* EMR comes with Hadoop Yarn as Resource Manager and Hue
* The best practise when setting up the EMR cluster is to have seperate YARN queues e.g. production, non-produciton etc with fixed allocated capacity for efficient utilization of resources.
* Hue (Hadoop UI) provides us the web interface which integrates with Hadoop Resource Manager/YARN
* HUE has following limitations
1. History: Hadoop Resource Manager (in HUE) only gives us the current metrics but does not stores the history say for the yarn queue usage since yesterday It also does not support Graphs.
1. Alerting: It also does not support Alerting on these metrics say if queues are > 100% utilised for 1 hour then send a notification
* Unable to measure the cluster utilisation

# Solution:

* YARN supports Resource Manager Rest API
* It supports GET API on cluster/scheduler which gives us the used queue capacity, absolute used capacity, memory, cores in the JSON response
* Created a Python script yarnQueueConsumptionMetricsPublisher.py to curl on the URL and used JSON parser to fetch the queue names and the consumption metrics
* Pumped the metrics into Cloudwatch using put-metric-data CLI
* Created Alarms on these metrics in Cloudwatch
* Created Graphs using these metrics to the Cloudwatch Dashboard
* Yarn capacity metrics helped us measure the cluster utilization over a period of time which help us in efficient capacity planning
* Extended this solution to create yarnQueueStatesMetricsPublisher.py which publishes the no. of apps running in each of the yarn queue states to get a picture of any bottleneck in the system
