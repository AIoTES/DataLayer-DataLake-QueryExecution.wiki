The query component of the Data Lake makes use of syntactic translation web services to convert the retrieved data into the AIoTES JSON-LD format. These web services are defined for a specific platform type and must implement the following methods:

* POST /translate: syntactic translation from the platform's format to the AIoTES JSON-LD format. 
* POST /formatx: syntactic translation from the AIoTES JSON-LD format into the platform's specific format. 
* GET /type:  get associated platform type value (for the service registration). This method returns the value of the platform's bridge label.
