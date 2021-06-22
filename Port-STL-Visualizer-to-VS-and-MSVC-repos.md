To port the changes we have to follow a couple of steps. For all this changes I recommend using cmd since powershell trend to fail. Also for some reason all of this commands must be executed on the root of each repo or they will fail. Lastly most of this commands must be written with forward slash because backward don't work very well.

### Adding the remote branch with the changes ### 

First we have to add the remote repo with the next command
* _**`git remote add <name> <link>`**_
* _**`<name>`**_ is the personal tag you want to identify it
* _**`<link>`**_ the address of their repo.
* Example: _**`git remote add Anju https://github.com/AnjuDel/STL.git`**_

### Saving the changes in a file ### 

Invoking the next command will generate the file
* _**`git diff <foo> <bar> <path> > <file>`**_
* _**`<foo>`**_ is a branch or commit and it must be the before changes version and probably is going to be the main branch from the stl repo.
* _**`<bar>`**_ is a branch or commit and it must be the after changes version don't forget to add the remote name before the branch for example _**`Anju/stl_natvis`**_.
* _**`<path>`**_ is the path on the file and exactly this _**`stl/debugger/STL.natvis`**_
* _**`<file>`**_ is the name of the file you want to generate.

### Coping the chages into VS and msvc ### 
Running this command will make the changes in each of the repos. 
* _**`git apply -p3 --directory=<path> <file>`**_
* -p3 is important since the file will the changes will have this path stored _**`a/stl/debugger/STL.natvis`**_ the -p3 removed the 3 elements of the left in this case it will remove _**`a/stl/debugger`**_
* _**`<path>`**_ is where the stl.natvis is stored for vs it will be _**`src/vc/CppEE/src/Visualizers`**_ and for msvc it will be _**`src/vctools/crt/github/stl/debugger`**_
* _**`<file>`**_ is the name of the file created in the previous step, I highly recommend coping the file to root of each repo.

### Requesting tests and builds on VS repo ###

 Finally after pushing your changes in each repo is required to run some additional builds and tests on the vs repo. On the overview page you will see a message that says _**`View <n> checks`**_ click on it and a list of tests and builds should pop up. Hit the button for queue in Request _**`GlassTests (Debugger)`**_ and _**`Request Perf DDRITs`**_. After some time the  GlassTests could fail. To check if the reason of this is our changes and fix the errors follow the next steps:
* Open the Failure details menu and open the log for each test. 
* If the test mentions the stl.natvis the error was caused by us otherwise ignore the failure.
* The most common error to see is that a specific visualizers is expected on a specific line. To fix this my recommendation is to open VS code in the next directory _**`src/vc/CppEE/tests/NativeEE/NatCustomVisualizer`**_
* Once opened use the find tool to found the mismatched piece of code reported in the error.
* Once you found it fix to the new correct matching line.

An example that I have ran previously was opening _**`/src/vc/CppEE/tests/NativeEE/NatCustomVisualizer/EETest1.baseline.x64.xml`**_ and changing
* Natvis: %GLASSDIR%\visualizers\stl.natvis(1067,6)

to 
* Natvis: %GLASSDIR%\visualizers\stl.natvis(1243,6)