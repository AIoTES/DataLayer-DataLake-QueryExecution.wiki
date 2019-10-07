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

The parameter "type" indicates the type of web service:
* "platform-historic": for platform historical data web services.
* "independent-storage": for Independent Data Storage databases. IDS instances should be registered as many times as the number of existing databases in the instance (the id should be the database name in each case).
* "semantic-translator": for IPSM instances.
* "syntactic-translator": for syntactic translation web services. In this case, the attribute "platformType" indicates the platform type associated with the syntactic translator (the value must be the same as in the corresponding bridge).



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


