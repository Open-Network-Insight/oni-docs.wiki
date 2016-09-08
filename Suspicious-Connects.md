## Purpose and Audience
This section contains a walk-through of the Suspicious Connects Web Page. The intended audience are Security Analysts responsible for reviewing the results for potential threats.

Open the analyst view for Suspicious Connects Web Page: [http://"_server-ip_":8889/files/index_sconnects.html](http://"<server-ip>:8889/files/index_sconnects.html). Select the date that you want to review (defaults to current date). Your view should look similar to the one below:
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1sc1.jpg)   

Suspicious Connects Web Page contains 4 frames with different functions and information:
* Suspicious
* Network View
* Notebook
* Details

### The Suspicious frame
  
  Located in the top left corner of the Suspicious Connects Web Page.
  This frame presents the Top 250 Suspicious Connections in a table format based on Machine Learning (ML) output.
  These are the columns depicted in this table:
  * Rank - ML output rank
  * Time - Time received field for Netflow record
  * Source IP - Netflow Record Source IP Address
  * Destination IP - Netflow Record Destination IP Address
  * Source Port - Netflow Record TCP/UDP Source Port Number
  * Destination Port - Netflow Record TCP/UDP Destination Port Number
  * Protocol - Text format for Protocol contained within Netflow Record (Ex. TCP/UDP)
  * Input Packets - Reported Input Packets for the Netflow Record
  * Input Bytes - Reported Input Bytes for the Netflow Record

#### Additional functionality in Suspicious frame

  1. By selecting an specific row within the Suspicious frame, the connection in the Network View will be highlighted

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc2.jpg)

  2. In addition, by performing this row selection the Details Frame presents all the Netflow records in between Source & Destination IP Addresses that happened in the same minute as the Suspicious Record selected

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc3.jpg)

  3. Next to a Source/Destination IP Addresses, a shield icon might be present. This icon denotes any reputation services value context added as part of the Operational Analytics component. By rolling over you can see the IP Address Reputation result

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc4.jpg)

  4. An additional icon next to the IP addresses within the Suspicious frame is the globe icon. This icon denotes Geo-localization information context added as part of the Operational Analytics component. By rolling over you can see the additional information

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc5.jpg)


### The Network View frame

  Located at the top right corner of the Suspicious Connects Web Page. It is a graphical representation of the Suspicious records relationships. If context has been added, Internal IP Addresses will be presented as diamonds and External IP Addresses as circles.

   ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc6.jpg)

#### Additional functionality in Network View frame

  1. As soon as you move your mouse over a node, a dialog shows IP address information of that particular node

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc7.jpg)

  2. A primary mouse click over one of the nodes will bring a chords diagram into the Details frame. The chord diagram is a graphical representation in between the selected node with other nodes within Suspicious Connects records, providing Avg Bytes From & To. You can move your mouse over an IP to get additional information. In addition, drag the chords graph to change its orientation.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc8.jpg)

  3. A secondary mouse click uses the node information in order to apply an IP filter to the Suspicious Web Page.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc9.jpg)


### The Notebook frame
This frame contains an initialized Jupyter Notebook. The main function is to allow the Analyst to score IP Addresses and Ports with different values. 
In order to assign a risk to a specific connection, select it using a combination of all the combo boxes, select the correct risk rating (1=High risk, 2 = Medium/Potential risk, 3 = Low/Accepted risk) and click Score button. Selecting a value from each list will narrow down the coincidences, therefore if the analyst wishes to score all connections with one same relevant attribute (i.e. src port 80), then select only the combo boxes that are relevant and leave the rest at the first row at the top. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/ONI_1_1/images/1.1_sc10.jpg)

##### The Score button
When the Analyst click on the Score button, the action will find all coincidences exactly matching the selected values and update their score to the rating selected in the radio button list.

##### The Save button  
  Analyst must use Save button in order to permanently store the scored connections. After you click it, the rest of the frames in the page will be refreshed and the connections that you already scored will disappear on the suspicious connects page, including from the lists in the notebook. 
  This will also reorder the _flow\_scores.csv_ file to move all scored connections to the end of the file and sort the rest by severity value. 
  A shell script will be executed to copy the file with the scored connections to the ML Node and specific path. The   following values will be obtained from the .conf file:  
  - LPATH  
  - MLNODE  
  - LUSER  

For this process to work correctly, it's important to create an ssh key to enable secure communication between nodes, in this case, the ML node and the node where the UI runs. To learn more on how to create and copy the ssh key, please refer to the ["Configure User Accounts"](https://github.com/Open-Network-Insight/open-network-insight/wiki/Configure%20User%20Accounts "Configure User Accounts") section.  

