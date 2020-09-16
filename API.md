This class represents an AWS API Gateway

```
from sammy import API

a = API(StageName='dev',DefinitionUri='s3://your-bucket/your-swagger.yml',
    CacheClusterEnabled=False,CacheClusterSize=None,Variables={'SOME_VAR':'test'})
```

## Updated Properties:
* AccessLogSetting: _AccessLogSetting_
* Auth: _ApiAuth_
* BinaryMediaTypes: _List_
* CanarySetting: _CanarySetting_
* Cors: _String _ | _CorsConfiguration_
* Domain: _DomainConfiguration_
* EndpointConfiguration: _EndpointConfiguration_
* GatewayResponses: _Map_
* MethodSettings: _MethodSettings_
* MinimumCompressionSize: _Integer_
* Models: _Map_
* Name: _String_
* OpenApiVersion: _String_
* Tags: _Map_
* TracingEnabled: _Boolean_