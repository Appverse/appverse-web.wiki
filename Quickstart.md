##Tiers and Deployment
Appverse Web is build using a multitier architecture pattern, either using a three tier architecture or being part of a more complex n-tier architecture.

###Multitier Architecture 

> N-tier application architecture provides a model by which developers can create flexible and reusable applications. By segregating an application into tiers, developers acquire the option of modifying or adding a specific tier, instead of reworking the entire application. 

> Three-tier architectures typically comprise a Presentation Tier, a Middle Tier and a Integration Tier. 

###Three Tier Architecture


![alt text](http://appverse.github.com/appverse-web/images/Physical View.png "Physical View")
 
* Presentation Tier could be a web pages or a RIA application deployed in a web browser, a mobile application in a smartphone or tablet device or in another enterprise application deployed in some other application server or even in a combination of these.

* Middle Tier is an enterprise application deployed in a application server that often is behind a web server in a intranet protected by a firewall.
Integration Tier could be a database deployed at a database management system or in a another application deployed at some other application server, probably behind a firewall.

* Integration tier could be deployed at a Database Management System or in a another application server probably behind a firewall.

###N-Tier Architecture
In a more complex N-Tier architecture more tiers could be placed before the Presentation Tier and behind the Integration Tier, especially if these Tiers are Enterprise Applications.




##Tiers, Concerns and Flavours

Every tier is responsible of a set of concerns or responsibilities. The way as the tier resolve its concerns is the flavour of the tier, Presentation and Integration Tiers could have several flavours, Business Tier its unflavoured by itself but have adapters to Presentation and Integration Tiers flavours.

###Separation of Concerns

> Separation of concerns (SoC) is a design principle for separating a computer program into distinct sections, such that each section addresses a separate concern. A concern is a set of information that affects the code of a computer program. A program that embodies SoC well is called a modular program. Modularity, and hence separation of concerns, is achieved by encapsulating information inside a section of code that has a well defined interface. 
 

![alt text](http://appverse.github.com/appverse-web/images/Conceptual View.png "Conceptual View")
 
* Presentation Tier is responsible of presentation logic, that is render the data provided by the middle tier into presentation flavour specifics and react to the user interaction that might need calling to middle tier to feed more data. The flavours of the Presentation are mainly related to the kind of device where this tier are deployed and to the technology use to render the presentation of the data.

* Middle Tier is responsible for business logic, authentication, authorization and security. Receives calls from the Presentation Tier and delegates into the Integration Tier to retrieve and save data, transform these data following the application business rules and performs some services as authentication, authorization and security. Decuples the different flavours of the Presentation and Integration Tiers.

* Integration Tier is responsible for data storage and data retrieval concerns. As happens with Presentation Tier it could be flavoured. The flavours of the Integration Tier are related with the way of the information is saved and retrieved and the type of the systems that are in charge of these operations.


##Layers and Technologies

In order to fullfit its concers, middle tier is layered and some technologies are used.
Middle Tier use three layers, Presentation Layer, Business Layer and Integration Layer.

###Tiers and Layers

> Logical layers are merely a way of organizing your code. Typical layers include Presentation, Business and Integration. When we’re talking about layers, we’re only talking about logical organization of code. In no way is it implied that these layers might run on different computers or in different processes on a single computer or even in a single process on a single computer. All we are doing is discussing a way of organizing a code into a set of layers defined by specific function.

>Physical tiers however, are only about where the code runs. Specifically, tiers are places where layers are deployed and where layers run. In other words, tiers are the physical deployment of layers
 

![alt text](http://appverse.github.com/appverse-web/images/Technological View.png "Technological View")

####Presentation Layer
Presentation Layer is responsible of isolate the Business Layer and the rest of the Middle Tier of the specifics of the connection between the Middle Tier and the Presentation Tier.

If the flavour of Presentation Tier is changed or a new flavour is added to it only the Presentation Layer of the Middle Tier is affected.

#####Presentation Layer Current Flavours
Middle Tier can use any the flavours of of Presentation Layer, or even a set of them in response of the Presentation Tier flavours.

######GWT
If the Middle Tier will be exposed to a Web Browser at Presentation Tier, a GWT Flavored Presentation Layer is recommended. 

######Web Services
If the Middle Tier will be exposed to another Enterprise Application at Presentation Tier, a Web Services Flavored Presentation is recommended. 

######JSON
If the Middle Tier will be exposed to a Smartphone or Tablet Application at Presentation Tier, a JSON Flavored Presentation Layer is recommended. 

####Business Layer
Business Layer is responsible of business logic. Uses the Integration Layer to retrieve and save data from and to each of the Integration Tier flavours and it’s used by the Presentation Layer to feed data to every Presentation Tier flavours.

The main concept of the Business Layer is that it’s agnostic of the flavours of the Integration Tier that use through the Integration Layer and it’s also agnostic at the same way of the flavours of the Presentation Tier that use the Business Layer through the Presentation Layer. That is, contains no details of the technologies used to connect Middle Tier with Presentation neither Integration Tier. 

This kind of decupling allows add  easily new Presentation and Integration Layer flavours to connect to new Presentation and Integration Tiers flavours. That is the kind of flexibility needed to build multichannel applications or ensure that a technological migration will be viable and cost save.


####Integration Layer
Integration Layer is responsible of isolate the Business Layer and the rest of the Middle Tier of the specifics of the connection between the Middle Tier and the Integration Tier.

If the flavour of Integration Tier is changed or a new flavour is added to it only the Integration Layer of the Middle Tier is affected.

#####Integration Layer Current Flavours
Middle Tier can any the flavours of of Integration Layer, or even a set of them in response of the Integration Tier flavours.

######JPA
If the Middle Tier will use a Relational Database Management System at Integration Tier, a JPA Flavored Integration Layer is recommended. 

######MyBatis
If the Middle Tier will use a Relational Database Management System at Integration Tier, a MyBatis Flavored Integration Layer is recommended. 

######Web Services
If the Middle Tier will use another Enterprise Application at Integration Tier, a Web Services Flavored Presentation is recommended. 