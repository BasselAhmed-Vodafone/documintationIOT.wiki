# **Story Documentation: After Bundle Services, Device Type & Regional Distribution**

This document provides details for the dashboard widgets and analytics APIs including After-Bundle Services, Device Type, and Regional Distribution.

# **Story Summary**

## The objective of this story is to provide backend endpoints that support:

### After-Bundle Services

Summary of SIMs under stop internet, follow-up, and throttling services

Detailed view per sub-billing account with pagination

Dynamic search & export capabilities

### Device Type Analytics

Count of SIMs per device type for a sub-billing account

### Regional Distribution Analytics

Count of SIMs per region for a sub-billing account

The APIs validate sub-account ownership and return data for both IOT and ESDB managed accounts.


# **API #1: After Bundle Services Summary**
GET /dashboard/{account-id}/After-Bundle-Services/summary?subbillingaccount={sub-billing-account}
Description

Returns a summary of After-Bundle services for a given sub-billing account:

Stop Internet

Follow-Up

Throttling

### Response
{
  "StopInternet": 50,
  "Followup": 40,
  "Throttling": 5
}
### Curl Example
curl -X GET "http://localhost:8080/dashboard/ACC-10001/After-Bundle-Services/summary?subbillingaccount=SUB-001" 


### **API #2: After Bundle Services Details (Paginated)**
GET /dashboard/{account-id}/After-Bundle-Services/details
### Parameters

subbillingaccount (required)

pagesize (optional)

page (optional)

### Response (Paginated)
[
  {
    "simNumber": "0100123456",
    "rateplanName": "IOT15",
    "afterBundle": ["FollowUp", "Stop Internet"]
  },
  {
    "simNumber": "0100123457",
    "rateplanName": "IOT10",
    "afterBundle": ["FollowUp"]
  }
]

### Curl Example
curl -X GET "http://localhost:8080/dashboard/ACC-10001/After-Bundle-Services/details?subbillingaccount=SUB-001&pagesize=10&page=0" 

### **API #3: After Bundle Services Search**
GET /dashboard/{account-id}/After-Bundle-Services/{sub-billing-account}/search
Parameters

subbillingaccount

searchKey (rateplan or SIM)

value (search term)

pagesize (optional)

page (optional)

### Response (Paginated)
[
  {
    "simNumber": "0100123456",
    "rateplanName": "IOT15",
    "afterBundle": ["FollowUp", "Stop Internet"]
  },
  {
    "simNumber": "0100123457",
    "rateplanName": "IOT10",
    "afterBundle": ["FollowUp"]
  }
]

### Curl Example
curl -X GET "http://localhost:8080/dashboard/ACC-10001/After-Bundle-Services/SUB-001/search?searchKey=rateplan&value=IOT15&pagesize=10&page=0" 


### **Export After Bundle Services**
POST /dashboard/{account-id}/After-Bundle-Services/details/export


### Response (Paginated)
[
  {
    "simNumber": "0100123456",
    "rateplanName": "IOT15",
    "afterBundle": ["FollowUp", "Stop Internet"]
  },
  {
    "simNumber": "0100123457",
    "rateplanName": "IOT10",
    "afterBundle": ["FollowUp"]
  }
]
 
### Curl Example
curl -X POST "http://localhost:8080/dashboard/ACC-10001/After-Bundle-Services/details/export?subbillingaccount=SUB-001" 



# **API #5: Device Type Analytics**
GET /dashboard/{account-id}/Device-Type
### Description

Returns the count of SIMs per device type for a given sub-billing account.

### Response
[
  {
    "deviceType": "IOT-Meter",
    "count": 150
  },
  {
    "deviceType": "Sensor-X",
    "count": 200
  }
]

### Curl Example
curl -X GET "http://localhost:8080/dashboard/ACC-10001/Device-Type?subbillingaccount=SUB-001" 


# **API #6: Regional Distribution Analytics**
GET /dashboard/{account-id}/Regional-Distribution
### Description

Returns the count of SIMs per region for a given sub-billing account.

### Response
[
  {
    "region": "North",
    "count": 120
  },
  {
    "region": "South",
    "count": 230
  }
]

### Curl Example
curl -X GET "http://localhost:8080/dashboard/ACC-10001/Regional-Distribution?subbillingaccount=SUB-001" \


# **Validation**

All APIs validate the sub-account against the subscription
If validation fails, API returns EntityNotFoundException




  

