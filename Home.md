# Contents
1. [[What is this project about?|https://github.com/DarioSchwarzbach/netconf/wiki#what-is-this-project-about]]  
2. [[How does the high-level architecture look like?|https://github.com/DarioSchwarzbach/netconf/wiki#how-does-the-high-level-architecture-look-like]]  
3. [[What steps do I have to perform to get this implementation running?|https://github.com/DarioSchwarzbach/netconf/wiki#what-steps-do-i-have-to-perform-to-get-this-implementation-running]]  
4. [[Additional information|https://github.com/DarioSchwarzbach/netconf/wiki#additional-information]]

# What is this project about?
This work is accomplished on top of OpenDaylights [netconf](https://github.com/opendaylight/netconf) project. It extends the netconf northbound server with functionalities described in [draft-ietf-netconf-rfc5277bis-00](https://tools.ietf.org/html/draft-ietf-netconf-rfc5277bis-00) (September 11, 2016) and  [draft-ietf-netconf-yang-push-03](https://tools.ietf.org/html/draft-ietf-netconf-yang-push-03) (June 15, 2016), which includes subscribing to YANG data store push updates and event notifications. The work arose from a three month student research project at Cisco in San Jose, CA.

In addition to this server implementation an augmented [NCClient](https://github.com/MBlahetek/ncclient) was built that is intended to test and demonstrate the functionality of the server.

# How does the high-level architecture look like?
This image should give you an overview about our high-level architecture. What you can see here, is referring to the regular [[OpenDaylight architecture design|https://www.opendaylight.org/odlboron]] with additional slightly changes. You can still see OpenDaylight with its core functionality as a SDN controller, but you may also recognize some augmentations that are novel. The light-grey colored obstacles, [[YpServer|https://github.com/DarioSchwarzbach/netconf/wiki]] and [[NCClient|https://github.com/MBlahetek/ncclient]], are the augmentations, that our team has implemented.

So in the following we want to describe the main parts of the YpServer. According to the previous mentioned drafts, this server will push requested updates from a YANG datastore to a receiver per subscription policy, without requiring additional client requests. In order to do so, this service must be registered inside OpenDaylight and our classes have to be initialized. This is all done by the [[YpProvider|https://github.com/DarioSchwarzbach/netconf/blob/master/netconf/netconf-impl/src/main/java/org/opendaylight/yangpushserver/impl/YangpushProvider.java]]. Furthermore the server must be capable of handling the incoming establish, delete and modify subscription RPCs. This and creating the reply for the RPCs is done by the [[RpcImpl|https://github.com/DarioSchwarzbach/netconf/blob/master/netconf/netconf-impl/src/main/java/org/opendaylight/yangpushserver/rpc/RpcImpl.java]]. To store, delete or modify the processed subscriptions into MD-SAL and the local data store we have the [[SubscriptionEngine|https://github.com/DarioSchwarzbach/netconf/blob/master/netconf/netconf-impl/src/main/java/org/opendaylight/yangpushserver/subscription/SubscriptionEngine.java]]. All the different notifications ([[PeriodicNotification|https://github.com/DarioSchwarzbach/netconf/blob/master/netconf/netconf-impl/src/main/java/org/opendaylight/yangpushserver/notification/PeriodicNotification.java]], [[OnChangeNotification|https://github.com/DarioSchwarzbach/netconf/blob/master/netconf/netconf-impl/src/main/java/org/opendaylight/yangpushserver/notification/OnChangeNotification.java]] and [[OAMNotification|https://github.com/DarioSchwarzbach/netconf/blob/master/netconf/netconf-impl/src/main/java/org/opendaylight/yangpushserver/notification/OAMNotification.java]]) that should be sent out to the client are managed by the [[NotificationEngine|https://github.com/DarioSchwarzbach/netconf/blob/master/netconf/netconf-impl/src/main/java/org/opendaylight/yangpushserver/notification/NotificationEngine.java]].

![High-level architecture](https://github.com/DarioSchwarzbach/netconf/blob/master/WIKI_resources/High_Level_Architecture.png)

# What steps do I have to perform to get this implementation running?
The whole project consists of two main parts: The extended netconf northbound server and the extended netconf client ([NCClient](https://github.com/MBlahetek/ncclient)) used to test the server implementation. If you just want to use the sole server implementation follow the steps described [[here|https://github.com/DarioSchwarzbach/netconf/wiki#getting-the-netconf-server-running]]. In case you want to use the netconf client as well you want to take a look at another [repository](https://github.com/MBlahetek/ncclient). Nonetheless some basic steps to get the NCClient running are specified [[here|https://github.com/DarioSchwarzbach/netconf/wiki#getting-the-netconf-client-ncclient-running]].

## Getting the netconf server running
Do the following steps in the given order to get the extended netconf northbound server with all the implemented functionalities running:

### Outline

1. `git clone https://github.com/DarioSchwarzbach/netconf.git`  
2. `mvn clean install -DskipTests`  
3. `./karaf/target/assembly/bin/karaf`  
4. `feature:install odl-netconf-mdsal`  

### In detail

1. In your Linux terminal execute `git clone https://github.com/DarioSchwarzbach/netconf.git` to clone this repository on your machine.

2. After successful clone run a maven build by execute `mvn clean install -DskipTests` inside the upmost _/netconf_ folder. You have to skip the integration tests (_-DskipTests_) cause otherwise the build will fail! Building this project might take some time, so you might want to start [[getting the client running|https://github.com/DarioSchwarzbach/netconf/wiki#getting-the-netconf-client-ncclient-running]] in parallel.

3. After _Build success_  start your karaf (OpenDaylight distribution) by running the _karaf_ script starting from your upmost _/netconf_ folder: `./karaf/target/assembly/bin/karaf`.

4. When karaf started successfully (progress bar at 100%) do `feature:install odl-netconf-mdsal` to install the netconf northbound server (_odl-netconf-mdsal_) with the included YANG-push support. (Note: Right now the installation of the feature _odl-netconf-all_ before _odl-netconf-mdsal_ will lead to an error and unsuccessful start of the netconf server)
 
5. You want to check the current karaf log by typing `log:tail` and look for "YangpushProvider is registered." to make sure the implementation was installed and started successfully.

6. Now you are set to establish periodic or on change YANG-push subscriptions via NCClient or other netconf clients.

## Getting the netconf client (NCClient) running
Do the following steps in the given order to get the extended netconf client (NCClient) running:  
(Note: If any steps fail, please take a look at [this](https://github.com/MBlahetek/ncclient))

### Outline

1. `git clone https://github.com/MBlahetek/ncclient.git`  
2. `python setup.py build`  
3. `sudo python setup.py install`  
4. `python examples/YangPushDemo.py`

### In detail

1. In your Linux terminal execute `git clone https://github.com/MBlahetek/ncclient.git` to clone the related repository on your machine.

2. After successful clone run `python setup.py build` in the upmost _/ncclient_ folder.

3. After successful build run `sudo python setup.py install`.

4. To finally start the extended NCClient run `python examples/YangPushDemo.py`.

5. Now you are set to use the NCClient to test the given server implementation.

# Additional information
This section points to some information that were generated throughout the entire project.  
A messy collection of some very useful information was added to the repository and is accessible [here](https://github.com/DarioSchwarzbach/netconf/blob/master/WIKI_resources/Messy_collection_of_useful_information.pdf). This document contains solutions to problems that may seem not worth mentioning but can consume a lot of time when working in this subject area for the first time.  
Another [document](https://github.com/DarioSchwarzbach/netconf/blob/master/WIKI_resources/STATUS_OVERVIEW.pdf) shows the current status (effective 10/18/2016) of this server implementation and the related client implementation. The single bullet points indicate requirements defined in the ietf drafts this project is based on.