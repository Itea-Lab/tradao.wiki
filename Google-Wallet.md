# Integration with Google Wallet

## Prerequisites

1. A Google Cloud service account with a key (JSON credentials)
2. A Google Wallet issuer account
3. 

## Ticket creation flow

```mermaid
flowchart TB
    getPassClass   --ERR--> errorPassClass
    getPassClass   --404--> postPassClass
    getPassClass   --YES--> getPassObject
    postPassClass  --ERR--> errorPassClass
    postPassClass  --YES--> getPassObject
    getPassObject  --ERR--> errorPassObject
    getPassObject  --404--> postPassObject
    getPassObject  --YES--> createSaveURL
    postPassObject --ERR--> errorPassObject
    postPassObject --YES--> createSaveURL
```
