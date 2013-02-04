##Deployment and Tiers
Appverse Web is build using a multitier architecture pattern, either using a three tier architecture or being part of a more complex n-tier architecture.

###Multitier Architecture 

> N-tier application architecture provides a model by which developers can create flexible and reusable applications. By segregating an application into tiers, developers acquire the option of modifying or adding a specific tier, instead of reworking the entire application. 

> Three-tier architectures typically comprise a Presentation Tier, a Middle Tier and a Integration Tier. 

![alt text](http://appverse.github.com/appverse-web/images/Physical View.png "Physical View")
 
* Presentation Tier could be deployed in a web browser , a smartphone or tablet device or in a application server that consumes the application data, or even in a combination of these.

* Middle Tier is deployed in a application server that often is behind a web server in a intranet protected by a firewall.

* Integration tier could be deployed at a Database Management System or in a another application server probably behind a firewall.

##Tiers and Concerns

Every tier is responsible of certain concerns

###Separation of Concerns

> Separation of concerns (SoC) is a design principle for separating a computer program into distinct sections, such that each section addresses a separate concern. A concern is a set of information that affects the code of a computer program. A program that embodies SoC well is called a modular program. Modularity, and hence separation of concerns, is achieved by encapsulating information inside a section of code that has a well defined interface. 
 

![alt text](http://appverse.github.com/appverse-web/images/Conceptual View.png "Conceptual View")
 
* Presentation tier is responsible of presentation logic, that is render the data provided by the middle tier into presentation specifics and react to the user interaction that might need calling to middle tier to feed more data

* Middle tier is responsible for business logic, authentication, authorization and security. Receives calls from the presentation tier and delegates into the integration tier to retrieve and save data, transforms these data following the application business rules and performs some services as authentication, authorization and security

* Integration tier is responsible for data storage and data retrieval specifics.


##Concerns, Layers and Technologies

In order to provide its responsibilities, middle tier is layered and some technologies are used.
Middle tier use three layers, presentation layer, business layer and integration layer
Tiers and Layers 

###Tiers and Layers

> Logical layers are merely a way of organizing your code. Typical layers include Presentation, Business and Integration. When we’re talking about layers, we’re only talking about logical organization of code. In no way is it implied that these layers might run on different computers or in different processes on a single computer or even in a single process on a single computer. All we are doing is discussing a way of organizing a code into a set of layers defined by specific function.

>Physical tiers however, are only about where the code runs. Specifically, tiers are places where layers are deployed and where layers run. In other words, tiers are the physical deployment of layers
 

![alt text](http://appverse.github.com/appverse-web/images/Technological View.png "Technological View")
