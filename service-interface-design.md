# Service Interface Design

## Overview
In this section, it shows how to convert the high level business domains into high level design of micro-service project interface. 
![overview image](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-overview.png)

## Lists of operations
- [Register an account](#register-an-account)
- [Login](#login)
- [Create a new micro-service project interface](#create-a-new-micro-service-project-interface)
- [Edit an existing micro-service project interface](#edit-an-existing-micro-service-project-interface)
- [Delete an existing micro-service project interface](#delete-an-existing-micro-service-project-interface)

### Register an account
Please open the browser and input the url, it shows a `Guest` button on the upper-left corner. Click `Guest`->`Register`, it prompts with the following panel. Enter and remember your username and password. Clicking the `Register` button finishes the registration.
![register image](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-register.png)

### Login
Click `Guest`->`Login`, it prompts with the following panel. Enter the username and password. Clicking the `Login` button finishes the login process.
![login image](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-login.png)

### Create a new micro-service project interface
Clicking `New` button prompts a panel to enter the information about your micro-service project interface. 
![new button on the list](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-new.png)

In the interface definition panel, it has 4 sections of information to input.
- Deployment definition
- Service definition
- Configuration values
- Dependencies
![new panel](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-new-panel.png)
Clicking the `Submit` button at the bottom of the panel saves the data into the remote database and returns to the refreshed list with current entered interface information.

### Edit an existing micro-service project interface
Clicking one row of the interface definition in the list prompts a panel to change the existing values.
![existing panel](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-existing-panel.png)
Clicking the `Submit` button at the bottom of the panel save the changes into the remote database and returns to the refreshed list with current changed interface information.

### Delete an existing micro-service project interface
Clicking the `-` along with each row in the list remove the interface definition and the change is pushed to the remote automatically.
![delete entry](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-delete.png)
