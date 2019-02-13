# Test Driven Development with Nodejs

Based on the code generated in [Infrastructure code generation](Infrastructure-Code-Generation) as following, the guide for working on the code starts here.    
> ![codegen result](https://github.dxc.com/zcao2/microservice-accelerator/blob/master/src/micro-service-codegen-result.png)

## Steps for TDD
1. [Install Mocha and Chai](#install-mocha-and-chai)
2. [Create files for test](#create-files-for-test)
3. [Run the test to drive the development](#run-the-test-to-drive-the-development)
4. [Add test to automation](#add-test-to-automation)

### Install Mocha and Chai
As [Mocha](https://mochajs.org/) is a feature-rich JavaScript test framework running on Node.js and in the browser, it should install global environment.    
```
npm install mocha -g
```
[Chai](http://www.chaijs.com/) is a BDD / TDD assertion library for node and the browser that can be delightfully paired with any javascript testing framework. It should install locally with each nodejs project.
```
cd project_folder
npm install chai --save-dev
```
After the installation, an entry will be added into the `devDependencies` of the packages.json as following:
```
"devDependencies": {
    "chai": "^4.1.2"
  }
```

### Create files for test
We will create a dedicated folder `tests` for holding all the tests for the micro-service project.
```
root_folder
  |- project_folder
    |-index.js
    |-service.js
    |-implementation.js
    |-func1.js
    |-func2.js
    |-package.json
    |- tests
      |-func1.test.js
      |-func2.test.js
    |-deploy
```
*Recommandation*
* The name of the test file is end with `.test.js`
* The name of the test file is consistent with the code file. For example, when we see `func1.test.js`, we know it is for `func1.js`.    

Because we follow the [TDD manner](https://mochajs.org/#tdd), so we should create test file first, and then the code file. Before we write the test file, we should think about what the functionality should be like. If we have idea on that, we will reflect it with `expect` in the test file.
```
var assert = require('chai').assert;
var func1 = require('../func1');
 
suite('func1', function() {
    setup(function() {
        //prepare for func1
    });
 
    teardown(function() {
        //clean for func1
    });
 
    suite('#validCustomer', function() {
        test('should return true for a valid customer', function() {
            var customer = {"name": "alan", "email": "zongying.cao@dxc.com"};
            assert.isTrue(func1.validCustomer(customer));
        });
    });
});


```
### Run the test to drive the development
As all the test files are in `tests` folder, we can add the following line to `scripts` to make `mocha` run tests for us.
```
{
  "scripts": {
    "test": "mocha tests -u"
  }
}
``` 
Then in the command line, you can type `npm test` in the project folder to launch the mocha tests.

### Add test to automation
The automation in the micro-service project is driven by ansible. So, adding test to automation means add ansible roles. It requires a bit knowledge on ansible roles. But it is easy to carry out by following the steps:   
1. Create the role folder
2. Create the `main.yml` file
3. Create the `banyan` configuration file
 
#### Create the role folder
Go to the deploy folder and create folder `unit_test`
```
cd deploy
mkdir unit_test/tasks -p
```

#### Create the `main.yml` file
Create `main.yml` file under`unit_test/tasks` folder with following content.
```

```
#### Create a `banyan` configuration file

