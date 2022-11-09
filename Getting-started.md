# SAP RFC Basics

Communication between applications of different systems in the SAP environment includes connections between SAP ABAP systems as well as between SAP systems and non-SAP systems (ABAP is the internal programming language of the "classic" SAP environment. SAP Java system use other communication methods). 

Remote Function Call (RFC) is the standard SAP interface for communication between SAP systems. RFC calls a function to be executed in a remote system. This is also supported for Non-SAP systems. 

![RFC SAP - Non SAP](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/48/6ec38a20623ff6e10000000a42189c/loio77a60da2cbde4d48b0e7cf8afb1c5d7b_LowRes.png)

The Non-SAP System can be the RFC client, the server or both. 

## SAP RFC clients
SAP RFC clients connects to a SAP system with a username and logon credentials (normally a password). 
A RFC clients calls **remote enabled ABAP functions** in the SAP system. 

![SAP RFC client calling ABAP function](https://help.sap.com/doc/saphelp_em92/9.2/en-US/e6/f54c38f65d44df8e1b85c543da1634/ppt_img.gif)

To establish the connection a client has to specify the SAP systems application server (ashost) and application server instance number (sysnr). The RFC library then automatically derives the required port from the system instance (e.g. 3200 for instance 00).  
For systems with multiple application servers the connection can be established by a message server (msghost) and a logon group (group). The message server will then select a application server for the client. 


## SAP RFC Servers
TODO

# SAP Netweaver RFC SDK

TODO


