#  1- Story Summary

 The objective of this story is to implement the backend functionality required to create a new Subscription in the system.
 This includes building the following layers:

 Entity

 Repository

 DTO

 Mapper

 Service

 Controller

The service is responsible for handling the subscription creation process using a DTO that is automatically mapped to the entity, with additional fields assigned manually inside the service.

# 2. Scope

###  This story covers:

 Creating the Subscription entity and mapping it to the database table.

 Implementing the SubscriptionRepository interface.

 Building a Subscription DTO to encapsulate incoming request data.

 Implementing a SubscriptionService, Ensuring field mapping between DTO and entity via automatic mapping and manual assignments.

 Creating a REST Controller to expose the endpoint for creating new subscriptions.


#  3. Mapping Layer (MapStruct)

A MapStruct mapper was created to handle conversion between the DTO and the JPA entity.
This ensures clean separation between the API layer and the persistence layer and eliminates manual field-by-field mapping.

Mapper Definition
@Mapper(componentModel = "spring")
public interface IotSubscriptionMapper {

    JpaIotSubscription toEntity(dtoIotSubscription dto);

    dtoIotSubscription toDto(JpaIotSubscription entity);
}

Purpose

Automatically maps matching fields from DTO → Entity.

Simplifies the createNewIotSubscription() service method.

Allows easy conversion in both directions when needed.


#  3- API Endpoint Details
### POST /iot/subscription

This endpoint creates a new IoT subscription using the dtoIotSubscription record.

###  Request Body (JSON)

This is the exact JSON structure that the controller expects because it directly receives dtoIotSubscription:

`{`
  `"subscriptionid": "SUB-001",`
  `"accountId": "ACC-10001",`
  `"iotSubscriptionStatus": "ACTIVE",`
  `"subscriptionName": "IoT Corporate Plan",`
  `"superAdminUsername": "adminUser",`
  `"fullName": "John Doe",`
  `"superAdminCustomerId": "CUST-8891",`
  `"largeBillingAcc": "LARGE-BILL-4455",`
  `"bc": "2025-01-25T12:30:00",`
  `"iotBillingAccounts": ["IOT-BILL-1", "IOT-BILL-2"],`
  `"esdbBillingAccounts": ["ESDB-ACC-10", "ESDB-ACC-11"],`
  `"maximumNumberOfSims": 1000,`
  `"maximumNumberOfAdminUsers": 10,`
  `"maximumNumberOfViewersUsers": 20,`
  `"maximumAddonsNumberOfSims": 200,`
  `"maximumAddonsNumberOfAdminUsers": 3,`
  `"maximumAddonsNumberOfViewersUsers": 5,`
  `"addonsSubscriptionsRef": "ADDON-REF-2025"`
`}`

###  Response

Your controller returns:

`Status: 200 OK`
`Body: empty`

### Curl Command

The curl to test this endpoint is:

`curl -X POST "http://localhost:port/iot/subscription" \`
  `-H "Content-Type: application/json" \`
  `-d '{`
    `"subscriptionid": "SUB-001",`
    `"accountId": "ACC-10001",`
    `"iotSubscriptionStatus": "ACTIVE",`
    `"subscriptionName": "IoT Corporate Plan",`
    `"superAdminUsername": "adminUser",`
    `"fullName": "John Doe",`
    `"superAdminCustomerId": "CUST-8891",`
    `"largeBillingAcc": "LARGE-BILL-4455",`
    `"bc": "2025-01-25T12:30:00",`
    `"iotBillingAccounts": ["IOT-BILL-1", "IOT-BILL-2"],`
    `"esdbBillingAccounts": ["ESDB-ACC-10", "ESDB-ACC-11"],`
    `"maximumNumberOfSims": 1000,`
    `"maximumNumberOfAdminUsers": 10,`
    `"maximumNumberOfViewersUsers": 20,`
    `"maximumAddonsNumberOfSims": 200,`
    `"maximumAddonsNumberOfAdminUsers": 3,`
    `"maximumAddonsNumberOfViewersUsers": 5,`
    `"addonsSubscriptionsRef": "ADDON-REF-2025"`
  `}'`


# 4. End-to-End Flow Description

provisioning cart workflow → Controller → Service → Mapper -> Service -> Repository → Database  // ask about this provesiining

The provisioning sends a POST request with SubscriptionDto JSON.

### Controller 
receives the request and forwards the DTO to the service.

### Service:

maps DTO to entity

assigns other required fields

saves data via the repository

### Repository
 inserts the new subscription into the DB.

### Controller 
returns a success response.



