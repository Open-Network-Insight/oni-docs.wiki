[check ipython version]

[start ipython, open demo data link]

    [soluser@edge-server]$ cd ipython
    $ ./runIpython.sh


Open the link http://_server-ip_:8889/files/vast/index_sconnects.html
_**You should see the Suspicious Connects Analyst View, based on the demo data.**_


Vaidate OA - DNS
=======
You can test DNS Operational Analytics with the following command:

	[soluser@edge-server]$ cd ipython/dns/
	[soluser@edge-server]$ python dns_oa.py -d YYYYMMDD -o HH -i <dns ipython location > -l <records limit>
i.e.

	[soluser@edge-server]$ python dns_oa.py -d 20151114 -o 00 -l /home/duxbury/ipython/dns -l 500

**Parameters**

 - d: The date of result data - result from machine learning - you need to process. Format should be Year (4 digits), Month (2 digits) and Day (2 digits). If there is no data for the particular date dns_oa.py will just exit with message "No data found".
 - o: The data hour you need to process. Format should be 24 hrs format and it should be always 2 digits. i.e. 00, 08, 12, 22, etc.
 - i: The absolute path for the location of ipython notebooks for DNS. Usually this folder should be under ipython/dns. Notice there is no slash at the end of the parameter. 
 - l: The number of records from machine learning results file you want to process and send to the next stage. This data will be saved into a new file, nothing gets deleted from source.
 - h: Show help.
