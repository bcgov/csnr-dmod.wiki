# Document Management Onboarding Demo

## Vision:

> **For** *<Users>* Agile teams  
> **Who** *<needs>*  need to understand how to utilize ISSS components from application deployed in the OpenShift Container Platform (OCP)  
> **The** *<product>* Document Management Onboarding Demo (DMOD),   
> **Includes a** *<product category>* Showcase application, an OCP Microservice Template, and onboarding documentation  
> **That** *<product benefit. Reason to buy>* provides time savings, code resuse, and establishes an architectural pattern that can be reused on any cloud based platform, as well as showcases all the features provided by the Document Management System (DMS) API  
> **Unlike** *<the current process where...>* the current situation where each team has to repeatedly assess the feasibility of investigating how to use DMS from an application running in OpenShift, and the frequent use of interim solutions   
> **Our product** *<differentiation or value proposition>* will provide the source code, sample configuration, a showcase of a features, and the instructions for onboarding particularly for teams who do not have expert knowledge of OAuth, WebADE, and the DMS component in ISSS.  By removing the difficult hurdle of onboarding it will allow teams to quickly experiment with DMS to determine how well it can solve their complex requirements for managing documents.  

## What is DMOD Producing?

- The [[3 day Hackathon]]
- A showcase application https://dmod.pathfinder.gov.bc.ca  
- Tracking work through trello: https://trello.com/csnrdmod   
- Github Repository: https://github.com/bcgov/csnr-dmod  

## Development Documentation
- Simultaneous Use of [[Stash and Github]]  
     - Stash is used to store WebADE configuration 
- Configuration of [json file](https://apps.nrs.gov.bc.ca/int/stash/projects/DMOD/repos/dmod-webade-cfg/browse/src/main/resources/applicationConfiguration.json?at=refs%2Fheads%2Ffeature%2F1.0.0) 
     - Create two [webade client ids](https://github.com/bcgov/csnr-dmod/wiki/Document-Microservice#pre-requisites), one for the DMOD User Interface and one the DMOD DMS API  
     - Create the [Jenkins credentials](https://apps.nrs.gov.bc.ca/int/confluence/display/CSF/Passwords%2C+Webade+Preferences%2C+Jenkins%2C+and+the+SDK#Passwords,WebadePreferences,Jenkins,andtheSDK-JenkinsCredentials) which contains the usernames and passwords of the JSON file configuration.  
- [Setup Jenkins](https://apps.nrs.gov.bc.ca/int/confluence/display/CSF/Jenkins+Setup) for application deployment <https://apps.nrs.gov.bc.ca/int/jenkins>   
- [[Configure WCC]] (Web Centre Content, by Oracle) to setup location to store documents, used by DMS through the DMS API  
- Utilizing [Jason Web Token (JWT)](https://jwt.io/introduction/) to get a user token from Siteminder/WebADE  
- Sending the User Token to the server side app to be utilised for [[granting roles and permissions]] in that browsing session
- [NRPP Rest Services](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/Consuming+NRPP+REST+Services) such as DMS requires bearer authorization   
- [ISSS NRSOS Documentation on Confluence](https://apps.nrs.gov.bc.ca/int/confluence/display/NRSOSdocs/Natural+Resource+Online+Services+Documentation)  
- [Document Management Services - Business Scenarios](https://apps.nrs.gov.bc.ca/int/confluence/pages/viewpage.action?pageId=18056095)  

## How can I collaborate with the team?  

- [Slack Channel](https://devopspathfinder.slack.com/messages/C8PRV8CP7)  
- [[Team Members]]  

## Information for Developers
* GitHub Readme: [(README.md)](https://github.com/bcgov/csnr-dmod/blob/master/README.md)
* [Document Microservice](https://github.com/bcgov/csnr-dmod/wiki/Document-Microservice) - API Documentation  
* [OpenShift Console](https://console.pathfinder.gov.bc.ca:8443/console/) (Permission Required, need to be in the BCGOV and BCDevOps github organizations.  You can request access through [slack]  (https://devopspathfinder.slack.com/messages/C42F5AW6S/details/))   
* [Specifications for Testing](https://github.com/bcgov/csnr-dmod/tree/master/specifications): Behaviour Driven Design  
* [Application Health Check](http://dmod.gov.bc.ca/health/)    
* Documentation for the [[DevOps Pipeline]] as implemented by the DMOD project  
* [[Overview of Testing]]  
