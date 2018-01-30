# Description
The Document Microservices provide an API that bridges applications developed in the OpenShift environment to the NRS Document Management Services.  The NRS Document Management Services API specification can be viewed at [NRS API Store](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin).

The Document Microservices are deployed in the OpenShift environment and areonly available to be accessed locally by applications hosted in the same OpenShift Environment.

# Document Microservices Endpoints
### GET /api/documents
* Description: This endpoint returns the contents, files, folders of the ROOT directory of the Application.  This wraps the /folders/{folderID/browse operation of the NRS Document Management system.
* Parameter: NONE
* Response: JSON format - details of the content is documented in [API Console - Browse Folder Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/browse)

### GET /api/documents/folders/{id}
* Description: This endpoint returns the contents, files, folders of the specified folder id.  This is similar to the GET /api/documents endpoint except that this will return the content of the specific folder input.
* Parameter: id - id of the folder
* Response: JSON format - details of the content is documented in [Browse Folder Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/browse)

### POST /api/documents/folders
* Description: This endpoint creates a new folder in the ROOT application directory.  This wraps the /folders/{folderID} operation of the NRS Document Management system.
* Parameter: JSON format containing the following: 
    ```
    {
        "name":"<input new folder name>"
    }
    ```
* Response: JSON format - metadata information of the folder.  Documented in [API Console - Post Folder Endpoint](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/create)  

### POST /api/documents/folders/{id}
* Description: This endpoint creates a new child folder of the specified folder id.  This is similar to POST /api/documents/folders. This wraps the /folders/{folderID} operation of the NRS Document Management system.
* Parameter: JSON format containing the following:
    ```
    {
        "name":"<input new folder name>"
    }
    ```
* Response: JSON format - metadata information of the folder. Documented in [API Console - Post Folder Endpoint](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FolderEndpoints/create) 
  
### GET /api/documents/files/{id}
* Description: This endpoint returns the metadata information of the file specified by the input id.  This wraps the /files/{fileID} operation of the NRS Document Management system.
* Parameter: id - id of the file.
* Response: JSON format - details of the content is documented in [API Console - Get File Endpoints](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FileEndpoints/getMetadata) 

### POST /api/documents/files/{id}
* Description: This endpoint updates the metadata information of the file specified by the input id.  Currently, it only supports file updates of the expiryDate and generalVisibility of a document. If a document is to be published, the generalVisibility need to be set or if the document is to be expired, the expiryDate has to be specified.
* Parameter: JSON format containing the following:
     ```
    {
        "expiryDate":"<input date string in the format yyyy/MM/dd HH:mm:ss>",
        "generalVisibility":"<set to "ExternallyVisible" to have the documents visible to everyone>"
    }
    ```
* Response:  

### POST /api/documents/folders/{id}/files/content
* Description: This endpoint uploads a new file into the specified folder.
* Parameter: file - Multipart Form Data of the file. 
* Response: JSON format - details of the file metadata are documented in [API Console - Post File](https://i1apistore.nrs.gov.bc.ca/store/apis/info?name=dms-api&version=v1&provider=admin#!/FilesEndpoints/upload)

### PUT /api/documents/files/{id}/content
* Description: This endpoint update the content of the file specified by the file id. 
* Parameter: file - Multipart Form Data of the file. 
* Response: JSON format - output is the same as the POST /api/documents/folders/{id}/files/content

# Use Cases for the ExampleMeanApp application
## Displaying files and folders
* To display files and folders stored in the ROOT application directory, the operation GET /api/documents should be invoked.
* If the generalVisibility of the folder and file is not "ExternallyVisible", the files and folders will only be displayed for users that belong to the DMOD_USER group.

## Displaying content of the folders
* To display the content of the folder, the operation GET /api/documents/folders/{id} where id is the folder id should be invoked.

## Publishing files
* To make the file visible for the rest of the users, the operation PUT /api/documents/files/{id} with parameter generalVisibility set to ExternallyVisible should be invoked.

 







