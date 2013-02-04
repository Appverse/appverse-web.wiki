##Tiers and Deployment
Appverse Web is build using a multitier architecture pattern, either using a three tier architecture or being part of a more complex n-tier architecture.

###Multitier Architecture 

> N-tier application architecture provides a model by which developers can create flexible and reusable applications. By segregating an application into tiers, developers acquire the option of modifying or adding a specific tier, instead of reworking the entire application. 

> Three-tier architectures typically comprise a Presentation Tier, a Middle Tier and a Integration Tier. 

![alt text](http://appverse.github.com/appverse-web/images/Physical View.png "Physical View")
 
* Presentation Tier could be deployed in a web browser , a smartphone or tablet device or in a application server that consumes the application data, or even in a combination of these.

* Middle Tier is deployed in a application server that often is behind a web server in a intranet protected by a firewall.

* Integration tier could be deployed at a Database Management System or in a another application server probably behind a firewall.

##Tiers, Concerns and Flavours

Every tier is responsible of certain concerns or responsabilities. The way as the tier resolve it's concerns is the flavour of the tier, Presentation and Integration Tiers could have many flavours, Business Tier could have only a flavour so can be counsidered unflavoured.

###Separation of Concerns

> Separation of concerns (SoC) is a design principle for separating a computer program into distinct sections, such that each section addresses a separate concern. A concern is a set of information that affects the code of a computer program. A program that embodies SoC well is called a modular program. Modularity, and hence separation of concerns, is achieved by encapsulating information inside a section of code that has a well defined interface. 
 

![alt text](http://appverse.github.com/appverse-web/images/Conceptual View.png "Conceptual View")
 
* Presentation tier is responsible of presentation logic, that is render the data provided by the middle tier into presentation specifics and react to the user interaction that might need calling to middle tier to feed more data

* Middle tier is responsible for business logic, authentication, authorization and security. Receives calls from the presentation tier and delegates into the integration tier to retrieve and save data, transforms these data following the application business rules and performs some services as authentication, authorization and security

* Integration tier is responsible for data storage and data retrieval specifics.


##Layers and Technologies

In order to provide its responsibilities, Middle Tier is layered and some technologies are used.
Middle Tier use three layers, Presentation Layer, Business layer and Integration layer.
###Tiers and Layers

> Logical layers are merely a way of organizing your code. Typical layers include Presentation, Business and Integration. When we’re talking about layers, we’re only talking about logical organization of code. In no way is it implied that these layers might run on different computers or in different processes on a single computer or even in a single process on a single computer. All we are doing is discussing a way of organizing a code into a set of layers defined by specific function.

>Physical tiers however, are only about where the code runs. Specifically, tiers are places where layers are deployed and where layers run. In other words, tiers are the physical deployment of layers
 

![alt text](http://appverse.github.com/appverse-web/images/Technological View.png "Technological View")

####Presentation Layer
Presentation Layer is responsible of isolate the Business Layer and the rest of the Middle Tier of the specifics of the connection between the Middle Tier and the Presentation Tier.

If the flavour of Presentation Tier is changed or a new flavour is added to it only the Presentation Layer of the Middle Tier is affected.

#####Presentation Layer Current Flavours
Middle Tier can use multiple types or flavours of Presentation Layer, or even a set of them, depending of the Presentation Tier flavours.

######GWT
If the Middle Tier will be exposed to a Web Browser at Presentation Tier, a GWT Flavored Presentation Layer is recommended. 

######Web Services
If the Middle Tier will be exposed to another Enterprise Application at Presentation Tier, a Web Services Flavored Presentation is recommended. 

######JSON
If the Middle Tier will be exposed to a Smartphone or Tablet Application at Presentation Tier, a JSON Flavored Presentation Layer is recommended. 

####Business Layer
Business Layer is responsible of business logic, uses the Integration Layer to retrieve and save data from and to each of the Integration Tier flavours and it’s used by the Presentation Layer to feed data to every Presentation Tier flavours.

The main concept of the Business Layer is that it’s agnostic of the flavours of the Integration Tier that use through the Integration Layer and it’s also agnostic at the same way of the flavours of the Presentation Tier that use the Business Layer through the Presentation Layer. That is, contains no details of the technologies used to connect Middle Tier with Presentation neither Integration Tier. 

This kind of decupling allows add  easily new Presentation and Integration Layer flavours to connect to new Presentation and Integration Tiers flavours. That is the kind of flexibility needed to build multichannel applications or ensure that a technological migration will be viable and cost save.


####Integration Layer
Integration Layer is responsible of isolate the Business Layer and the rest of the Middle Tier of the specifics of the connection between the Middle Tier and the Integration Tier.

If the flavour of Integration Tier is changed or a new flavour is added to it only the Integration Layer of the Middle Tier is affected.

#####Integration Layer Current Flavours
Middle Tier can use multiple flavours of Integration Layer, or even a set of them, depending of the Integration Tier flavours.

######JPA
If the Middle Tier will use a Relational Database Management System at Integration Tier, a JPA Flavored Integration Layer is recommended. 

######MyBatis
If the Middle Tier will use a Relational Database Management System at Integration Tier, a MyBatis Flavored Integration Layer is recommended. 

######Web Services
If the Middle Tier will use another Enterprise Application at Integration Tier, a Web Services Flavored Presentation is recommended. 