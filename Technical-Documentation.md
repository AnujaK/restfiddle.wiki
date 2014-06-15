# RESTFiddle API Documentation

### Workspace

A workspace is a collection of projects. Users can have private or shared workspaces.

**Getting available workspaces**

`GET http://localhost:8080/api/workspaces`

**Creating a workspace**

`POST http://localhost:8080/api/workspaces`

`{"name" : "New Workspace Name"}`

**Updating a workspace**

`PUT http://localhost:8080/api/workspaces/{workspaceId}`

`{ “id” : workspaceId, "name" : “Another Workspace"}`

**Deleting a worksapce**

`DELETE  http://localhost:8080/api/workspaces/{workspaceId}`

