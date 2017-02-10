# Welcome to the uml2solidity wiki!

A uml profile and a set of acceleo code generators to model smart contracts in uml and generate solidity code.

* [wiki home](Home)
 * [install](#install)
 * [usage](#usage)
 * [limits](#current-limits)
 * [create a model](#create-a-model)
 * [generate code](#generate-code)


## install

As the software is a plugin you will need the basic software which is the [eclipse platform](http://www.eclipse.org/downloads/). It comes in a great number of flavors, like c++ dev environment or java.
When you just interested in the modeling you could use the [Papyrus Downloads](http://www.eclipse.org/papyrus/download.html)

After getting the eclipse platform you need to install the solidity plugins from the updatesite: `http://urszeidler.github.io/uml2solidity/uml2solidity-updatesite/`. 


Note that this is an p2 update site, so browsing it leads to an 404 unless you are a a p2 director.

select: `Help->Install New Software`

and paste the updatesite url in the site widget. You could checkout these eclipse [help](http://help.eclipse.org/mars/topic/org.eclipse.platform.doc.user/tasks/tasks-129.htm).

Or <a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2784342" class="drag" title="Drag to your running Eclipse workspace to install Uml to Solidity"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install Uml to Solidity" /></a> 
for installing with the marketplace client.

To work with mix you could simple open mix and the generated directory as project. Each time you regenerate the files there will be reloaded by mix. 

Use Junit to produce fast and execute fast tests for the contracts. 

## usage

You could now simply use the prepared [archetype](https://github.com/UrsZeidler/smart-contract-maven-archetypes) which provides a maven project setup for eclipse and uml2solidity.

Create a model and apply the profile. Model your contracts and [generate the code](#generate-code). Use the protected source parts to add the implementation. A basic usage is [here](BasicUsage).
The profile is explained [here](Contracts). You could change some [preferences](Preferences).
Lookup the [papyrus documentation](http://www.eclipse.org/papyrus/documentation.html). Generate the files via [launch configuration](LaunchConfig) 

Files to generate:

* [package_name].sol the contracts of this model, currently one file is written for each package containing `contracts` or interfaces
* [package_name].md a simple description of the model
* [package_name].html a simple generated html interface
* [package_name]Web3.js a simple api description
* [preference js controller directory/contract_name].js all the js scripts to control the html gui 
* .mix the configuration file for mix, refers all the generated files
* [class_name]Test.java a junit test case for each contract
* [package.name]TestSuite a junit test suite containing all tests generated for the packages, so for all contracts contains in this package

For more details see the [solidity code generation](SolidityCode), [the generated js code](JSCode) and the [java code](JavaCode) section of the wiki. The generation process is controlled by a [launch configuration](LaunchConfig).


### current limits

Some current limits in the modeling and the code generation.

* sub package are not generated in it's own folder

feel free to open new [issues](https://github.com/UrsZeidler/uml2solidity/issues/).


### create a model

You could now simply use the prepared [archetype](https://github.com/UrsZeidler/smart-contract-maven-archetypes) which provides a maven project setup for eclipse and uml2solidity.

in fast:
`You can load a template`, there is a template with the profile applied and an import of the solidity type model.
Or:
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

Generate [java code](JavaCode) like interfaces and junit tests. 
 
The generate solidity code process is a run configuration:

[[images/add-launchConfig.png]]

See [the launch configuration](LaunchConfig)

If you already have the mix program opened the files will be reloaded.
See the generated [code](SolidityCode) section in the wiki or the [js code](JSCode).
