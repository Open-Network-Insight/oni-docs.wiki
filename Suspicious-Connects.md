### Purpose and Audience
This section contains a walkthrough of the Suspicious connects analyst view.  The intended audience is the person or persons who will be reviewing the results for potential threats.

1. Log in to the analyst view for suspicious connects: [http://"_server-ip_":8889/files/index_sconnects.html](http://"<server-ip>:8889/files/index_sconnects.html). Select the date that you want to review. Your view should now look like this:
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc1.png)   

2. By clicking on a suspicious connect in the top left section, you will cause the corresponding edge to highlight in the network view (top right), and a log extract will appear in the detail view (lower right). If there is any additional traffic that is part of the communication it will appear along with the details of the suspicious connect.  Your view should look similar to the one below.

3. To make the best use of the analyst’s time, the recommended first step is to do the auto-scoring steps, followed by examining the output of attack heuristics.  

  * First, you need to initialize and load the Jupyter notebook (lower left).  The fastest way is to select Run All from the Cell menu.  Note: this will also execute the auto-score and attack heuristics steps.  If you want a finer grain of control, execute each step (including markdown cells) by clicking the play button or using the shortcut Shift+Enter. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc2.png)

  * Scroll down to the cell that contains the code set\_rules.  In the output window below, you will see a list of connections that were auto-scored based on general rules (example: inbound connections on low ports, with small packet sizes, are scored as a 2).  Review these briefly to make sure they are good choices for auto-scoring.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc3.png)
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc4.png)

  * If you want to hide the output of this step, click inside the cell shown above.  Click ESC to enter edit mode and type O to toggle the output 
  * Scroll down to the cell that contains the code attack\_heuristics().  In the output window below it, you will see a list of IP addresses with corresponding suspicious connections. These are patterns that the operational analytics have prioritized for review.  Use the following step to review these patterns, particularly the path of “IP filtered review”. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc5.png)

  * A best practice to review the patterns found by attack heuristics:
    * Type (paste) an IP address from a pattern into the filter box (top right)
    * Review relevant suspicious connects, log extracts, and geo IP info (The world icon will display the geolocation information) to make risk determination.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc6.png)

    * Make a note of your analysis in the notes section. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc7.png)

    * Multiple connections associated with the same pattern can be scored by typing (pasting) the IP address into the top right box above the risk scoring buttons. The system will search for all connections where that IP appears either as 'Source' or 'Destination'.
	
	**Note** Entering a value on the Quick Scoring text field, will ignore any selection made on the lists.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc8.png)

    * Click on the Assign button to Rate the connection.

4. In this way, the analyst can continue to score remaining connections.  In order to assign a risk to a specific connection, select it using a combination of all the combo boxes, select the correct risk rating (1=true risk, 2 = potential risk, 3 = accepted risk) and click "Assign". Note that selecting a value from each list will narrow down the coincidences, so if the analyst wishes to score all connections with one same relevant attribute (i.e., src port 80), then select only the combo boxes that are relevant and leave the rest at the first slot at the top.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc9.png)

5. Click on the Assign button to Rate the connection.
This action will find all coincidences exactly matching of the selected connections and update their score to the rating selected in the radio button list.

6. Click on the Update button.
Once you click on the Update button the connections that you already rate will disappear on the suspicious connects page, and the rest of the panels will be updated as well, including the lists in the notebook. 
This will also reorder the flow\_scores.csv file to move all scored connections to the end of the file and sort the rest by severity value. 
A shell script will be executed to copy the file with the scored connections to the ML Node and specific path. The path, node and user name will be obtained from the configuration file, so please make sure to set them correctly.

**Note:** For this process to work correctly, it's important to create an ssh key to enable secure communication between nodes, in this case, the ML node and the node where the UI will run. To learn more on how to create and copy the ssh key, please refer to the ["Configure User Accounts"](https://github.com/Open-Network-Insight/open-network-insight/wiki/Configure%20User%20Accounts "Configure User Accounts") section.

Also, the path and login name will be obtained from the configuration file, so make sure to set them correctly.

####Input files
* flow\_scores.csv
* flow\_scores\_bu.csv



