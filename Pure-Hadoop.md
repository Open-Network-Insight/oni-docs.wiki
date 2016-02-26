Open Network Insight can be installed on a new or existing Hadoop cluster, its components viewed as services and distributed according to common roles in the cluster. One approach, based on the [recommended deployment of CDH](http://blog.cloudera.com/blog/2015/01/how-to-deploy-apache-hadoop-clusters-like-a-boss/), is in the diagram below.

This approach is recommended for customers with a dedicated cluster for use of the solution or a security data lake; it takes advantage of existing investment in hardware and software. The disadvantage of this approach is that it does require the installation of software on Hadoop nodes not managed by systems like Cloudera Manager.

![Pure Hadoop](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/pure_hadoop.png)

In the Pure Hadoop deployment scenario, the ingest component is run on an edge node, which is an expected use of this role. Installation of some non-Hadoop software is required for the ingest component. The Operational Analytics run on a node intended for browser-based management and user applications, so that all user interfaces are located on a node or nodes with the same role. The Machine Learning (ML) component installs on nodes in a worker role, as the resource management for an ML pipeline is similar for functions inside and outside Hadoop.

Although both of these deployment options are both validated and supported, additional scenarios that combine these approaches are certainly possible.