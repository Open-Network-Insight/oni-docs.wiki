### Purpose and Audience
This section contains a walkthrough of Threat Investigation analyst view. The intended audience are Security Analysts  responsible for reviewing the results for potential threats.  
Threat Investigation notebook provides a way to perform a more detailed analysis of the connections previously scored as high risk.  
Users will select a day to investigate, starting at the Suspicious Connects section to later get to the detailed analysis performed with a Threat Investigation Jupyter notebook.

###Walkthrough
1. Log in to the analyst view for DNS Suspicious Connects. Select the date that you want to review. Your view should now look like this:  
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sc1.jpg)   

  **Note:** The analyst must previously score the suspicious connections before moving into Threat Investigation View, please refer to [DNS Suspicious Connects Analyst View ](https://github.com/Open-Network-Insight/open-network-insight/wiki/Suspicious%20DNS) walkthrough.  
  
2. Select **DNS > Threat Investigation** from Open Network Insight Menu.  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti1.jpg) 
  
  A page with the Jupyter Interface will be displayed, and this is where you'll be performing all the analysis.   

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti3.JPG)   
  
3. Initialize and load Jupyter notebook.  
  Select "Run All" from the Cell menu of the Jupyter notebook.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti3.png)  
  
  After running all the cells, at the bottom part of the notebook a list with all the IP's and DNS's that were categorized as high risk connections will be displayed.  
  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti4.jpg)

4. Perform an expanded search.    
Select any value from the list and press the "Search" button. The system will execute a query to the _dns_ table, looking into the raw data initially collected to find additional activity of the selected IP or Domain according to the following criteria:   
  
  **Expanded Search for a particular Domain Name**   
  The query results will provide the different unique IP Addresses list that have queried this particular Domain,
   the list will be sorted by the amount of connections made to that IP address.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti5.JPG)

  **Expanded Search for a particular IP**  
  The expanded search will provide the different unique Domains list that this particular IP queried in one day, 
  they will be sorted by the amount of connections made to that Domain.  

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti6.jpg)
  
  The full output of this query is stored into the `threat-dendro-<threat>.csv` file, from which the top 'n'
  results will be extracted and displayed in a table.  
  If an expanded search was previously executed on this IP or Domain, the system will extract the results from the preexisting file to reduce the execution time by avoiding another query to the table.  
  **Warning**: Query execution time is long and will vary depending on whether Hive or Impala is being used, so please monitor the notebooks status icon for completion.  
  
  The amount of results displayed on screen can be set by modifying the _top\_results_ variable.  

5. Add comments.    
Along with the results table, a form will be displayed; that is the 'Threat summary' form, where you can enter and save additional comments related to the current threat.<br>
You can include a title and a short description, including linebreaks. 
  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti7.jpg)
 
6. Save threat analysis.  
  Clicking the "Save" button, will create/update the `threats.csv` file, adding a new line with the contents 
  of the form. This file is used at the Story Board section to display all the comments entered by the user, as well it will serve as a index of the threats analyzed.   
  
7. Continue to the Story Board.  
Once you have saved comments on any suspicious IP or domain, you can continue to the [Story Board](https://github.com/Open-Network-Insight/open-network-insight/wiki/DNS%20Story%20Board) to check the results.  

 
**Input files**
```  
ipython/dns/user/<date>/dns_scores.csv
```

**Output files**
```   
ipython/dns/user/<date>/threats.csv
ipython/dns/user/<date>/threat-dendro-<threat>.csv
```

**HDFS tables consumed**
```
dns
```