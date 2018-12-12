## Authentication Service APIs
The Authentication Service APIs provides the user management and Token authorities APIs.

> Base URL : **"/api/"**
### User Management API
The Authentication component provides web services for CRUD user account.

<table>
<tr><td>[[Register User|REST API : Register User]]</td><td>POST</td><td>/api/register</td></tr>
<tr><td colspan="3">Register new user.</td></tr>
</table>
<table>
<tr><td>[[Activate User|Activate User]]</td><td>GET</td><td>/api/activate</td></tr>
<tr><td colspan="3">Activate the registered user.</td></tr>
</table>
<table>
<tr><td>[[Update User|Update User]]</td><td>PUT</td><td>/api/users</td></tr>
<tr><td colspan="3">Update an existing user.</td></tr>
</table>
<table>
<tr><td>[[Retrieve Users|Retrieve Users]]</td><td>GET</td><td>/api/users</td></tr>
<tr><td colspan="3">Get all registered users.</td></tr>
</table>
<table>
<tr><td>[[Retrieve Login User|Retrieve Login User]]</td><td>GET</td><td>/api/users/{login}</td></tr>
<tr><td colspan="3">Get the "login" user.</td></tr>
</table>
<table>
<tr><td>[[Delete User|Delete User]]</td><td>DELETE</td><td>/api/users/{login}</td></tr>
<tr><td colspan="3">Delete the "login" user.</td></tr>
</table>

### Token Authorities APIs
The Authentication component provides also Rest APIs to manage Token-Authorities used in the context of the Eclipse IDE Plugin.

<table>
<tr><td>[[Generate Token Authorities|REST API : Generate Token Authorities]]</td><td>POST</td><td>/api/token-authorities/generate-token</td></tr>
<tr><td colspan="3">Generate new token authorities.</td></tr>
</table>
<table>
<tr><td>[[Retrieve Token Authorities|REST API : Retrieve Token Authorities]]</td><td>GET</td><td>/api/token-authorities</td></tr>
<tr><td colspan="3">Retrieve all the registered tokens.</td></tr>
</table>
<table>
<tr><td>[[Retrieve Specific Token Authorities|REST API : Retrieve Specific Token Authorities]]</td><td>GET</td><td>/api/token-authorities/{label}</td></tr>
<tr><td colspan="3">Retrieve specific token authorities.</td></tr>
</table>
<table>
<tr><td>[[Delete Token Authorities|REST API : Delete Token Authorities]]</td><td>DELETE</td><td>/api/token-authorities/{label}</td></tr>
<tr><td colspan="3">Delete token authorities.</td></tr>
</table>
<table>
<tr><td>[[Check Token Authorities Validity|REST API : Check Token Authorities Validity]]</td><td>GET</td><td>/api/token-authorities/{check-token}</td></tr>
<tr><td colspan="3">Check if token authorities is valid.</td></tr>
</table>
<table>

## Project Administration APIs
The Administration APIs provides services related to platform administration and registration of projects to  be analyse by the platform.

> Base URL : **"/administration/"**

### Project Management
Manage registration of projects analysed by the platform.

<table>
<tr><td>[[Projects List|REST API : Projects List]]</td><td>GET</td> <td> /administration/projects/{page}</td></tr>
<tr><td colspan="3">Retrieve a list of monitored projects.</td></tr>
</table>

<table>
<tr><td>[[Project Search|REST API : Project Search]]</td><td>GET</td> <td> /administration/projects/search</td></tr>
<tr><td colspan="3">Retrieve a list of monitored projects base on a search query</td></tr>
</table>

<table>
<tr><td>[[Project|REST API : Project]]</td><td>GET</td> <td> /administration/projects/{projectId}</td></tr>
<tr><td colspan="3">Retrieve the metadata of a specific project.</td></tr>
</table>

<table>
<tr><td>[[Import Project|REST API : Import Project]]</td><td>POST</td> <td> /administration/projects/import</td></tr>
<tr><td colspan="3">Import a new project to be analyzed by the platform. Take as input the URL of the repository of the project to import.</td></tr>
</table>

<table>
<tr><td>[[Register Project|REST API : Register Project]]</td><td>POST</td> <td> /administration/projects/register</td></tr>
<tr><td colspan="3">Register a new project to be analyzed by the platform. Take as input the definition of project to analyse.</td></tr>
</table>

### Project Analysis
Analyse projects registered on the platform.

<table>
<tr><td>[[Create Analysis Task|REST API : Create Analysis Task]]</td><td>POST</td> <td> /administration/task/create</td></tr>
<tr><td colspan="3">Create a new analysis task.</td></tr>
</table>

<table>
<tr><td>[[Update Analysis Task|REST API : Update Analysis Task]]</td><td>PUT</td> <td> /administration/task/update</td></tr>
<tr><td colspan="3">Update an analysis task.</td></tr>
</table>

<table>
<tr><td>[[Start Analysis Task|REST API : Start Analysis Task]]</td><td>POST</td> <td> /administration/task/start</td></tr>
<tr><td colspan="3">Start an analysis task.</td></tr>
</table>

<table>
<tr><td>[[Stop Analysis Task|REST API : Stop Analysis Task]]</td><td>POST</td> <td> /administration/task/stop</td></tr>
<tr><td colspan="3">Stop an analysis task.</td></tr>
</table>

<table>
<tr><td>[[Reset Analysis Task|REST API : Reset Analysis Task]]</td><td>POST</td> <td> /administration/task/reset</td></tr>
<tr><td colspan="3">Reset an analysis task.</td></tr>
</table>

