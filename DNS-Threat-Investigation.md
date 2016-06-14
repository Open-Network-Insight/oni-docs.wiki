### Purpose and Audience
This section contains a walkthrough of the Threat Investigation analyst view. The intended audience is the 
person or persons who will be performing the threat analysis.  
  
1. Log in to the analyst view for DNS Suspicious Connects. Select the date that you want to review. Your view should now look like this:  
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sc1.jpg)   

  **Note:** The analyst must previously score the suspicious connections before moving into Threat Investigation View, please refer to DNS Suspicious Connects Analyst View walkthrough  
  
2. Select the option DNS Suspicious Connects from Open Network Insight Menu

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti1.PNG) 
  
3. Select the option Threat Investigation from Open Network Insight Menu

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti2.PNG)
    
  A page with the Jupyter Interface will be displayed.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti3.JPG)   
  
4. Initialize and load Jupyter notebook. The simplest way to do this is selecting Cell > Run All from the menu and wait for the status bar to display an empty circle again.<br>  

 ![On - Notebook working](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/status_on.jpg)  
 ![Off - Process finished](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/status_off.jpg)  
  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti3.png)  
  
  After running all the cells in the notebook, a list with all the IP's and DNS's that were categorized as High risk connections will be displayed.
  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti4.png)

5. Perform an expanded search    
Select any value from the list and press the "Search" button. The system will execute a query to the _dns_
   table, looking into the raw data initially collected to find additional activity of the selected IP or Domain according to the
   following criteria:   
  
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
  If an expanded search was previously executed on this IP or Domain, the system will extract the results from the preexisting
   file to reduce the execution time by avoiding another query to the table.  
  **Warning**: depending on whether you're using Hive or Impala, the execution time of this query will vary, so 
  please keep an eye on the notebooks status icon to know when it's finished.  
  
  The amount of results displayed on screen can be set by modifying the _top\_results_ variable.

6. Add comments    
Along with the results table, a form will be displayed; that is the 'Threat summary' form, where you can enter and save additional comments related to the current threat.<br>
You can include a title and a short description, including linebreaks. 
  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti7.jpg)
 
7. Save threat analysis.<br>
  Clicking the "Save" button, will create/update the `threats.csv` file, adding a new line with the contents 
  of the form. This file is used at the Story Board section to display all the comments entered by the user, as well it will serve as a index of the threats analyzed.   
  
8. Continue to the Story Board.  
Once you have saved comments on any suspicious IP, you can continue to the Story board to check the results.  

 
**Input files**
```  
dns_scores.csv
```

**Output files**
```   
threat_comments.csv<br>
threat-dendro-<threat>.csv<br>
```

**Tables**
```
dns
```