###Purpose and Audience
This section contains a walkthrough of the Story board analyst view. The intended audience are Security Analysts responsible for reviewing the results for potential threats.

###Walkthrough  
1. Select the option **Flow > Story Board** from Open Network Insight Menu.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sb_tit1.JPG) 
 
2. Your view should look something like this, depending on how the IP's you've analyzed and commented on the Threat Analysis for that day. You can select a different date from the calendar.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/flow_sb_1.JPG) 
3. Review the results:  

  **Executive Threat Briefing**  
  Data source file: `threats.csv`  
  You can start your analysis at the panel on the top left side of the page.  
  This panel lists all the incident titles you entered at the Threat Investigation notebook. You can click on any title and view the additional comments at the bottom area of the panel.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/flow_sb_2.JPG)   

  Clicking on a threat from the list will also update the rest of the panels.    

  **Incident progression**  
  Data source file: `dendro-<ip>.json`   
  This is the panel on the top right side of the page.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/flow_sb_3.JPG)    

  This will display a tree graph (dendrogram) detailing the type of connections that conform the activity related to the threat. When we have network context, this graph will present an extra level to break down each type of connection into detailed context.  

  **Impact analysis**  
  Data source file: `stats-<ip>.json`      

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/flow_sb_4.JPG)   

  This will display a horizontal bar graph representing the number of inbound, outbound and twoway connections found related to the threat. Clicking any bar in the graph, will break down that information into its context.  

  **Map view | Globe**    
  Data source file: `globe_<ip>.json`   

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/flow_sb_5.JPG)   

This graph will only be created if you have a geolocation database. This is intended to represent on a global scale the communication detected, using the geolocation data of each IP to print lines on the map showing the flow of data.   

  **Timeline**    
  Data source file: `sbdet-<ip>.json`    

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/flow_sb_6.JPG)    

  This graph is created using the resulting inbound connections found during the Threat Investigation process. This will display 'clusters' of inbound connections to the IP, grouped by time; showing an overall idea of the times during the day with the most activity. 
  You can zoom in or out into the graphs timeline using your mouse scroll.

**Input files**
```
threats.csv  
threat_<ip>.csv  
sbdet-<ip>.tsv  
globe_<ip>.json  
stats-<ip>.json  
dendro-<ip>.json  
```