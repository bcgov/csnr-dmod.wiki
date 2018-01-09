# Document Management Onboarding Demo

## Vision:

> **For** *<Users>* Agile teams  
> **Who**: *<needs>*  need to understand how to utilize ISSS components from application deployed in the OpenShift Container Platform  
> **The**: *<product>* Document Management Onboarding Demo (DMOD), as well as the potential creation of an OCP Microservice Template for using DMS and all related onboarding documentation for new agile teams,  
> **Is a**: *<product category>* Showcase application and a source code repository  
> **That**: *<product benefit. Reason to buy>* provides time savings, code resuse, and etablishes an architectural pattern that can be reused on any cloud based platform, as well as showcases all the features provided by the DMS API, and the WCC hosting of document repository  
> **Unlike**: *<the current process where...>* at the current time where each team has to repeadedly investigate feasibility to use DMS and then often select various different interim solutions  
> **Our product**: *<differentiation or value proposition>* is putting in place a solution that can establish a recommended approach for any team endeavouring to use a software solution to solve their complex requirements for managing documents.  

## Objectives

1. answer the question is it possible for us to connect to the ISSS services from an application deployed in Openshift, and is it recommended. 
     - Any documentation gaps, will be addressed to improve the experience for future teams  
2. If the ISSS to OpenShift connection is possible and recommended, then we want to built out a DMOD microservice that can be reused by future development teams who have the requirements for document management
3. If we are not successful we need to identify what is blocking the solution and take steps to remove any barriers
4. If required, prepare recommendations for interim solutions to achieve document management requirements for applications running in OpenShift

## What is DMOD Producing?
https://dmod.pathfinder.gov.bc.ca

## Development Documentation

- Configuration of [[json file]]
     - Create two [[webade client ids]], one for the DMOD User Interface and one the DMOD DMS API
     - Create the [[Jenkins credentials]] which will be used to deploy the JSON configuration to WEBADE
- [[Setup Jenkins]] for application deployment <https://apps.nrs.gov.bc.ca/int/jenkins>
- Setting up a [[location to store documents]] for WCC (Web Centre Content, by Oracle), used by DMS through the DMS API
- Utilising OAuth to [[get a user token]] from Siteminder/WebADE
- Sending the User Token to the server side app to be utilised for [[granting roles and permissions]] in that browsing session
- Create a [[bearer authorisation]] to use when performing actions in DMS
- [ISSS NRSOS Documentation on Confluence](https://apps.nrs.gov.bc.ca/int/confluence/display/NRSOSdocs/NRS+Online+Services+Documentation)
- [Document Management Services - Business Scenarios](https://apps.nrs.gov.bc.ca/int/confluence/pages/viewpage.action?pageId=18056097)
