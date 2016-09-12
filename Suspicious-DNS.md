### Purpose and Audience
This section contains a walk-through of the Edge Investigation analyst view. The intended audience are Security Analysts  responsible for reviewing the results for potential threats.

###Walk-through
1. Open the analyst view for DNS Suspicious DNS: [http://"_server-ip_":8889/files/ui/dns/suspicious.html](http://"<server-ip>:8889/files/ui/dns/suspicious.html). Select the date that you want to review (defaults to current date). Your screen should now look like this:
     
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_dns_sc01.jpg)   

2. "Suspicious DNS" frame:
  
  Located at the top left of the Web page, this frame shows the top 250 suspicious DNS from the Machine Learning (ML) output.

  1. By moving the mouse over a suspicious DNS, you will highlight the entire row as well as a blur effect that allows you to quickly identify current connection within the Network View frame.
  2. Shield icon. Represents the output for any Reputation Services results that has been enabled, user can mouse over in order to obtain additional information. The icon will change its color depending upon the results from specific reputation services.
  3. By selecting on a Suspicious DNS record, you will highlight current row as well as the node from Network View frame. In addition Details frame will be populated with additional communications directed to the same DNS record.

3. "Network View" frame:
  
  Located in the top right corner, Network View is a graphic representation of the "Suspicious DNS".

  1. As soon as you move your mouse over a node, a dialog shows up providing additional information.
  2. Diamonds represents DNS records and circles represents IP addresses communicating to the respective DNS record
  2. A primary mouse click in an IP Address (circle) will bring a diagram within Details frame, providing all the Domain Name records queried by that particular IP Address
  3. A secondary mouse click uses the node information to filter suspicious data.

4. "Detail View" frame:
  
  Located at the bottom right corner of the Web page. It provides additional information for the selected connection.

  Detail View frame has two modes:
  - Table details (when you select a record in the Suspicious frame).
  - Dendrogram diagram (when you select an IP address in the Network View frame)
    
5. "Notebook" frame.  
  Initialize and load Jupyter notebook by selecting "Run All" from the Cell menu of the Jupyter notebook.  
 
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge1.PNG) 

  After running all the cells in the notebook, two list with all the Client IP's and Queries detected as suspicious by ML will be displayed, along with a radio button list to assign a custom level of severity to any threat.   

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge2.jpg) 

6. Score specific threats.  
  You can select any value from any or both lists. Then select a severity value where:  
      - 1 = High  
      - 2 = Medium  
      - 3 = Low  

  Pressing the 'Score' button will find all exact matches of the selected threat (Client IP or Query) in the `dns_scores.csv` file and update them with the selected rating value. This results are temporarily stored in the `score_tmp.csv` file and copied back to the `dns_scores.csv` file at the end of the process.  
  Selecting values from both the "Client IP" and "Query" lists to score them together, will update every matching threat individually with the same rating value, but not necessarily as a Client\_IP-Query pair.  

7. Quick scoring.  
  You can score a large set of similar or coincident queries by entering a keyword in the "Quick Scoring" text field and then select a severity value from the radiobutton list.   
  The value entered here will only search for matches on the `dns_qry_name` name column.  
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge3.PNG) 

  **Note**: Entering a value on the "Quick Scoring" text field will ignore any selection made on the lists.  

7. Save scored values.  
  Clicking the 'Save' button, will update all the panels in Suspicious Connects to remove all queries that were categorized as 1 (High risk) connections. Keep in mind that only scored queries will be removed from the Suspicious connects list and Network view. If an IP is scored, regardless of the risk assigned, it will continue appearing on the panels.  
  A shell script will be executed to copy the file with the scored connections to the ML Node and specific path. The   following values will be obtained from the .conf file:  
  - LPATH  
  - MLNODE  
  - LUSER  

  **Note:** For this process to work correctly, it's important to create an ssh key to enable secure communication between nodes, in this case, the ML node and the node where the UI will run. To learn more on how to create and copy the ssh key, please refer to the ["Configure User Accounts"](https://github.com/Open-Network-Insight/open-network-insight/wiki/Configure%20User%20Accounts "Configure User Accounts") section.

**Input files**
```
ipython/dns/user/<date>/dns_scores.csv  
ipython/dns/user/<date>/dns_scores_bu.csv  
```
 