### Purpose and Audience
This section contains a walkthrough of the Threat Investigation analyst view. The intended audience is the person or persons who will be reviewing the results for potential threats.

1. Log in to the analyst view for DNS Suspicious Connects. Select the date that you want to review. Your view should now look like this:
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_sc1.png)   

  **Note:** The analyst must previously score the suspicious connections before moving into Threat Investigation View, please refer to DNS Suspicious Connects Analyst View walkthrough
 
2. Select the option DNS Suspicious Connects from Open Network Insight Menu

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_ti1.png) 

3. Initialize and load Jupyter notebook. The fastest way is to select Run All from the Cell menu. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge1.png)

  * After running all the cells in the notebook, two list with all the Client IP's and Queries detected as suspicious by ML will be displayed, along with a radio button list to assign a custom level of severity to any threat. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge2.png) 

4. Score specific threats
  * You can select any value from both the lists. Then select a severity value where:
      - 1 = High
      - 2 = Medium
      - 3 = Low

  * Pressing the 'Score' button will find all exact matches of the selected threat (Client IP or Query) in the dns\_scores.csv file and update them with the selected rating value. This results are temporarily stored in the score\_tmp.csv file and later bulk loaded into the dns\_scores.csv file.<br> 
  * Selecting values from both the 'Client IP' and 'Query' lists to score them together, will score each threat individually with the same rating value, but never as a Client\_IP-Query pair.

5. Quick scoring
  * You can score a large set of similar or coincident queries by entering a keyword in the 'Quick Scoring' text field and then select a severity value from the radiobutton list.<br>
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge3.png) 

**Note** Entering a value on the Quick Scoring text field, will ignore any selection made on the lists.

Pressing the 'Score' button will find all queries in the dns\_scores.csv file that match the keyword entered on the Quick Scoring text field, and set them all with the same severity value.<br>


5. Save scored values
Clicking the 'Save' button, will update all the panels in Suspicious Connects to remove all queries that were was categorized as 1 (High risk) connections. Keep in mind that only scored queries will be removed from the Suspicious connects list and Network view. If an IP is scored, regardless of the risk assigned, it will continue appearing on the panels. 
A shell script will be executed to copy the file with the scored connections to the ML Node and specific path. The path, node and user name will be obtained from the configuration file, so please make sure to set them correctly.

**Note:** For this process to work correctly, it's important to create an ssh key to enable secure communication between nodes, in this case, the ML node and the node where the UI will run. To learn more on how to create and copy the ssh key, please refer to the ["Configure User Accounts"](https://github.com/Open-Network-Insight/open-network-insight/wiki/Configure%20User%20Accounts "Configure User Accounts") section.

#####Input files
* dns\_scores.csv
* dns\_scores\_bu.csv
 