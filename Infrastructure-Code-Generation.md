# Infrastructure Code Generation

## Overview
It is the developers' responsibility to do the infrastructure code generation based on the interface definition. 

Micro-service Accelerator has dedicated tool `codegen` for this task. The developer only needs to run `codegen` with the url. However, the url is protected by user's credential. 

After the interface definition is done, the infrastructure code definition can be processed. 

## List of Operations
- [Install Codegen](#install-codegen)
- [Generate Code](#generate-code)
- [Use Code](#use-code)

### Install Codegen
[codegen](https://github.houston.entsvcs.net/zongying-cao/codegen) is developed in Python 3.x. Please make sure the python 3.x is already installed in the environment.   
```
pip install md_codegen
``` 

### Generate Code
It assumes that the following data has been created in [Service Interface Design](service-interface-design). 
```
mkdir workspace
cd workspace
codegen http://130.175.64.9:9008/_api/interface_service/interface_service -u alan2 -p 123
```
The code has been generated in the workspace folder. Now, the code development can be processed on it.
> ![codegen result](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-codegen-result.png)
### Use Code
To get help on how to work on the generated code, please refer to [Development](Development)
