### Purpose and Audience
This section contains a walkthrough of the Threat Investigation analyst view.  The intended audience is the person or persons who will be reviewing the results for potential threats.  
The Threat Investigation notebook provides a way to perform a more detailed analysis of the connections previously scored as High risk.
1. Log in to the analyst view for suspicious connects: [http://"_server-ip_":8889/files/index_sconnects.html](http://"<server-ip>:8889/files/index_sconnects.html). Select the date that you want to review. Your view should now look like this:
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc1.png)   

  **Note:** The analyst must score the suspicious connections before moving into Threat Investigation View, please refer to Suspicious Connects Analyst View walkthrough

2. Select the option Threat Investigation from Open Network Insight Menu

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti1.png) 

3. New web page will be opened Threat Investigation Jupyter Interface.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti2.png)   

4. Initialize and load Jupyter notebook. The fastest way is to select Run All from the Cell menu. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti3.png)

 After running al cells in the notebook, the system will look for all connections scored as High risk, and 
select both `srcip` and `dstip` columns to display them in a listbox along with a "Search" button.

    ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti4.png)

5. Perform an expanded search  
  You can select any IP from the list and click “Search” to view more specific details about it; the system 
  will execute a query to the _flow_ table looking into the raw data initially collected to find all 
  communication between this and any other IP during the day, collecting additional information, such as:
  - max & avg amount of bytes sent/received
  - max & avg amount of packets sent/received
  - destination port
  - source port
  - first & last connection time

  The results will be sorted by the amount of connections made to/from that IP.  
  
  The full output of this query is stored into the `ir-<ip>.csv` file. If an expanded search was previously executed on this IP, the system will extract the results from the preexisting file to reduce the execution time by avoiding another query to the table.
Warning: depending on whether you're using Hive or Impala, the execution time of this query will vary, so please keep an eye on the notebooks status icon to know when it's finished.

 Based on the results in this file, the following functions will be executed: 
  
  ````  
  get_in_out_and_twoway_conns
  add_geospatial_info()
  add_network_context() 
  ````
  The system will create three dictionaries, each containing:
  -	Inbound connections (When the suspicious IP acts only as destination)  
  - Outbound connections (When the suspicious IP acts only as source)
  - 2Way Connections (When the suspicious IP acts as both source and destination)   

  If an `iploc.csv` file is available, each dictionary will be updated with the geolocation data for each IP.  
  If a `network_context_1.txt` file is available, a description for each identified node will also be added to each dictionary.

  The Inbound connections dictionary will then be split into two smaller dictionaries, each containing:
  -	Top 'n' IP's per number of connections.
  -	Top 'n' IP's per bytes transferred.  
  The amount of results stored in the dictionaries (n) can be set by updating the value of the _top_results_ variable.  

  This last two dictionaries will be displayed on screen to help on the threat analysis, after that, they will
  be merged forming a new one with ~ 2n IP’s.  
  
  Also, a web form is displayed under the title of 'Threat summary', where the analyst can enter a Title & 
  Description on the kind of attack/behavior described by the particular IP address that is under investigation.
  
6. Save comments   
  
  Click on the Save button after entering the data to write it into a CSV file, which eventually will be used in the Storyboard Analyst View.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti8.png)

  After creating the csv file with the analysis description, the following functions will generate all graphs and diagrams
  related to the IP under investigation, to populate the Story board Analyst view.
  ```
  generate_attack_map_file(anchor_ip, top_inbound_b, outbound, twoway)
  generate_stats(anchor_ip, top_inbound_b, outbound, twoway, threat_name)
  generate_dendro(anchor_ip, top_inbound_b, outbound, twoway, date)
  details_inbound(anchor_ip,top_inbound_b)
  ```
  `generate_attack_map_file()` - Will attempt to create a globe map indicating the trajectory of the connections based on their geolocation.  
  **Note**: This function depends on having geolocation data for each IP. If you haven't set up a geolocation database file,
  the map file won't be generated.  
  **Output:** `globe_<ip>.json`

  `generate_stats()` - This will create the horizontal bar graph for the Impact Analysis. This will represent the number of
  inbound, outbound and twoway connections found.  
  **Output:** `stats-<ip>.json`

  `generate_dendro()` - This function creates a file linking all different IP's that connected to the IP under investigation, this will
  be displayed in the Story Board under the Incident Progression panel as a dendrogram.  
  This dendrogram will initially be 1 level deep, 
  **Output:** `dendro-<ip>.json`

  `details_inbound()` - This function executes a query to the _flow_ table, to find additional details on the IP under investigation
  and its inbound connections grouping them by time; so the result will be a graph showing the amount of connections happening in a customizable timeframe.
  **Output:** `sbdet-<ip>.tsv`

  `add_threat()` - This function updates/creates the `threats.csv` file, appending a new line for every IP is threat is analyzed. This file
  will serve as an index for the Story Board and is displayed in the 'Executive Threat Briefing' panel.  
  **Output:** `threats.csv`

  Each function will print a message to let you know if its output file was succesfully created/updated.

7. Continue to the Story Board.  
Once you have saved comments on any suspicious IP, you can continue to the Story board to check the results.  

  
  
**Input files**  
```
flow_scores.csv  
iploc.csv  
network_context_1.txt
```

**Output files**   
```
threat_comments.csv  
threat_<ip>.csv  
sbdet-<ip>.tsv  
globe_<ip>.json  
stats-<ip>.json  
dendro-<ip>.json  
```

**Tables Queried**
```
flow
```



