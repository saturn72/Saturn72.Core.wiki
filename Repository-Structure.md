Before reading: 
* These guidelines are valid to all saturn72 git repositories (see here: [https://github.com/saturn72](https://github.com/saturn72)_
* This is our recommendations on how to maintain "healthy" repository structure. In cases you find these recomendations do not fit your needs - they may ignored.
* We give no recommendation on how to maintain internal hierarchy for described directories and components

## Repository structure
### Branches
We have 3 main branches in our repositories:
* **master** - which contains the stables, released version of our code. The code on this branch is promote the our production env.'s
* **staging** - this branch contains the code that passes the basic sanity test and is tested in the staging env. The outcome of the tests on this branch are either open issue (bug) and return to dev teams approve the promoted code and confirm to merge to master (and from there to production)
* **dev** - this branch contains the code under development. Each issue under development must have its own sub branch. 

#### Naming convention for dev branches are:
* For new feature added to the system we use issue short description with underscore between words, prefixed by _**dev/**_ in the following pattern: dev/\<issue_textual_description_with_under_score_between_words/\>
* For bug fixes we use both issue ID and short description, prefixed by _**bug/**_ in the following pattern: bug/\<issue id\>-\<short_textual_description_with_under_score_between_words\>
Example:
* Issue no. 12343 adds user management feature - the development branch name is rooted from **dev** main branch named **dev/user_management**
* Issue no. 1223 describes bug relate to login as admin to the system. The development branch is rooted from **dev** main branch and named **bug/1223_login_as_admin_role**

### Source Code
Source code is placed in _\<repository_root_dir\>src/_ directory. This includes all source code related to the application under development. 
Note: Utility code (submodules, build script, deployment scripts etc.) should placed in different locations

### Submodules
All submodules are located in _\<repository_root\>\submodules_ directory, where each placed in sub-directory named after the submodule repository name.
Examples:
* Saturn72.UnitTesting.Framework repository should be added to your project as submodule. You should placed it in _\<repository_root\>\submodule\Saturn72.UnitTesting.Framework_ directory
* Saturn72.Extensions repository should be added to your project as submodule. You should placed it in _\<repository_root\>\submodule\Saturn72.Extensions_ directory

###Build scripts
Build scripts are placed in _\<repository_root\>\build_ directory and follows the external tool requirements
Examples:
* MyGet.bat custom build script path is _\<repository_root\>\build\myget.bat_
* AppHarbour *.yml script path is _\<repository_root\>\build\appharbour.yml_
* Travis CI *.yml script path is _\<repository_root\>\build\travis.yml_