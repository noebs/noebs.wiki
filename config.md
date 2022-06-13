# Configuring noebs and the code structure

Noebs strives to follow a simple and intuitive structure:
- `/consumer` includes EBS Consumer Web Service APIs
- `ebs_service.go` includes EBS Merchant Web Service APIs
- We are using Sqlite as a base database, you can however replace it with whatever database you might prefer (e.g. MySQL, PostgreSQL, etc.)


## EBS IPs

EBS ips are protected behind a signed NDA and are not available for public use. That is bullshit, but it is what it is. To make noebs more resuable and to also bypass that, we are using config files placed under `/ebs_fields/.secrets.json`. Without them, noebs won't even build. They are compiled in the build stage and statically linked to the binary. 


### Sample config file

```json
{
    "is_testing": true,
    "jwt_secret": "my_top_secret",
    "is_consumer_prod": false,
    "qr": "ewewew:wq"
}
```


### .secrets Fields

| Field | Value | Description |
|---------|-------|----------|
| is_testing | boolean | indicates whether linking to EBS production servers or not |
| jwt_secret | string | Json Web Token (JWT) secret used to sign JWT tokens |
| is_consumer_prod | boolean | indicates whether linking to EBS Consumer production servers or not |
| qr | string | EBS IPIN service endpoint |

