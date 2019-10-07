The service registry prototype (JSON server) the management of the web services using a **REST API**:



| Request | Column 2 |
| -------- | -------- |
| GET /services     | Get registered web services   |
| GET /services/{id}     | Get web service description   |
| POST /services     | Add new web service   |
| PUT /services/{id}     | Update web service   |
| DELETE /services/{id}     | Remove web service   |
| GET /platforms     | Get platform references from service registry    |
| POST /platforms     | Add platform reference    |
| PUT /platforms     | Update platform reference    |
| DELETE /platforms     | Remove platform reference    |



**Service description:**

 {
        "id": "string",
        "type": "string",
        "url": "string",
        "sources": [
			"string"
		],
		"user": "string",
		"password": "string",
		"DS": "string",
		"platform": "string",
        "platformType": "string"
 }

Attributes:
* The attribute "type" indicates the type of web service:
    * "platform-historic": for platform historical data web services.
    * "independent-storage": for Independent Data Storage databases. IDS instances should be registered as many times as the number of existing databases in the instance (the id should be the database name in each case).
    * "semantic-translator": for IPSM instances.
    * "syntactic-translator": for syntactic translation web services. In this case, the attribute "platformType" indicates the platform type associated with the syntactic translator (the value must be the same as in the corresponding bridge). 
* The attributes "DS" and "platform" correspond to the DS name and type of the platform associated with this web service (for example, universAAL), respectively, and can be used as input parameters in the queries.
* The attribute "sources" contains the identifiers of the IoT platforms associated with a service. In the case of historical data web services, platform data is used to determine the syntactic and semantic translation of the retrieved data.


**Platform description:**

Platforms are described using the same format as in the SIL:

 {
		"id": "string",
		"platformType": "string",
		"baseEndpoint": "string",
		"location": "string",
		"name": "string",
		"downstreamInputAlignmentName": "string",
		"downstreamInputAlignmentVersion": "string",
		"downstreamOutputAlignmentName": "string",
		"downstreamOutputAlignmentVersion": "string",
		"upstreamInputAlignmentName": "string",
		"upstreamInputAlignmentVersion": "string",
		"upstreamOutputAlignmentName": "string",
		"upstreamOutputAlignmentVersion": "string"
 }

The attribute "platformType" defines the syntactic translation of the data. The Alignment attributes define the semantic translation of the data (only upstream alignments are used in historical data translation).


