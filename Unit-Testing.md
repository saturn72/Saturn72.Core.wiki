We use Nunit to unit test our code.
Most core libraries and server components were not written in TDD tests, still we believe the tests for these project offer enough coverage we can rely on.

All merged code should be written in TDD practice, and offer aside from functionality unit-tests and component integration tests that can be executed from developer env. with no dependency on external software and services (Ebay service, SQL server etc.).

## Coding Standards For Unit Tests
### General
Unit tests project name reflects project components tests, therefore it must follow the same naming conventions as the project under test. This include internal project structure, classes names, test method names etc.
### Place in the solution
Unit test project should placed under "Tests" directory of the solution. This helps discover the unit test during automatic inspection (auto build in CI, for instance).
### Test Project Structure
As mentioned, should reflect the project under test structure include directories structure and and object names. All object names should suffixed with "Tests"
### Test project name
Test project name should have the same name as the project under test, followed by **".Tests"** (The word _.Tests_ must be the last word in project name (again for auto discovery process). For instance: if the project contains the code (project under test) name is "Saturn72.Core", then the test project will be placed in \Test folder of the solution and the name of the test project should be "Saturn72.Core.Tests":
### Test classes name
Like the project name all test classes names must suffixed with "Tests" words, and placed in the same namespace the class under test is place in the project under test. For instance: If `Calculator.cs` is the class under test and is placed in `Apps.Calculator.Core` namespace, then the tests container class should named `CalculatorTests.cs` and placed in `Apps.Calculator.Core` namespace of the test project.
### Test resources
Test resources are general resources required to successfully run tests (dlls, text files, images etc). All of which should placed in the `Resources` folder of your test project. Feel free to create internal folders hierarchy if required. Remember to choose the correct build behavior in order to copy them during 
**Important:** _.gitignore_ is set by default to track the content of this folder. Please consider file size when set as test resource
### Example
[[https://github.com/saturn72/Images/blob/master/wiki/test-project-structure.JPG|alt=Test solution structure]]
