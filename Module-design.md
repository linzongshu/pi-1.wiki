Step 1: Requirements
----------------

**1: Text && User case**

* Output:
    * List
    * User case
        * Tool: Microsoft Visio

**2: Flowchart**

* Output：
    * Flowchart
        * Tools: Microsoft Visio

Step 2: Design
----------------
**1: Program logical flowchart**

* Output
    * Flowchart
        * Tool: Microsoft Visio

**2: Meta design**

* Output
    * list

**3: Controller && Action design**
* Output
    * List
    
* List Template
    * IndexController
        * indexAction
            * GET: $param1, $param2, ...
            * POST: $param1, $param2, ...
            * AJAX: No
            * Template: index-index.phtml

**4: Database Design**
* Output
    * Table
        * Name
        * Type
        * Length
        * Default value
        * Description
    * Tables relationship
        * Tools: Workbench

* Table Template:

|Name|Type|Length|Default value|Description|
|:--:|:--:|:----:|:-----------:|:---------:|
| id |int |  10  |    NULL     |AUTO_INCREMENT PRIMARY UNIQUE|

**5: Api design**
* Output
    * List
        * Package
        * Method to Call
        * Description
        * Parameters
        * Return Values
        * Example

* List Template:
    * Test($name, $options = array())
        * Package: src/Api.php
        * Calling: Pi::service('api')->demo->test($name, $options);
        * Description: Test method
        * Parameters:
            * $name: name
            * $options: optional parameters
        * Return Values: boolean
        * Example:
            $name   = 'test';
            $result = Pi::service('api')->demo->test($name);

**6: Config design**
* Output
    * List
        * Name
        * Title
        * Description
        * Category
        * Type
        * Default value

**7: Form design**
* Output
    * List
        * Filename
        * Category(admin or front)
        * Name
        * Title
        * Description

**8: Block design**
* Output
    * List
        * Description
        * Config list
            * Name
            * Type
            * Description
        * Category(admin or front)

**9: Page design**
* Output

**10 Resource design**
* Output

**11 Navigation**
* Output
    * List
        * Items
            * Name
            * Levels
            * Url

**12 Rout design**
* Output
    * List
        * Name
        * Url
        * Controller and action

Step 3: Coding
----------------
**1: Basic coding**

**2: Install**

**3: Complete business logic**

**4: Template integrated**

Step 4: QA
----------------
**1: Functional testing**

**2: Performance testing**
* AB
* 并发
* 时间
* DB
* etc

**3: Security testing**
* SQL Injection
* Escape
* etc

        

        