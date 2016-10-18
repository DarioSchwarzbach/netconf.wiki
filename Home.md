# What is this project about?
This work is accomplished on top of OpenDaylights [netconf](https://github.com/opendaylight/netconf) project. It extends the netconf northbound server with functionalities described in [draft-ietf-netconf-rfc5277bis-00](https://tools.ietf.org/html/draft-ietf-netconf-rfc5277bis-00) (September 11, 2016) and  [draft-ietf-netconf-yang-push-03](https://tools.ietf.org/html/draft-ietf-netconf-yang-push-03) (June 15, 2016), which includes subscribing to YANG data store push updates and event notifications. The work arose from a three month student research project at Cisco in San Jose, CA.

# How does the high-level architecture look like?
![High-level architecture](https://github.com/DarioSchwarzbach/netconf/blob/master/resources/High_Level_Architecture.png)
![High-level architecture design](https://github.com/DarioSchwarzbach/netconf/blob/master/resources/High_Level_Architecture_Design.png)



# What steps do I have to perform to get this implementation running?
The whole project consists of two main parts: The extended netconf northbound server and the extended netconf client ([NCClient](https://github.com/MBlahetek/ncclient)) used to test the server implementation. If you just want to use the sole server implementation follow the steps described [[here|https://github.com/DarioSchwarzbach/netconf/wiki#getting-the-netconf-server-running]]. In case you want to use the netconf client as well you want to take a look at another [repository](https://github.com/MBlahetek/ncclient). Nonetheless some basic steps to get the NCClient running are specified [[here|https://github.com/DarioSchwarzbach/netconf/wiki#getting-the-netconf-server-running]]

## Getting the netconf server running
Do the following steps to get the extended netconf northbound server with all the implemented functionalities running:

1. In your Linux terminal execute '_git clone https://github.com/DarioSchwarzbach/netconf.git_' to clone this repository on your machine.

2. After successful clone run a maven build by execute '_mvn clean install -DskipTests_' inside the _/netconf_ folder. You have to skip the integration tests (_-DskipTests_) cause otherwise the build will fail! This step might take some time.

3. After _Build success_  

To get this implementation running just git clone (https://github.com/DarioSchwarzbach/netconf.git) the repository and run 'mvn clean install -DskipTests' to build the project (at the moment the build will fail if tests are not skipped!). Afterwards start karaf by running the karaf script located in 'netconf/karaf/target/assembly/bin'. When karaf has successfully started do 'feature:install odl-netconf-mdsal' to install netconf northbound server with included yang-push support (at the moment do not install odl-netconf-all before odl-netconf-mdsal because it leads to an error and unsuccessful start of netconf northbound server). You want to check 'log:tail' to see if YangpushProvider has successfully registered. Now you are set to establish periodic or on change yang-push subscriptions via NCClient or other netconf clients.

## Getting the netconf client (NCClient) running