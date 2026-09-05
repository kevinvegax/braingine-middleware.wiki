- Which SAP products are you gonna use
- Are you gonna give us environments?
- Which protocol? OData, SOAP, RFC/RPC,
- Where do I need to send the alert?

App Flow
Bringine sends alert that a product is not in the specific location to middleware, so middleware needs a post call to receive this data, middleware is gonna get the product stock to SAP and the middleware has to decide if will send an alert or not