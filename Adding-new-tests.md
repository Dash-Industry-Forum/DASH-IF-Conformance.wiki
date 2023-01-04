## Step 1 (optional): Create a new module

### Create a new folder
If your tests are not related to one of the existing modules you can create a new module. For that reason, create a new folder in the root directory of the project. Assuming our new module is called `TestModule` we create a folder `TestModule` in `DASH-IF-Conformance`.

### Create module container
Each module uses a file called `module.php` that is a subclass of `ModuleInterface`. For our new module to be correctly registered with the test suite we need to override some of the methods of the parent class. Details about the different available hooks like `hookRepresentation` can be found in the [moduleInterface](https://dashif.org/DASH-IF-Conformance/classDASHIF_1_1ModuleInterface.html). A basic implementation looks like the following:

````php
<?php

namespace DASHIF;

class TestModule extends ModuleInterface
{
    public function __construct()
    {
        parent::__construct();
        $this->name = "TestModule";
    }

    protected function addCLIArguments()
    {
        global $argumentParser;
        $argumentParser->addOption("test", "ts", "test", "Enable Test module checking");
    }

    public function handleArguments()
    {
        global $argumentParser;
        if ($argumentParser->getOption("test")) {
            $this->enabled = true;
        }
    }


    public function hookRepresentation()
    {
        parent::hookRepresentation();
        $this->validateTest();
    }

    private function validateDolby()
    {
        include 'impl/validateTest.php';
    }
}

$modules[] = new TestModule();
````