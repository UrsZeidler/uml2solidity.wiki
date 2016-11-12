# Start the Code generator.

The launch config is used to start a generation process. A launch configuration contains all parameters for the generation process.  

To start the code generation process add a run configuration:

![generate solidity code tab](images/add-launchConfig.png)

And create a new start configuration:

![generate solidity code tab](images/add-new-launchConfig.png)


### generate solidity code
 
![generate solidity code tab](images/LaunchConfig-1.png)

you select the model to use and where to store the solidity files. If you are working with mix for fronted development you can create a '.mix' config and a simple html file used together with the generated js code.
You can compile the generated code, and when working with a compiler above 0.4.0 you can add a pragma to define the version.
If you like to compile the contract after generation, define the compiler and the output directory.


### generate js code

![generate solidity code tab](images/LaunchConfig-2.png)

Here you select the js options see [generated js code](JSCode) for more details.


### generate java

![launchConfig-forJava2](images/launchConfig-forJava2.png)

In the 'generate java' tab you can setup the generation of an java interface and junit tests, see [test contracts with junit](TestWithJava). 


### generate doc

![generate solidity code tab](images/LaunchConfig-3.png)

This tab controls the markdown report and when you like you could generate standalone abi files for each contract.(https://github.com/UrsZeidler/uml2solidity/issues/12)

