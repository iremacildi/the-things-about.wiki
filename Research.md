This section is a summary of my previous works as term papers on Linked Data and MIT Solid Projects. These works form the basis of the project. You can also reach the original versions of the papers by using the links below.  

[SWE577-Paper-2021S.pdf](https://github.com/iremacildi/BOUN-SWE599/files/8191242/SWE577-Paper-2021S-ACILDIDEMIR-IREM.pdf)  
[SWE578-Paper-2021F.pdf](https://github.com/iremacildi/BOUN-SWE599/files/8191246/SWE578-Paper-2021F-ACILDIDEMIR-IREM.pdf)  

:open_book: [Resources](https://github.com/iremacildi/BOUN-SWE599/wiki/Related-Resources)  

---
## About Web

The World-Wide Web has been invented in the late 20th century by Sir Tim Berners-Lee. The main goal was sharing data without constraints such as sharing human knowledge with anyone. In the beginning, it was used for sharing data only on web pages, but the dream was to build a structure that links data from different sources by using relations. So anyone or any computer could have reached any kind of information by navigating through resources by using relations or in other words 'links', and would find answers for almost all kinds of questions. Even though it was not called with this name then, this structure is named as 'decentralized web' now because the data could be found anywhere, any source. However, currently, the data have owners who can be called 'tech giants'. On the other hand, we know that the web can be decentralized again because it has been built with this perspective. 

## What is Decentralized Web?

In today's world, unfortunately, the web is still centralized. We all have to provide our personal data to be able to use an online application. If a person wants to listen to music by using an online platform, this person should give their personal information and the platform keeps their music data such as playlists, favorite genres, etc on its own. This structure makes it impossible to change to another platform because we can't move our data such as our favorite songs, playlists, history, etc. to another platform. The company with the most data is the company that holds the power, and it sets the rules. This is the main problem in the centralized web. The data, even almost the control of the web itself is just on a few companies. On the other hand, if we would keep our own data and there would be a standard for every web application to access those data, we could easily switch between the tools by providing access to our data for the new application. This is a brief explanation for the decentralized web. This solution was put forward by Sir Tim Berners-Lee and is now supported by the Solid Project developed at MIT. The structure is based on a rule set known as Solid Principles. According to these principles, the data is decentralized, and the ownership belongs to their true owners, the users.  

According to Solid Principles, every user will have a personal 'pod' to keep their data, and they will sign up for web applications by using their pod addresses. The access permission and the data itself will be managed from this pod by the user. For example, if the user changed their phone number, they will change it on their pod, so every permitted application will use the new phone number when necessary. The applications will not keep any data on their own, and for example, when a user created a playlist this playlist will be saved on the personal pod. Thus, the user will be able to switch to another application easily, because this application will access the playlist data when the user allows it.

![podrepresentation](https://user-images.githubusercontent.com/6725424/156935647-909c855d-1d84-4451-9b74-8ce81b0cfbe5.png)
###### Pod Representation. Source: [solidproject.org](https://solidproject.org/)    

![comparison](https://user-images.githubusercontent.com/6725424/156935657-448b7426-6ca0-490b-b08e-b06497a1f411.png)  
###### Comparison of centralized and decentralized web. Source: [verborgh.org](https://ruben.verborgh.org/articles/redecentralizing-the-web/)  

## Linked Data

Solid is the abbreviation form of Social Linked Data. It is a set of rules and specifications for developing decentralized apps, servers, clients using Linked Data principles on existing web standards. So, what is linked data and how does it be used to develop decentralized web applications? 

A web page keeps the data and its data is understandable for humans. We see a link on a web page and click on it to direct us to another page, and we can easily understand how those pages and information are related to each other. However, computers cannot understand the relation between these unstructured big data stack which is kept in different kinds of format. For example, when we want to learn what is HTTP Protocol, we can find an HTML page for this information, and probably this page would be mentioning Tim Berners-Lee as well. On the other hand, we can search for information about Tim Berners-Lee and we find on that page The Queen’s College which is the school Tim Berners-Lee graduated from. A human can build a relationship between this information. However, do computers know what kind of relationship is there, between HTTP Protocol and The Queen’s College? If we ask ‘Where did the HTTP inventor graduate from?’ to the computer, would it find an answer if it is never asked before on any HTML page? Without Linked Data, the answer would be probably ‘no’, but now the answer is definitely ‘yes’. Briefly, the terminology of Linked Data is about creating relationships between data on the web in order to make the data understandable to computers. 

Linked Data idea is also designed and shared by Sir Tim Berners-Lee. The idea is to create a global information repository.  
The rules he described are below. 
* Use URIs as names for things
* Use HTTP URIs so that people can look up those names
* When someone looks up a URI, provide useful information, using the standards (RDF, SPARQL)
* Include links to other URIs, so that they can discover more things  

![graph](https://user-images.githubusercontent.com/6725424/156945160-dd927cda-3d00-477e-945f-76ce1d58ebc6.png)  
###### Linked Data graph representation.  

Some of the terms about Linked Data can be found below to understand the structure behind.  

* RDF  

* Vocabularies  

* Ontologies  

* SPARQL  

* JSON-LD

 