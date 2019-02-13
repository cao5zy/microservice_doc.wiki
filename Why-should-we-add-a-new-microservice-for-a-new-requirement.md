This is a case study to show you how we do when we face a new requirement in a project that applies microservice methodologies. In this process, you will learn why we choose to add a new microservice for a new requirement. 

# Background
I am working on Micro-service accelerator which is designed with microservice methodologies. Currently, it can create interface definition, generate code and deploy for the project. 
## New Requirement
A new requirement comes in that requires showing the interface definitions by login account. The login account is passed by url. 

To make the discussion more sensible, let's dive into Micro-service accelerator.    
Micro-service accelerator is composed of following microservices.
- Login Service
- Auth Service
- Interface definition REST service
- Interface query service
- Micro-service app
- Micro-service portal

The `Interface definition REST service` is designed to create, edit, delete and list the interface entries. Here is the source code for the functionalities.
![micro-service-interface-code](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-interface-code.png)

Currently, it returns all of the interface entries simply by this line of code.
![micro-service-interface-code-line](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-interface-code-line.png)  

You must find that all of the code are declarative to use `restify-mongoose`. It declares how to parse the parameter in url. But unfortunately, there is no place to add a filter to the list method.


The `Interface query service` is designed to query interface entries. It sounds a good place to carry out the requirement. Here is the source code.
![micro-service-interface-query](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-interface-query.png)

You will find that the code is based on `seneca` framework to get the parameter.
![micro-service-interface-query-line](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-interface-query-line.png)

However, this parameter is transferred by `POST` method. It can't parse the parameter in url.


`Interface definition REST service` is based on `restify-mongoose`, it doesn't support to make a filter on its list method. `Interface query service` is based on `seneca`, it doesn't support to parse the parameters from the url directly. 

# Why do we determine to add a new microservice
At this point, we should stop to think a bit because we are facing some choices to go ahead.
![micro-service-choices](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-choices.png)

If we find answers for first 2 choices, we will break the existing code. It will add additional complexity as well. 


Let's think about who can achieve it. There is no direct example in the tutorial for parsing parameter from url in either `restify-mongoose` and `senca`. It means the developer should think over upon his existing experience and knowledge base to invent some code. In addition, the existing experience and knowledge base should be wide and deep enough. It means to carry out the requirement, a senior programmer is needed. 

Then let's turn to the #3 choice. If we add a new microservice, the requirement can be carried out simply by the popular `express` framework.
![micro-service-express](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-express.png)

Let's think about who can achieve it. The code above has been listed in the `express` tutorial. It is basic technology. So a junior developer can handle it easily. If this code needs to be upgraded by a senior developer in the future, the change will only happens in this microservice without impacting others.

So we choose to add a new microservice for a new requirement here because this solution doesn't break the existing code and it has lower threshold in the technology. Lower threshold also means the requirement will be more easily understood and maintained in the future, and more range of developers can handle it.

# Conclusion

Now as we understand why we choose adding new microservice for new requirement, the advantage of adding the microservice is obvious.
1. It will not break existing code which reduce the effort for testing
2. It keeps implementation simple which reduces the threshold in technology and effort in maintenance.







