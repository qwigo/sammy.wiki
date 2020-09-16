This class represents an AWS Lambda function

```
from sammy import Function

f = Function('testpublish',Handler='s3imageresize.handler',
             Runtime='python3.6',
             CodeUri='s3://your-bucket/photoresizer.zip')
```

## Updated Properties:
* AutoPublishAlias: _String_
* AutoPublishCodeSha256: _String_
* DeploymentPreference: _DeploymentPreference_
* EventInvokeConfig: _EventInvokeConfiguration_
* FileSystemConfigs: _List_
* InlineCode: _String_
* PermissionsBoundary: _String_
* ProvisionedConcurrencyConfig: _ProvisionedConcurrencyConfig_
* VersionDescription: _String_