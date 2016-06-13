On the UI node (similar to node with Cloudera Manager, Hue) copy the oni-oa.tar.gz to the /home/<solution-user>/ directory.  Build the algorithm code.

    [soluser@edge-server]$ git clone https://github.com/Open-Network-Insight/oni-oa.git

**OA - DNS Configuration**
Once you download oni-oa proceed with following steps to configure DNS Operational Analytics.

 1. Configure GTI reputation services
		 
		[soluser@edge-server]$ cd oni-oa/ipython/dns/gti/
		[soluser@edge-server]$ vi gti_config.json
 2. Edit *gti_config.json*
By default oni-oa supports two reputation services for DNS. One is GTI and the other one is facebook ThreatExchange.
For each one of these services you need specific information provided by their owners.
If you are planning to run only one of these two services remove the full configuration for the service you don't want to run. For instance, if you are planning to work just with facebook ThreatExchange, you need to remove *gti* value from this config file. 
If you are planning to run with both GTI and facebook ThreadExchange you need to provide the following information:

	*gti:*
	
	McAfee® GTI service information. 
	
	For your installation replace all the placeholders <> with the corresponding information.

	 - sever: string with ip of GTI server
	 - user: string with GTI user
	 - password: string with GTI password
	 - ci: request body for GTI service. This string parameter is formatted as json content, be careful with removing scape characters for single quotes and double qoutes.
	 
	 	Do not remove, replace or modify the label ###QUERY###, it's a special placeholder and is required for reputation.py to work.
	- prn: you can give a name to your Oni instance like "CompanyX-Oni" or you can just leave as Oni.
	 - refclient: absolute path for restclient. It should be the path where the *restclient* file is located without ending backslash i.e. 
 
			/home/myuserfolder/refclient/restclient		
GTI rest client is not included in this project. 
To get a copy of this [restclient](https://secure.mcafee.com/apps/downloads/my-products/login.aspx?region=us) as well as the connection details (server, user, password) get in touch with your McAfee® representative at Licensing@McAfee.com.

		*fb:*
	facebook ThreatExchange service information.
	
		For your installation replace all the placeholders <> with corresponding information.

	- app_id: App id to connect to ThreatExchance service.
	- app_secrete: App secrete to connect ThreatExchange service.

 3. Save and close *gti_config.json*
 4. Configure IANA for query codes translation

		[soluser@edge-server]$ cd oni-oa/ipython/dns/iana/			
		[soluser@edge-server]$ vi iana_config.json
	
 5. Edit *iana_config.json*
 Iana codes are already included in 3 different csv files. By default there are located at:
		 
		oni-oa/ipython/dns/iana
Replace each value with the absolute path for each Iana codes files i.e. if Iana code files are in the default location, your configuration file should look like this:

		{
		    "IANA": {
	             "dns_qry_class":"/home/myuserfolder/ipython/dns/iana/dns-qclass.csv",
	             "dns_qry_type":"/home/myuserfolder/ipython/dns/iana/dns-qtype.csv",
	              dns_qry_rcode":"/home/myuserfolder/ipython/dns/iana/dns-rcode.csv"
	          }
		 }

 6. Save and close *iana_config.json*
 7. Configure the Network Context service 
 
		[soluser@edge-server]$ cd oni-oa/ipython/dns/nc/
		[soluser@edge-server]$ vi nc_config.json

 8. Edit *nc_config.json*
 For network context a file called networkcontextDNS.csv is required and you can place it at any location in your server. This file should be a comma separated file with two columns. Use column one for IPs and column two for the description for the description of each IP. Take following content as an example:

	_Note: make sure you add headers to this file_
	IP, Description
	10.10.1.1, my.example.company.com
	10.1.10.1, myotherexample.company.bu.com
	10.18.132.1, onemore.company.name.com

Once you generated a networkcontextDNS.csv file, replace the value of network_context_dns with the absolute path of networkcontextDNS.csv, your configuration file should look like this:
			
		{
		    NC" : {
				        "network_context_dns" : "/home/myuserfolder/files/networkcontextDNS.csv"
			   }
		 }
9. Save and close *nc_config.json*

