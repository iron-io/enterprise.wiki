# Iron's client libraries:

### Steps

1) With your newly minted token and project_id:

Prepare your client environment: http://dev.iron.io/mq/reference/configuration/

2) Pick a client library (note: these are being developed alongside mq v3 and aren't "production" perfect yet):

* Go (recommended at the moment): [iron_go3](https://github.com/iron-io/iron_go3)
* .Net: [iron_dotnet](https://github.com/iron-io/iron_dotnet/tree/v3) 
* Ruby: [iron_ruby ???](https://github.com/iron-io/iron_dotnet/tree/v3) 

# SQS support

You can use any SQS client (>= v1.7.0 recommended) by changing the host and using the following as your access key id and secret key id:

```
Access Key Id: `{project_id}:{token}`
Secret Key Id: `{anything, this is ignore}`
```