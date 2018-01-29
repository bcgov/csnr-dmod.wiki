# Description
The Document Microservices provides API that bridges applications developed in OpenShift environment to the NRS Document Management Services. NRS Document Management Services API specification can be viewed in [NRS API Store](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin).

The Document Microservices is deployed in OpenShift environment and is only available to be access locally by applications hosted in the same OpenShift Environment.

# Document Microservices Endpoints
### GET /api/documents
* Description: This endpoint return the contents, files, folders of the ROOT directory of the Application. This wraps the /folders/{folderID/browse operation of the NRS Document Management system.
* Parameter: NONE
* Response: JSON format - details of the content is documented in [Browse Folder Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/browse)

### GET /api/documents/folders/{id}
* Description: This endpoint returns the contents, files, folders of the specified folder id. This is similar to the GET /api/documents endpoint except that this will return the content of the specific folder input
* Parameter: id - id of the folder
* Response: JSON format - details of the content is documented in [Browse Folder Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/browse)

### POST /api/documents/folders
* Description: This endpoint creates a new folder in the ROOT application directory. This wraps the /folders/{folderID} operation of the NRS Document Management system.
* Parameter: JSON format containing the following 
```
{"name":"<input new folder name>"}
```
* Response: JSON format - metadata information of the folder. Documented in [Post Folder Endpoint](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/create)  
  
### GET /api/documents/files/{id}
* Description: This endpoint returns the metadata information of the file specified by the input id. This wraps the /files/{fileID} operation of the NRS Document Management system
* Parameter: id - id of the file
* Response: JSON format - details of the content is documented in [Get File Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FileEndpoints/getMetadata) 





