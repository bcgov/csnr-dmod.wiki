# Description
The Document Microservices provides API that bridges applications developed in OpenShift environment to the NRS Document Management Services. NRS Document Management Services API specification can be viewed in [NRS API Store](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin).

The Document Microservices is deployed in OpenShift environment and is only available to be access locally by applications hosted in the same OpenShift Environment.

# Document Microservices Endpoints
### GET /api/documents
* Description: This endpoint return the contents, files, folders of the ROOT directory of the Application. This wraps the /folders/{folderID/browse operation of the NRS Document Management system.
* Parameter: NONE
* Response: JSON format - details of the content is documented in [API Console - Browse Folder Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/browse)

### GET /api/documents/folders/{id}
* Description: This endpoint returns the contents, files, folders of the specified folder id. This is similar to the GET /api/documents endpoint except that this will return the content of the specific folder input
* Parameter: id - id of the folder
* Response: JSON format - details of the content is documented in [Browse Folder Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/browse)

### POST /api/documents/folders
* Description: This endpoint creates a new folder in the ROOT application directory. This wraps the /folders/{folderID} operation of the NRS Document Management system.
* Parameter: JSON format containing the following 
    ```
    {
        "name":"<input new folder name>"
    }
    ```
* Response: JSON format - metadata information of the folder. Documented in [API Console - Post Folder Endpoint](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/create)  

### POST /api/documents/folders/{id}
* Description: This endpoint creates a new child folder of the specified folder id. This is similar to POST /api/documents/folders. This wraps the /folders/{folderID} operation of the NRS Document Management system.
* Parameter: JSON format containing the following 
    ```
    {
        "name":"<input new folder name>"
    }
    ```
* Response: JSON format - metadata information of the folder. Documented in [API Console - Post Folder Endpoint](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/create) 
  
### GET /api/documents/files/{id}
* Description: This endpoint returns the metadata information of the file specified by the input id. This wraps the /files/{fileID} operation of the NRS Document Management system
* Parameter: id - id of the file
* Response: JSON format - details of the content is documented in [API Console - Get File Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FileEndpoints/getMetadata) 

### POST /api/documents/files/{id}
* Description: This endpoint updates the metadata information of the file specified by the input id. Currently, it only supports file updates of the expiryDate and generalVisibility of the documents. If document is to be publish, the generalVisibility need to be set or if the document has to be expire, the expiryDate has to be specified.
* Parameter: JSON format containing the following 
     ```
    {
        "expiryDate":"<input date string in the format yyyy/MM/dd HH:mm:ss>",
        "generalVisibility":"<set to "ExternallyVisible" to have the documents visible to everyone>"
    }
    ```
* Response:  

### POST /api/documents/folders/{id}/files/content
* Description: This endpoint uploads a new file into the specified folder.
* Parameter: file - Multipart Form Data of the file 
* Response: details of the content is documented in [API Console - Post File](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FilesEndpoints/upload)

### PUT /api/documents/files/{id}/content
* Description: 
* Parameter: JSON format containing the following 
    ```
    {
        "expiryDate":"<input date string in the format yyyy/MM/dd HH:mm:ss>",
        "generalVisibility":"<set to "ExternallyVisible" to have the documents visible to everyone>"
    }
    ```







