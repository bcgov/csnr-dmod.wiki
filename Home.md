# Document Management Onboarding Demo

[[Overview]] of the Project

# Development Documentation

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
