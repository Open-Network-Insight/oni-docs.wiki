[check MPI version]

[run pipeline script]

The ML component can be tested by running the ml_ops.sh script with the following syntax:

   
    [soluser@node-04]$ ./ml_ops.sh YYYYMMDD <dns/flow> <threshold for anomalous scores>

where <dns/flow> selects which data source to analyze and those events scored with probabilites below the threshold will be flagged as anomalies.

eg.

    [soluser@node-04]$ ./ml_ops.sh 20150329 dns 1e-10 for anomalous scores>


