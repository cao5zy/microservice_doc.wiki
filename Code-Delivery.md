In Micro-service Pipeline Accelerator, the code delivery doesn't take much effort. Micro-service Pipeline Accelerator has a dedicated tool `banyan` to achieve the deployment.  

Compared to the old deployment fashion, the developer should not worry about the dependencies because it has been managed by `banyan`.   

Different configurations are for different purposes. Developers can define them for integration test. Testers can define them for test cases. Operation can define them for production environments. 

# Working for developers    
When the developer finishes a group of functionalities in one micro-service project, he wants to test them with other micro-services that it depends in end to end manner. He will first pull the all the codes from repositories with `banyan` command, and then run the `banyan` command to finish deploy based on his local configuration.  

# Working for testers
Normally, the tester should deploy from git repository with `banyan`. 
He/she will first open the page in the portal to see what tags are available for testing as well as the comments about the tags, and then run the `banyan` program with the tag to deploy. 
> The tester can also list the tags that are available for testing with `banyan` command.

The deployment will take some time depends on the size of the projects. 

When the test finishes testing, he/she inputs comments along with the tag and mark the test with `pass` or `reject` in portal or do them in `banyan` command.

# Working for operations
Normally, the operation get the tags that passed tests from `banyan` program or in the portal. Based on the comment along with the tag, the operation select one tag to deploy with `banyan` program. 



  