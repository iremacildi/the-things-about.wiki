## Bookmark Container

@prefix : <#>.  
@prefix dct: <http://purl.org/dc/terms/>.  
@prefix ldp: <http://www.w3.org/ns/ldp#>.  
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.  
@prefix stat: <http://www.w3.org/ns/posix/stat#>.  
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.  
@prefix bookm: <>.  
@prefix tur: <http://www.w3.org/ns/iana/media-types/text/turtle#>.  
  
bookm:  
&emsp;a ldp:BasicContainer, ldp:Container;  
&emsp;dct:created "2022-04-15T23:37:20Z"^^xsd:dateTime;  
&emsp;dct:modified "2022-04-15T23:37:57Z"^^xsd:dateTime;  
&emsp;rdfs:label "Bookmarks";  
&emsp;ldp:contains  
&emsp;&emsp;bookm:writing-tests-with-junit5,  
&emsp;&emsp;bookm:the-dark-knight-2008,  
&emsp;stat:mtime 23432534643.321;  
&emsp;stat:size 1000 .  
bookm:writing-tests-with-junit5  
&emsp;a tur:Resource, ldp:Resource;  
&emsp;dct:modified "2022-04-15T23:37:55Z"^^xsd:dateTime;  
&emsp;stat:mtime 23432534643.321;  
&emsp;stat:size 700 .  
bookm:solid-tutorial  
&emsp;a tur:Resource, ldp:Resource;  
&emsp;dct:modified "2022-04-15T23:37:57Z"^^xsd:dateTime;  
&emsp;stat:mtime 23432534643.321;  
&emsp;stat:size 300 .  

## Bookmark

@prefix : <#>.  
@prefix dct: <http://purl.org/dc/terms/>.  
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.  
@prefix schem: <https://schema.org/>.  
  
:en  
&emsp;a schem:Bookmark;  
&emsp;dct:created "2020-07-17T16:40:24Z"^^xsd:dateTime;  
&emsp;dct:modified "2022-01-17T20:41:40Z"^^xsd:dateTime;  
&emsp;schem:name "Writing Tests With JUnit5";  
&emsp;schem:url "https://www.youtube.com/watch?v=we3zJE3hlWE";  
&emsp;schem:type "Video";  
&emsp;schem:label "School";  
&emsp;schem:comment  
&emsp;&emsp;"In this tutorial we're going to look at features of JUnit 5 that can make it easier for us to write effective and readable automated tests.";  
&emsp;schem:source "Youtube".  