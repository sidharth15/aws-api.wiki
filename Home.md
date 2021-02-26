Welcome to the aws-api wiki! Here is a high-level architecture of the implemented microservice:
[[images/announcement_arch_diagram.jpg]]

# API Endpoints

In this microservice, we have an announcement API exposing two REST API methods - 
1. **put_announcement**:
  
* Allows us to put an announcement into the database. 
* POST method under '/announcement' resource.

2. **list_announcements**:
* Allows us to list announcements currently in the database, with support for pagination.
* GET method under '/announcements' resource.


The API is setup using API gateway with a non-proxy lambda integration for its backend.
Non-proxy integration was chosen since:
1. this allows for request validation to be done before-hand at the Method Request stage and request mapping at the Integration Request stage. 
2. This allows the backend lambda function to rely on the data received to be valid and focus solely on the business logic required. (Here we only do basic request validation at API Gateway - but a more complex validation process is possible.)
3. Lambda function invocation does not take place unless the request data is valid, thus saving Lambda costs.

# Backend Lambda functions
There are 2 lambda functions corresponding to each of the APIs:
1. put_announcement_function
   Puts the incoming input announcement data into the 'announcements' DynamoDB table.

2. list_announcements_function
   Returns a list of announcements performing a Scan operation on the announcements DynamoDB table.  
A MAX_LIMIT variable is specified to the lambda function that determines the maximum number of items to be returned on a single scan.  

   * If there are more items in the table than the MAX_LIMIT  
   OR  
   * if the size of the total items received at the lambda function during a single scan is larger than 1 MB:  
   a pagination_token is returned to the user. 
   The user can then use this token to resume the scan on a subsequent request.

# Database 
A DynamoDB table is used to store all the incoming announcements data. 
* For the partition key, timestamps are used. This allows for sequential ordering since we are only relying on scan operations to retrieve the announcements. 
* Scans are not preferred, but since the requirement clearly states to allow 'listing' announcements, a scan cannot be avoided.
* The read and write capacity for the table are set to 5 units each for the time being. DynamoDB native autoscaling can be approached when dealing with production workloads.

# Security and IAM
The following resources are created to implement access control and authorization:
* IAM role (For backend lambda functions): Providing access to the Lambda function to access the DynamoDB table & push logs to CloudWatch.
* Inline policies for the above mentioned IAM role.
* IAM role for the error_reporting lambda function (refer Monitoring and Alerts below), which allows access to publish to an SNS topic.
* Lambda Resource-based policy: to provide exclusive function invocation access to API gateway.

The API is not currently having any form of authentication mechanism setup.

# Monitoring and Alerts
For both of the lambda functions, the logs are pushed to Amazon CloudWatch Logs. All Exceptions occuring during runtime are caught in the handler function, logged for error reporting and then rethrown. 

The log groups for the lambda functions are streamed to an error_reporting lambda function. This event-source-mapping has a filter pattern of '?ERROR' to detect error messages in the logs. The error_reporting function then sends out an Email notification to the DevOps engineer with the details of the error, such as the stacktrace and source Lambda function where the error occured.