##### The Quick IP Scoring box

This box allows the Analyst to enter an IP Address and scored using the "Score" and "Save" buttons using the same process depicted above

**Input files**
```
flow_scores.csv  
flow_scores_bu.csv
```


-------------
  1. By moving the mouse over a suspicious connect, you will highlight the entire row as well as start a blur effect that allows you to quickly identify current connection.
  2. As soon as you put your mouse over the shield and globe icons, you will get extra information for reputation and geo localization.
  3. By clicking on a suspicious connect, you will highlight current row as well as a node from the network view (top right), and a log extract will appear in the detail view (lower right). If there is any additional traffic that is part of the communication it will appear along with the details of the suspicious connect.

3. "Network View" frame:
  
  A graphic representation of the "Suspicious connects"frame is shown on the upper right from the image.

  1. As soon as you move your mouse over a node, a dialog shows up with extra information.
  2. A primary mouse click will bring a chords diagram into the detail view (lower right).
  3. A secondary mouse click uses the node information to filter suspicious data.

4. "Detail View" frame:
  
  When looking at the lower right of the images you can look at a frame showing extra information for the selected connection.

  Detail View frame has two modes:
  - Log extract.
  - Chord diagram:
    1. Move your mouse over an IP to get useful information.
    2. Drag the chords graph to change the orientation.

5. "Notebook" frame.  
  Initialize and load Jupyter notebook by selecting "Run All" from the Cell menu of the Jupyter notebook.  
 
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/dns_edge1.PNG) 

  After running all the cells in the notebook, two list with all the Client IP's and Queries detected as suspicious by ML will be displayed, along with a radio button list to assign a custom level of severity to any threat.   

    
6. By clicking on a suspicious connect in the top left section, you will cause the corresponding edge to highlight in the network view (top right), and a log extract will appear in the detail view (lower right). If there is any additional traffic that is part of the communication it will appear along with the details of the suspicious connect.  

3. To make the best use of the analyst’s time, the recommended first step is to do the auto-scoring steps, followed by examining the output of attack heuristics.  

  * First, you need to initialize and load the Jupyter notebook (lower left).  The fastest way is to select Run All from the Cell menu.  Note: this will also execute the auto-score and attack heuristics steps.  If you want a finer grain of control, execute each step (including markdown cells) by clicking the play button or using the shortcut Shift+Enter. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc2.png)

  * On the the cell that contains the code `set_rules`, a function will be executed auto-scoring connections based on general rules (example: inbound connections on low ports, with small packet sizes, are scored as a 2).  

  * If you want to hide the output of this step, click inside the cell shown above. Click ESC to enter edit mode and type O to toggle the output 
  * Scroll down to the cell that contains the code attack\_heuristics().  In the output window below it, you will see a list of IP addresses with corresponding suspicious connections. These are patterns that the operational analytics have prioritized for review.  Use the following step to review these patterns, particularly the path of 'IP filtered review'. 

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

7. In this way, the analyst can continue to score remaining connections.  In order to assign a risk to a specific connection, select it using a combination of all the combo boxes, select the correct risk rating (1=true risk, 2 = potential risk, 3 = accepted risk) and click "Assign". Note that selecting a value from each list will narrow down the coincidences, so if the analyst wishes to score all connections with one same relevant attribute (i.e., src port 80), then select only the combo boxes that are relevant and leave the rest at the first slot at the top.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc9.png)

8. Click on the Assign button to Rate the connection.  
This action will find all coincidences exactly matching of the selected connections and update their score to the rating selected in the radio button list.

9. Click on the Update button.  
  Once you click on the Update button, the rest of the frames in the page will be refreshed and the connections that you already rate will disappear on the suspicious connects page, including from the lists in the notebook. 
  This will also reorder the _flow\_scores.csv_ file to move all scored connections to the end of the file and sort the rest by severity value. 
  A shell script will be executed to copy the file with the scored connections to the ML Node and specific path. The   following values will be obtained from the .conf file:  
  - LPATH  
  - MLNODE  
  - LUSER  

**Note:** For this process to work correctly, it's important to create an ssh key to enable secure communication between nodes, in this case, the ML node and the node where the UI will run. To learn more on how to create and copy the ssh key, please refer to the ["Configure User Accounts"](https://github.com/Open-Network-Insight/open-network-insight/wiki/Configure%20User%20Accounts "Configure User Accounts") section.  

**Input files**
```
flow_scores.csv  
flow_scores_bu.csv
```






