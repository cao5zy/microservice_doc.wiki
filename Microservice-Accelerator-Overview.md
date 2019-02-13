# Microservice Accelerator Overview

Microservice Accelerator is a SaaS with a group of tools that aims to facilitate the processes of microservice projects development. It covers service interface design, code generation and deployment. 

This article will help you have a quick view on the whole processes of microservice projects development with microservice accelerator. For simplicity, it will take two microservice projects as an example.

## Processes
1. Define the microservice interface
2. Generate the code for microservice project
3. Develop the microservice projects
4. Deploy/Run the microservice projects locally
5. Publish the microservice projects

## Define the microservice interface
Microservice Accelerator has its own Web GUI to define the service interface. The design is protected by your user name and password. 

In this section, you will find the following elements are defined in the high level.
1. service name
2. service interface methods
3. dependencies between services

In this example, login with username `alan` and password `123`, you will get the defined interfaces.
![microservice-usage-overview-portal](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/microservice-usage-overview-portal.png)

> Fore more detailed information, please refer the link of [video in dxc.facebook.com](https://dxc.facebook.com/100023344302331/videos/312038406250967/?id=100023344302331)

## Generate the code for microservice project
Microservice Accelerator has its own dedicated tool [codegen](https://github.dxc.com/zcao2/microservice-accelerator/wiki/infrastructure-code-generation) to generate the code based on the defined service interfaces.

In this section, you will find the following stuff are generated.
1. nodejs source code
   - logging configurations
   - app configurations
   - service entry
2. ansible roles code for deployment
   - api test
   - deployment script

Begin from the following commands.
```
mkdir workspace
cd workspace
codegen <url> -u alan -p 123
```
The preceding commands will generate the following files for you.
```
workspace
|-tourist
  |-src
    |-...
  |-deploy
    |-...
|-customers
  |-...
```
The structure of the projects will be exactly the same as the screenshot below.
> ![microservice-usage-overview-code-structure](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/microservice-usage-overview-code-structure.png)

## Develop the microservice project
In this section, the developer is the main actor to carry out the business logic in code.

The processes in this section would like:
1. create file `implementation.js` 
2. carry out interface methods invoked in `service.js`
3. access the defined configurations in `config` module if needed
4. re-run `codegen` command if there is update in the design of service interfaces. 
> The update will not impact your `implementation.js`, however its the developer's responsibility to update `implementation.js` according to the updated `service.js`

In the example, you will find `add_route` is invoked in `service.js`.

```
(function(factory){
    module.exports = factory(require('log4js').getLogger('service'),
                             require('./config'),
                             require('./implementation')
                         );
                         }
(function(logger, config, impl){
       return function(options){

               this.add({"action": "add_route"}, function(msg, respond){
                    impl.add_route(msg.param, (data)=>respond(data, null));
               });


               this.add({"name": "test"}, function(args, response){
                                   response(null, {'result': 'OK'});
                           });
        };
 }));
```
So based on the code above, you only need to create a file named `implementation.js` and carry out the functions.
```
(function(factory){
    module.exports = factory();
}(function(){
     return {
         add_route: function(param, cb){
             cb({anyKey: "hello"});
         }
     };

 }));

```

## Deploy/Run the microservice project locally
Microservice Accelerator has its own dedicated tool [banyan](https://github.com/cao5zy/banyan) to manage the complex deployment tasks for microservice projects. Although the execution of deployment is based on ansible roles, the developer don't need to know much about ansible.

In this section, you will go through following `banyan` commands:
1. banyan init
2. banyan build
3. banyan config
4. banyan deploy

### banyan init
This command helps you create the banyan configuration. Banyan configuration is the file to instruct banyan what values will be set and what microservice projects will be deployed together.
```
cd workspace
banyan init -p tourist -c dev
```
Then you will find the `dev.cfg` in `workspace/tourist/deploy/dev.cfg`. The `dev.cfg` is used to store the configurations for your deployment. 
```
{
    "project_name": "tourist",
    "dependencies": [{
        "project_name": "<project_name>",
        "git": "<git_url>",
        "config_name": "<configuration_name>"
    }
    ],
    "roles_seq": ["api_test","main"],
    "predefined_variables": {}
}
```
> You can create other banyan configuration, for example, `banyan init -p tourist -c test` to generate the `test.cfg` for test purpose.

Please refer to [banyan configuration](https://github.com/cao5zy/banyan/blob/master/BANYAN_CFG.md) for more details about `dependencies` and `roles_seq`.

Currently, the `tourist` service has dependency to `customers` service, then the final settings in the `dev.cfg` is as following.
```
{
    "project_name": "tourist",
    "dependencies": [{
        "project_name": "customers",
        "config_name": "dev"
    }
    ],
    "roles_seq": ["main"],
    "predefined_variables": {}
}
```
Then you should run the the following command for `customers` and repeat the configuration in it.
```
cd workspace
banyan init -p customers -c dev
```
Because `customers` service has no dependencies, so its `dev.cfg` is as following.
```
{
    "project_name": "customers",
    "roles_seq": ["main"],
    "predefined_variables": {}
}
```
### banyan build
This command does following things for you.
1. generate ansible.cfg 
2. generate inventory file
3. generate ansible playbook as the entry
4. collect all variables from defaults in all ansible roles
```
cd workspace
banyan build -p tourist -c dev
```
The preceding command makes two changes.
1. create a `.dev` folder under `/workspace/tourist/deploy`
2. fill the `predefined_varibles`

As the developer, you only need to check in `dev.cfg` and ignore `.dev` folder because contents in `.dev` folder are generated based on `dev.cfg`. 

Now the `predefined_varibles` looks as following.

![microservice-usage-overview-build-dev](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/microservice-usage-overview-build-dev.png)

As the developer, you can change the value in `predefined_variables` node according to the environment.

### banyan config
This command overwrites the values in `main.host` based on the `predefined_variables` in `dev.cfg`.
```
banyan config -p tourist -c dev
```

### banyan deploy
This is the last command in the deployment process. In the `banyan config` command, the values for deployment are settled in `main.host`. This command runs the ansible playbook and finishes the deployment based on previous configuration
```
banyan deploy -p tourist -c dev
```
![microservice-usage-overview-deploy-demo](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/microservice-usage-overview-deploy-demo.png)

> deploy process screenshot

## Publish the microservice project
The process of publish microservice project is quite similar to deploy microservice locally except the first setp. 

It will go through the following sub commands.
1. banyan get
2. banyan build
3. banyan config
4. banyan deploy

### banyan get
This command downloads the specified version of repository. However, because dev.cfg has `dependencies` definition, it will download all of the related repositories of microservice eventually.
```
banyan get <url> -t v0.0.1 -c dev
```

### banyan build
In the development process, `banyan build` creates a `.dev` folder and fills `predefined_variables`. Here we have already had `predefined_variables` in `dev.cfg`, so we only need to create the `.dev` folder with `--only-structure=true`.
```
banyan build -p tourist -c dev --only-structure=true
```

The remaining `banyan config` and `banyan deploy` are exactly the same as that in development process.

## Conclusion
Now the all of the microservices are deployment to the target environment. The whole process involves 6 commands that would not be too much to developers, testers and operations. Our purpose is to take the advantages of microservice methodologies while make the process easy as possible.


