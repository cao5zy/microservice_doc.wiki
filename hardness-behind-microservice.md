# The Hardness Behind A Simple Microservice

## Overview
In the [previous article](Why-should-we-add-a-new-microservice-for-a-new-requirement), you see how simple the code is in the microservice to carry out [that requirement](Why-should-we-add-a-new-microservice-for-a-new-requirement#new-requirement). 
```
(function(factory){
    module.exports = factory(require('express')(),
			     require('mongodb'),
			     require('./config')
			    );
}(function(app, mongodb, config){
    app.get("/query/:login/interface_entries", (req, res)=>{
        ((dbClient)=>{
            dbClient.connect(`mongodb://${config.interface_db}:${config.interface_db_port}`, (err, db)=>{
			     db.db("interface")
			     .collection("serviceprojects")
			     .find({"project": req.params.login}).toArray((err_db, result)=>{res.send(result);});
			    })
	})(mongodb.MongoClient);
    });
  console.log(`start to listen ${config.port}`);
  app.listen(config.port);
  
}));
```
Excluding the code about communicating with infrastructure, the real code for that requirement is only one line.
```
db.db("interface").collection("serviceprojects").find({"project": req.params.login}).toArray((err_db, result)=>{res.send(result);});
```
But to make that line of code really work for a microservice, there is a long journey.

## List of Operations
- Add API-test
- Add deployment script
- Add banyan entry for integration

Don't rush. Let's go over the requirements again.    

_A new requirement comes in that requires showing the interface definitions by login account. The login account is passed by url._


### Add API-test
It follows the Test Driven Development methodology to make a test drive the development. Based on our understanding on the requirement, the interface definitions should exist before test the API. So it should go through following steps to finish an API test.
- Create the data of interface definition
- Create the script for testing 

#### Create the data of interface definition
Creating the data is not easy here. There has been code for creating, editing and deleting data in the api test in `Interface definition REST service`.

Here is point to make decision.
- Refactor the ansible script in `Interface definition REST service`
- Copy the code of creating data in `Interface definition REST service` to the current project.

In this situation, I select to "Refactor". However, it’s the developer's responsibility to finish the refactoring. Here is the comparison between the old version and new version.    
**old version**
```
-roles
  |-main
  |-test
    |-defaults
      |-main.yml
    |-vars
      |-main.yml
    |-tasks
      |-main.yml
```
**new version**
```
-roles
  |-main
  |-insert_test
    |-defaults
      |-main.yml
    |-vars
      |-main.yml
    |-tasks
      |-main.yml
  |-modify_test
    |-defaults
      |-main.yml
    |-vars
      |-main.yml
    |-tasks
      |-main.yml

```

#### Create the script for testing
The ansible `uri` module is used to test the API. 
```
---
  
- pause:
    seconds: 5
    
- name: test interface_service list method for update
  uri:
    url: "{{interfacedef_get_service_test_url}}/query/alancao/interface_entries"
    body_format: json
    method: GET
    return_content: yes
  register: result

- debug: var=result.content

...
```
It's also the developer's responsibility to take care of the variable, `interfacedef_get_service_test_url`.

Now the code for API test finishes. So far, the developer has refactored the existing ansible playbook to create the data  and worked out the ansible playbook to invoke the API.

### Add deployment script
It's also the developer's responsibility to work out the following ansible role to setup the microservice for testing.
```
---
- name: "init deployment folder"
  file:
    path: "{{ deploy_path }}"
    state: directory

- name: "copy files to deploy path"
  synchronize:
    checksum: no
    src: "src/"
    dest: "{{ deploy_path}}"

- name: "init config folder for {{interfacedef_get_service}}"
  file:
    path: "{{deploy_path}}/config"
    state: directory

- name: "configure {{ interfacedef_get_service}}"
  template:
    src: default.json.template
    dest: "{{deploy_path}}/config/default.json"

    
- Name: "deploy {{ interfacedef_get_service }} for debug"
  docker_container:
    name: "{{interfacedef_get_service}}"
    image: "node:6.10.3"
    working_dir: "{{public_docker_work_dir}}"
    volumes:
    - "{{ deploy_path}}:{{public_docker_work_dir}}:Z"
    ports:
    - "{{ interfacedef_get_service_port}}:{{ interfacedef_get_service_port}}"
    links:
    - "{{interface_db}}:{{interface_db}}"
    restart: yes
    recreate: yes
    state: started
    entrypoint: "node index.js"
  when: interfacedef_get_service_debug=="true"
...
```
Besides that, the developer should take care of the following values. These values are in the other microservices. If they are not set correctly, the process of deployment will fail eventually.
- the container name which should be unique: `interfacedef_get_service`
- database docker name: `interface_db`
- the template for configuration: `default.json.template`

### Add banyan entry for integration
banyan entry tells how to launch `Interface definition REST service` service and `interface database` service together with the new microservice to complete the test. It is simple, but require the developer has clear understanding on the dependencies between microservices.
```
{
    "name": "interfacedef_query_service",
    "dependencies": [{
        "project_name": "micro-service-interface-service",
        "config_name": "dev_integration"
    }],
    "roles_seq": ["main", "api_test"],
    "predefined_variables": {
	"public_prefix": "interfacedef-",
	"public_docker_work_dir": "/app",
	"interface_service_debug": "true",
	"interface_db_debug": "true",
	"public_host": "130.175.64.9",
	"interfacedef_get_service_port": 8003,
	"interface_service_port": 8001,
	"interfacedef_get_service_debug": "true"
    }
}
```
The developer should understand that `micro-service-interface-service` has dependency to `interface-db-service`. So it is not necessary to add dependency to `interface-db-service` here.

## Conclusion
Good job, you reach here. The preceding content must be tedious if you are not familiar with ansible technologies. 

To make that line of code running in microservice, the developer has done the following things so far.
- refactor the existing deployment code
- add api testing code
- add deployment script
- add banyan entry

Looks like the advantages of microservice are for product life-cycle, agile methodologies instead of the implementation in development. The developer has to do much more work than the code itself to make the microservice run in his development environment. This is hardness I want to share in the case study.

How to survive as a developer in microservice development, please go to [Microservice Accelerator](Users-Guide)
