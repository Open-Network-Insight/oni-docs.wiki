### Purpose and Audience
This section contains a walkthrough of the Threat Investigation analyst view.  The intended audience is the person or persons who will be reviewing the results for potential threats.

1. Log in to the analyst view for suspicious connects: [http://"_server-ip_":8889/files/index_sconnects.html](http://"<server-ip>:8889/files/index_sconnects.html). Select the date that you want to review. Your view should now look like this:
    
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/sc1.png)   

  **Note:** The analyst must score the suspicious connections before moving into Threat Investigation View, please refer to Suspicious Connects Analyst View walkthrough

2. Select the option Threat Investigation from Open Network Insight Menu

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti1.png) 

3. New web page will be opened Threat Investigation Jupyter Interface.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti2.png)   

4. Initialize and load Jupyter notebook. The fastest way is to select Run All from the Cell menu. 

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti3.png)

5. Each code section generates information that will be used in the Story Board Module. The following section represents the code section description and the outputs generated:
  * In this module we can search the IP address(es) that was categorized as High risk connections in the Suspicious Connects Analyst View. Click on the IP address that you are interested and want to include as part of the Story Board module. Click Search button after selection.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti4.png)

  * The next code section will generate: Inbound, Outbound, and 2Way Connections based on the flow information that resides in the cluster. The geospatial_info is the information extracted from geolocalization’s database. The add_network_context is the Network context information previously uploaded.   

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti5.png)

  * After performing the search for a single IP address, the quantity of different connections from that IP address will be displayed and the Top 50 connections (per bytes transfer)
 
  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti6.png)

  * In addition, a list of the top 50 connections per number of connections that the external IP address established will be presented.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti7.png)

  * Threat Summary section. This code section allows the analyst to enter a Title & Description of the kind of attack/behavior described by the particular IP address that is under investigation. Click on the Save button after entering the data to write it into a CSV file, that eventually will be used in the Storyboard Analyst View.

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti8.png)

  * The following section will generate CSV files / context information that populates the Story Board Analyst View

  ![](https://github.com/Open-Network-Insight/oni-docs/blob/master/images/ti9.png)









