# GRAFANA: USER GUIDE
Grafana is our chosen service for visualizing and downloading sensor data. The following page contains basic information and tutorials about:

1. Log In and Accounts, 
2. Visualizing existing graphs and dashboards, 
3. Adding new Data Sources (if an admin), 
4. Create a New Dashboard (also if an admin). 

For more information and tutorials, please visit [grafana](https://grafana.com/docs/guides/getting_started/).

## Getting Started
To access our Grafana instance, you must be invited by an administrator. You will receive an email with a link to create and configure your account and credentials. Our website can only be accessed using a wired (Ethernet) connection inside the ENC network. The Research team should be able to give you the IP address at any point.

### Log In
Visit the given IP address through your computer and Log In using the credentials you set up using the link you received:
![Grafana Log In](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/1.png)

After Logging In, you should be able to see our Home Dashboard:
![Grafana Home](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/2.png)

### Visualize Graphs/Dashboards
After logging in, go to the menu on the left side of the panel and click on *Manage*:
![Grafana Manage](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/4.png)

This will take you to the *Dashboards* section, where you should be able to see all the existing dashboards. Then, click on the one you want to inspect:
![Grafana Dashboards](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/5.png)

Next, you will see all the graphs relating to that Dashboard. These are interactive graphs, so you will be able to zoom in to specific intervals in time by just clicking and dragging your mouse or by accessing the panel on the top-right corner with the dates being displayed.
![Grafana Graphs](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/6.png)

***

**Export CSV Data**

Grafana will let you export the currently displayed interval as a CSV file. This is done by clicking on the top of the graph --> More --> Export CSV:
![Grafana Export](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/8.png)

***
 
### Add Data Sources
**If you have editing permissions or an administrator account**, you can add Data Sources from where graphs can pull data. To do this, first click on the configuration symbol on the left menu --> Data Sources:
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/add_datasource.png)

Then, click on *Add Data Source*:
![Grafana Data Sources Add](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/add_datasource2.png)

Choose what DataBase/DataSource type will you be using:
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/add_datasource3.png)

Fill in the required information about the DataBase host, and click on *Save & Test*. If everything is working, you should see a green pop-up message saying that you are good to go.
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/add_datasource4.png)

***

### Create a New Dashboard
This will also be available **only** to those with an editing or administrator account. First, go to the plus sign on the left menu --> Dashboard:
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/create_dashboard.png)

Select *Add Query*:
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/create_dashboard2.png)

Fill in all the necessary information about your data source:
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/create_dashboard3.png)

You can also change the type of visualization by accessing the left menu:
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/create_dashboard4.png)

Change the Panel Title by going to the configuration symbol on the left menu:
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/create_dashboard5.png)

***

**Save Changes**

This can be done by simply pressing Ctrl+S or by clicking on the *Floppy Disk* symbol on the top-right corner of the panel.
![Grafana Data Sources](https://github.com/encresearch/data-assimilation-system/blob/master/docs/img/grafana-user-manual/create_dashboard6.png)