<table>
<tr><td>[[Delete Analysis Task|REST API : Delete Analysis Task]]</td><td>DELETE</td> <td> /administration/task/delete/{analysisTaskId}</td></tr>
<tr><td colspan="3">Delete an analysis task.</td></tr>
</table>

<table>
<tr><td>[[Analysis Tasks List|REST API : Analysis Tasks List]]</td><td>GET</td> <td> /analysis/tasks</td></tr>
<tr><td colspan="3">Retrieve a list of analysis tasks.</td></tr>
</table>

<table>
<tr><td>[[Analysis Task|REST API : Analysis Task]]</td><td>GET</td> <td>/analysis/task/{analysistaskid}</td></tr>
<tr><td colspan="3">Retrieve an analysis task by Id.</td></tr>
</table>

<table>
<tr><td>[[Analysis Tasks List By Project|REST API : Analysis Tasks List By Project]]</td><td>GET</td> <td> /analysis/tasks/project/{projectid}</td></tr>
<tr><td colspan="3">Retrieve a list of analysis tasks by project.</td></tr>
</table>

<table>
<tr><td>[[Analysis Tasks Status By Project|REST API : Analysis Tasks Status By Project]]</td><td>GET</td> <td> /analysis/tasks/status/project/{projectid}</td></tr>
<tr><td colspan="3">Retrieve a gloabl status of the analysis tasks by project.</td></tr>
</table>

<table>
<tr><td>[[Workers List|REST API : Workers List]]</td><td>GET</td> <td> /analysis/workers</td></tr>
<tr><td colspan="3">Retrieve a list of workers.</td></tr>
</table>

<table>
<tr><td>[[Metric Providers List|REST API : Metric Providers List]]</td><td>GET</td> <td> /analysis/metricproviders</td></tr>
<tr><td colspan="3">Retrieve a list of Metric Providers.</td></tr>
</table>

<table>
<tr><td>[[Promote Analysis Task|REST API : Promote Analysis Task]]</td><td>DELETE</td> <td> /analysis/task/promote/{analysisTaskId}</td></tr>
<tr><td colspan="3">Push up an analysis task in Workers Queue.</td></tr>
</table>

<table>
<tr><td>[[Demote Analysis Task|REST API : Demote Analysis Task]]</td><td>DELETE</td> <td> /analysis/task/demote/{analysisTaskId}</td></tr>
<tr><td colspan="3">Push down an analysis task in Workers Queue.</td></tr>
</table>

<table>
<tr><td>[[Push Analysis Task On Worker|REST API : Push Analysis Task On Worker]]</td><td>DELETE</td> <td> /analysis/task/pushOnWorker/{analysisTaskId}/w/{workerId}</td></tr>
<tr><td colspan="3">Force the execution of an analysis task by a worker.</td></tr>
</table>

## Metrics Provider API
Access to Mertics collected  by the Metrics Provider component.

<table>
<tr><td>[[List of Metrics|REST API : List of Metrics]]</td><td>GET</td> <td> /metricprovider/metrics</td></tr>
<tr><td colspan="3">Retrieve a list of the visualisable metric providers supported by the plat-
form. It includes information about how the metric provider should be visualised</td></tr>
</table>


<table>
<tr><td>[[List of Raw Metrics|REST API : List of Raw Metrics]]</td><td>GET</td> <td> /metricprovider/raw/metrics</td></tr>
<tr><td colspan="3">Retrieve a list of the all of the metric providers supported by the plat-
form.</td></tr>
</table>

<table>
<tr><td>[[List of Metric Visualisation | REST API : List of Metric Visualisation]]</td><td>GET</td> <td> /metricprovider/projects/p/{projectId}/m/{metricId}</td></tr>
<tr><td colspan="3">Retrieve the visualisation of a specific project metric provider. Visuali-
sations are defined in the MetVis language</td></tr>
</table>

<table>
<tr><td>[[List of Factoids|REST API : List of Factoids]]</td><td>GET</td> <td> /metricprovider/factoids</td></tr>
<tr><td colspan="3">Retrieve a list of factoids supported by the platform.</td></tr>
</table>

<table>
<tr><td>[[List of Project Factoids|REST API : List of Project Factoids]]</td><td>GET</td> <td> /metricprovider/projects/p/{projectId}/f</td></tr>
<tr><td colspan="3">Retrieve the data of a specific factoid for a project.</td></tr>
</table>

<table>
<tr><td>[[Metric  Data|REST API : Metric Provider]]</td><td>GET</td> <td> /metricprovider/raw/projects/p/{projectId}/m/{metricId}</td></tr>
<tr><td colspan="3">Retrieve the raw data of a project’s metric provider. This is essentially a
JSON dump of the metric provider’s MongoDB collection.</td></tr>
</table>

## Korkflow Execution Engine API

## Knowledge Base API
<table>
<tr><td>[[List of analyzed artifacts|REST API : List of artifacts]]</td><td>GET</td> <td> /api/artifacts</td></tr>
<tr><td colspan="3">Retrieve a list of monitored artifacts.</td></tr>
</table>

<table>
<tr><td>[[List of similar artifacts|REST API : List of similar artifacts]]</td><td>GET</td> <td> 
/api/recommendation/similar/p/{id}/m/{sim_method}/n/{num}
</td></tr>
<tr><td colspan="3">This resource is used to retrieve projects that are similar to a given project.</td></tr>
</table>

## DevOps Dashboard API




