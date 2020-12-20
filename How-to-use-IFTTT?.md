This document describes how to setup IFTTT so you can extend OctoPrint's functionality with IFTTT.

## IFTTT Account

Open an [IFTTT account](https://ifttt.com/home) or log in

## Obtain your Webhooks Key

Go to [Webhooks page](https://ifttt.com/maker_webhooks) and click on Documentation on the top right. A new page will appear that will show your personal key. This key identifies your IFTTT account so do not share it. 

Next step is to set your IFTTT key in OctoPod for OctoPrint. Log into _OctoPrint_, go to _Settings_, select _OctoPod Notifications_ and click on the _IFTTT tab_. Paste your IFTTT Key and configure your Printer Name. Click save so settings are updated. You are done configuring OctoPrint. Next step is to configure IFTTT to do what you need.

## Create an IFTTT Applet

Before creating your Applet, you first need to decide to which event you want to listen to and react. Open again _OctoPod Notifications_ page and select the _IFTTT tab_. Look at the list of available events and their values. Values are parameters that can be accessed when you create an IFTTT Applet. 

Identify the event you are interested in and pay attention at Value 1 and Value 2 for your event. Now go to IFTTT and click on [Create](https://ifttt.com/create/) to create an Applet. Click on _If This_ and search for webhooks service. When asked for _Event Name_ you need to paste the exact event name that was listed by OctoPod (e.g. octopod-print-complete). Click on Create trigger. Now click on _Then That_ and select whatever service you want to trigger when the event happens (e.g. Email). Finish the service configuration (remember you can use Value1 and Value2 as explained by OctoPod) and click on _Create action_.  