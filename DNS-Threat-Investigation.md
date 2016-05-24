### Purpose and Audience
This section contains a walkthrough of the Threat Investigation analyst view. The intended audience is the person or persons who will be reviewing the results for potential threats.

1. Log in to the analyst view for DNS Suspicious Connects. Select the date that you want to review. Your view should now look like this:
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sc1.png)   

  **Note:** The analyst must previously score the suspicious connections before moving into Threat Investigation View, please refer to DNS Suspicious Connects Analyst View walkthrough
 
2. Select the option DNS Suspicious Connects from Open Network Insight Menu

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti1.png) 

3. Select the option Threat Investigation from Open Network Insight Menu

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti2.png) 

3. New web page will be opened with Threat Investigation Jupyter Interface.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti3.png)   

4. Initialize and load Jupyter notebook. The fastest way is to select Run All from the Cell menu. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti3.png)

  * After running all the cells in the notebook, a list with all the IP's and DNS's that were was categorized as High risk connections in the Suspicious Connects Analyst View will be displayed.
 
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti4.png)

5. Perform an expanded search for any threat
  * After selecting a value from the list, press the "Search" button and the system will execute a Hive query to the duxbury.dns table, retrieving additional information about the chosen IP or DNS and displaying it in a table for further analysis.

If the expanded search is performed on a DNS, the table will be populated with all of the IP's that queried that same DNS, and how many ocurrences happened during the day.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti5.jpg)

If the expanded search is performed on an IP, the table will be populated with all of the different DNS's that were queried by that same IP during that day, and how many ocurrences happened.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti6.jpg)

**Note:** These results are temporarily stored in a 'ir-<threat\>.tsv' file.

6. Add comments to any specific threat  

  * In the 'Threat summary' form, the data analyst can enter and save additional comments for the selected threat.
  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti7.png)
 
  * This action will generate the CSV files to populate the story board:
    - threats.csv . To populate the Executive Threat Briefing<br>
    - dendro-<threat\>.json . To populate the Incident Progression

**Notes**
- All the analysis is performed over one specific day of data.<br>
- The notebook will get the current date from the url path.   

#####Input files
dns_scores.csv

#####Output files
score\_tmp.csv (Temporary file)<br>
ir-<threat\>.tsv<br>
threat\_comments.csv<br>
dendro-<threat\>.json<br>

#####Hive tables
duxbury.dns