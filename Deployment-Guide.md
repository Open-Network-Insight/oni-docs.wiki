**Purpose and Audience**

The deployment section provides a summarized view of the installation and recommended locations. The intended audience is the person responsible for leading the install.

**Component Distribution**

There are three components to the Open Network Insight solution:

* **Ingest** – binary files are captured or transferred onto the Hadoop cluster, where they are transformed and loaded into solution data stores
* **Machine Learning** – machine learning algorithms are used to add additional learning information to the ingest data, which is used to filter and sort raw data.
* **Operational Analytics** – data output from the machine learning component that is augmented with context (example, geographic data) and heuristics, then available to the user for interacting with it.

While in a development or test scenario all of the components can be installed on the same server, the recommended configuration in production is to map the components to specific server roles in a Hadoop cluster.

| Component             | Node/Key Role |
| ----------------------|:-----------------------------------------------:|
| Ingest                | Edge Server (Gateway)                           |
| Machine Learning      | YARN Node Manager (Gateway)                     |
| Operational Analytics | Node with Cloudera Manager / Hue (Gateway)      |

During the install, each of the three components installs in the /home/<sol-user>/ folder in the appropriate node. This will require the creation of the solution user on each node.

_**Ingest**_

Six subcomponents install on the edge server:

* nfdump (http://nfdump.sourceforge.net/): a set of utilities for capturing and decoding flow data.
* tshark: (packet only) a CLI component of wireshark (https://www.wireshark.org/) for decoding packet data
* rabbitMQ – message queueing framework
* ingest workflow – bash script or Oozie workflow
* ingest master and workers – python code for data ingest
* ingest directory structure – local file system

There are also required changes to the Hadoop configuration:

* create HDFS path for binary data
* create HDFS path for Hive tables
* create solution Hive tables(staging, search)

_**Machine Learning (ML)**_

There are multiple sub-components installed in each DataNode / NodeManager used for the solution:

* Scala scripts to run spark pre- and post-processing jobs
* Python scripts used for local transformation
* Algorithm code written in C/C++
* MPI (Message Passing Interface) libraries – used to parallelize algorithm code
* ML workflow – bash script
* ML directory structure on local file system

Some changes are required on the Hadoop Cluster as well:

* Spark configuration settings will need to be reviewed or modified
* YARN configuration settings will need to be reviewed or modified
* Directory structure for machine learning data

_**Operational Analytics (OA)**_

Multiple subcomponents are required for installation on the Cloudera Manager/Hue server:
* Jupyter – provides a server for static html and JavaScript, as well as Jupyter notebooks, the key interface and the Hadoop cluster
* matplotlib (optional) – provides rich charting and plotting within Jupyter notebooks
* D3js and other JavaScript libraries – provide dynamic behavior and interactivity in the user
* interface
* Solution code – static html, JavaScript, and Jupyter notebooks used to access the operational
* analytics and information about the system
* Ops directory structure on the local file system

Some changes may be required on the Hadoop Cluster as well:

* YARN configuration settings will need to be reviewed or modified (for Hive query optimization).

Because the top-level components of the solution can be used independently or together, we recommend the following approach to installation. For each component (ingest, machine learning, operational analytics):

* Identify deployment target nodes
* Install prerequisites on local file system
* Install solution component on local file system
* Make configuration/installation changes to Hadoop
* Validate and Test