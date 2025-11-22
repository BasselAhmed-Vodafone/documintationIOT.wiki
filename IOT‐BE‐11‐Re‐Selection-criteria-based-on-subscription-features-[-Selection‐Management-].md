# **Story Documentation: Re-Selection Criteria Based on Subscription Features [Selection-Management]**

This document covers the full backend implementation for the Selection-Management Module, including two API endpoints, request/response structures, validation logic, processing rules, and update behavior for SIMs and subscriptions.

# **Story Summary**

The objective of this story is to implement SIM selection management for IoT and ESDB sub accounts.
This includes:

> API to retrieve all SIMs (managed & unmanaged) for all IoT/ESDB Sub-Billing-Accounts

> API to submit SIM re-selection, applying business rules based on subscription tier and reselection window

> Updating:

> > Subscription managed SIM counts
> > Subscription selected SIM counts
> > Managed billing accounts
> > Reselection flags
> > Individual SIM management state

 # **Scope**

Fetch all IOT & ESDB sub-billing accounts + their SIMs

Get subscription information (max Sims, max sim addons, reselection window, flags)

Submit re-selection request and validate:

Tier limits

Deselection window rules if in reselection window

Counting logic

Update DB:

1. Subscription (managed sims, selected sims, reselection flag, managed iot/esdb billing accounts)

2. IOT_PROFILE (SIM status)

# ** API #1: View Selection-Management Screen**
### Request 
GET /onboarding/{account_id}/selection-management/view

Retrieves all required subscription, billing-account, and SIM information.

### Response Structure
{
  "accountId": "ACC-10001",
  "subscriptionId": "SUB-55001",
  "fullName": "John Doe",
  "userId": "adminUser",
  "maximumSIMs": 1000,
  "managedSIMs": 450,
  "reselection_allowed_after_date": "2025-03-30",
  "reselection_allowed": true,
  "billingAccounts": [
    {
      "subBillingAccount": "IOT-BILL-001",
      "type": "IOT",
      "providerMSISDN": NULL,
      "managedSIMs": [
        "01000770000"
      ],
      "unmanagedSIMs": [
        "01000770096","01000770097","010007700998"
      ]
    },
    {
      "subBillingAccount": "ESDB-BILL-9001",
      "type": "ESDB",
      "providerMSISDN": "01000770099",
      "managedSIMs": [
        "01000770092","01000770091"
      ],
      "unmanagedSIMs": [
        "01000770094","01000770095","01000770096"
      ]
    }
  ]
}

### Curl Example
curl -X GET "http://localhost:8080/onboarding/ACC-10001/selection-management/view"


# **API #2: Submit Selection-Management Changes**
POST /onboarding/{account_id}/selection-management/submit

This endpoint receives new SIM selections/deselections per sub-billing account.

### Request Body
{
  "selectedSubAccounts": [
    {
      "subAccountId": "6.130641.19.21.100007",
      "newSelectedSims": ["1069189248"],
      "newDeSelectedSims": ["1016841023"]
    }
  ],
  "totalSelectedSims": 1,
  "reselected": false
}'  

###  Response (Success)
{
  "status": "SUCCESS",
  "message": "Selection management updated successfully"
}

###  Curl Example
curl -X POST "http://localhost:port/onboarding/ACC-21400394/selection-management/submit" \
-H "Content-Type: application/json" \
-d '{
  "selectedSubAccounts": [
    {
      "subAccountId": "6.130641.19.21.100007",
      "newSelectedSims": ["1069189248"],
      "newDeSelectedSims": ["1016841023"]
    }
  ],
  "totalSelectedSims": 1,
  "reselected": false
}'  

# **Business Logic (Validation Rules)**

After receiving a submission request, the system must validate the following:
## validating sub accounts belong to account id and sims belong to these subs accounts

we need to make sure that account id contain these sub accounts and sims belong to sub accounts in request

##  Validate Subscription Tier Rules
###  If OUTSIDE the deselection window:

Deselected SIMs still count toward the total managed SIMs.

Formula:

newMangedSims = managedSimsNumber + addonsManagedSimsNumber+ newReselectedSimsRequest;

but to be able to know the real selected sims we need to calculate real selected sims

selected sims = new managed sims - deleted sims number

(Since deselect doesn't reduce count)

###  If WITHIN the deselection window:

Deselected SIMs do NOT count.

Reselection flag must be updated → False

Formula:

newMangedSims = curruntSelectedSimsNumber + addonsManagedSimsNumber + newReselectedSimsRequest - deletedSimsRequest;


### ❌ If Managed sims > Maximum Allowed SIMs + Maximum allowed addons sims → ERROR

Return:

{
  "status": "ERROR",
  "message": "Exceeded allowed SIMs. Requested: #no. of sims in request, Allowed: # no of sims allowed in subscription tier"
}

### managed addons and count sims 

if count of sims is allowed but it the tier of sims is less than the total allowed then but the remaining sims in count of managed addons sim 



# **Subscription Update Rules**

### After a successful validation:

 Update subscription in DB

Update current managed SIM count
update selected sims
update managed addon sims
Update Managed IOT Billing-Accounts
Update Managed ESDB Billing-Accounts
Update reselection allowed flag Set false if customer performed a deselection within allowed window


# **SIM-Level Updates (IOT_PROFILE)**

For each SIM:

 NEW Selected SIMs

Managed = "Y"


NEW De-Selected SIMs

Managed = "N"

# **End-to-End Flow Summary**


Frontend → Submit Selection Request
     |
     V
Backend → Validates Tier Rules
     |
     +-- inside deselection window ?
     |       |
     |       +-- update reselection_allowed flag
     |
     V
Update Subscription Fields
     |
     V
Update SIM Profiles (IOT_PROFILE)
     |
     V
Return Success Response

