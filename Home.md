# Welcome to the uml2solidity wiki!

## install

As the software is a plugin you will need the basic software witch is the [eclipse platform](http://www.eclipse.org/downloads/). It comes in a great number of flavors, as c++ dev enviorment or as java.
When you just interested in the modeling you could use the [Papyrus Downloads](http://www.eclipse.org/papyrus/download.html)

After getting the eclipse platform you need to install the solidity plugins from the updatesite: http://urszeidler.github.io/uml2solidity/uml2solidity-updatesite/.

If you want you could also install the mix solidity dev. enviorment to compile and test your contracts.


## use

Create a model and apply the profile. Model your contracts and generate the code. Use the protected source parts to add the implementation.
The profile is explained [here](Contracts). You could change some [preferences](Preferences).
Lookup the [papyrus documentation](http://www.eclipse.org/papyrus/documentation.html).

### create a model

in fast:
Select new model, select and apply the solidity profile and also add the solidity types. 

step by step:

create a papyrus project;
[[images/create-uml-project.png]]

name the project:
[[images/name-uml-model.png]]

select the uml model as diagram language:
[[images/create-uml-model.png]]

name the model and create a class diagramm:
[[images/create-uml-model-1.png]]

apply the solidity profile to the model:
[[images/create-uml-model-2.png]]

finish the wizard:
[[images/create-uml-model-3.png]]

import the solidity types by select the model in the modelexplorer:
[[images/add-type-model.png]]

### generate code

After modeling your contracts, applying the stereotypes, you can generate the solidity code. The code will be generated in a sub directory called mix. When using mix you could open this directory as mix project and the generated files are loaded into mix. Now you could start to flesh out the contracts by adding the behavior code. 
Place your code in the protected parts. So it will stay even if you generate the code again.
 
The generate solidity code action is available in the toolbar:

[[images/generate-solidity.png]]

If you already have the mix program opened the files will be reloaded.
