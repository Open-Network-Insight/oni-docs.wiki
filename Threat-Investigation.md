### Purpose and Audience
This section contains a walk-through of Threat Investigation analyst view. The intended audience are Security Analysts  responsible for reviewing the results for potential threats.  
Threat Investigation notebook provides a way to perform a more detailed analysis of the connections previously scored as high risk.
Users will select a day to investigate, starting at the Suspicious Connects section to later get to the detailed analysis performed with a Threat Investigation Jupyter notebook.  

###Walkthrough
1. Access the analyst view for suspicious connects: [http://"_server-ip_":8889/files/index_sconnects.html](http://"server-ip:8889/files/index_sconnects.html). Select the date that you want to review. Your screen should now look like this:
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1sc1.jpg)   

  **Note:** The analyst must score the suspicious connections before moving into Threat Investigation View, please refer to [Suspicious Connects Analyst View](https://github.com/Open-Network-Insight/open-network-insight/wiki/Suspicious%20Connects) walkthrough

2. Select **Flows > Threat Investigation** from Open Network Insight Menu.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_ti01.jpg) 

3. New web page will be opened with the **Threat Investigation** Jupyter Interface.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti2.png)   

4. Initialize and load Jupyter notebook.  
  Select "Run All" from the Cell menu of the Jupyter notebook.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti3.png)

 After running all the cells, the system will search for all connections scored as high risk and select both `srcip` and `dstip` columns to display them in a listbox along with a "Search" button at the bottom part of the notebook.   

    ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti4.png)

5. Perform an expanded search.  
  You can select any IP from the list and click "Search" to view specific details about it; the Solution will execute a query to the _flow_ table looking into the raw data initially collected to find all communication between this and any other IP during the day, collecting additional information, such as:
  - max & avg amount of bytes sent/received  
  - max & avg amount of packets sent/received  
  - destination port  
  - source port  
  - first & last connection time  
  - count of connections  

  The results will be ordered displaying first the most connections to that IP.    
  The full output of this query is stored into the `ir-<ip>.csv` file. If an expanded search was previously executed on this IP, the system will extract the results from the preexisting file to reduce the execution time by avoiding another query to the table.
Warning: Query execution time is long and will vary depending on whether Hive or Impala is being used, so please monitor the notebooks status icon for completion.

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

  The Inbound connections dictionary then will be split into two smaller dictionaries, each containing
  -	Top 'n' IP's per number of connections.
  -	Top 'n' IP's per bytes transferred.  
  The amount of results stored in the dictionaries (n) can be set by updating the value of the _top_results_ variable.  

  This last two dictionaries will be displayed on screen to help on the threat analysis, after that, they will
  be merged forming a new one with ~ 2n IP's.  
  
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

  `generate_dendro()` - This function creates a file linking all different IP's that have connected to the IP under investigation, this will be displayed in the Story Board under the Incident Progression panel as a dendrogram.  
  If no network context file is included, the dendrogram will only be 1 level deep, but if a network context file is included, additional levels will be added to the dendrogram to break down the threat activity.  
  **Output:** `dendro-<ip>.json`

  `details_inbound()` - This function executes a query to the _flow_ table, to find additional details on the IP under investigation and its inbound connections grouping them by time; so the result will be a graph showing the amount of connections happening in a customizable timeframe.
  **Output:** `sbdet-<ip>.tsv`

  `add_threat()` - This function updates/creates the `threats.csv` file, appending a new line for every threat analyzed. This file will serve as an index for the Story Board and is displayed in the 'Executive Threat Briefing' panel.  
  **Output:** `threats.csv`

  Each function will print a message to let you know if its output file was succesfully created/updated.

7. Continue to the Story Board.  
Once you have saved comments on any suspicious IP, you can continue to the [Story Board](https://github.com/Open-Network-Insight/open-network-insight/wiki/Story%20Board) to check the results.  

  
  
**Input files**  
```
ipython/user/<date>/flow_scores.csv  
ipython/iploc/iploc.csv (example)  
ipython/iploc/network_context_1.txt (example)  
```

**Output files**   
```
ipython/user/<date>/threats.csv  
ipython/user/<date>/threat_<ip>.csv  
ipython/user/<date>/sbdet-<ip>.tsv  
ipython/user/<date>/globe_<ip>.json  
ipython/user/<date>/stats-<ip>.json  
ipython/user/<date>/dendro-<ip>.json  
```

**HDFS tables consumed**
```
flow
```
