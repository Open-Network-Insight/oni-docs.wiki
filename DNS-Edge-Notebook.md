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
  * Selecting values from both the 'Client IP' and 'Query' lists to score them together, will score each threat individually with the same rating value, but never as a Client_IP-Query pair.

5. Quick scoring
  * You can score a large set of similar or coincident queries by entering a keyword in the 'Quick Scoring' text field and then select a severity value from the radiobutton list.<br>
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge3.png) 

**Note** Entering a value on the Quick Scoring text field, will ignore any selection made on the lists.

Pressing the 'Score' button will find all queries in the dns\_scores.csv that match the keyword entered from the Quick Scoring text field and all of them will be updated with the same severity value. This results are temporarily stored in the *score\_tmp.csv* file and later loaded into the *dns\_scores.csv* file.<br> 


5. Save scored values
Clicking the 'Save' button, will update the data inside the other panels in Suspicious Connects to hide all queries that were was categorized as High risk connections.
   

**Notes**: 
- All the analysis is performed over one specific day of data.
- The notebook will get the current date from the current url path.   

#####Input files
dns_scores.csv

#####Output files
score_tmp.csv (Temporary file)
dns_scores.csv (Updated file)
