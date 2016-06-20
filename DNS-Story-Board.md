
###Walkthrough  
1. Select the option **DNS > Story Board** from Open Network Insight Menu.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sb_tit1.JPG) 
 
3. Your view should look something like this, depending on how may threats you've analyzed and commented on the Threat Analysis for that day. You can select a different date from the calendar.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sb_1.jpg) 

**Executive Threat Briefing**  
Data source file: `threats.csv`  
You can start your analysis at the panel on the left side of the page.  
This panel lists all the incident titles you entered at the Threat Investigation notebook. You can click on any title and view the additional comments at the bottom area of the panel.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sb_2.jpg)   
  Clicking on a threat from the list will also update the rest of the panels. 
  
**Incident progression**  
Data source file: `threat-dendro-<threat>.csv`   
This is the panel on the right side of the page.  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sb_3.jpg)     
This will display a tree graph (dendrogram) detailing the type of connections that conform the activity related to the threat.
 
**Input files**
```
threats.csv   
threat-dendro-<threat>.csv
```