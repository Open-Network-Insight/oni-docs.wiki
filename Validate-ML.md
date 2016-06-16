[check MPI version]

[run pipeline script]

The ML component can be tested by running the ml_ops.sh script with the following syntax:

   
    [soluser@node-04]$ ./ml_ops.sh YYYYMMDD <dns/flow> <threshold for anomalous scores>

where <dns/flow> selects which data source to analyze and those events scored with probabilites below the threshold will be flagged as anomalies.

eg.

    [soluser@node-04]$ ./ml_ops.sh 20150329 dns 1e-10 


[tuning the threshold for anomaly detection]

It is important to select a good threshold for detecting anomalies. If the threshold for anomaly detection is too low, the results from the oni-ml pipeline will be empty. If the threshold for anomaly detection is too high, there will be an enormous number of events reported, too many for an analyst to interpret and possibly overwhelming the oni-oa component.

Because the right threshold can vary with workload, it can take some tweaking. However as rule of thumb, start with approximately 0.0001 * (1/N) where N is the number of network events and increase/decrease  depending on whether the returned data is too few or too many.