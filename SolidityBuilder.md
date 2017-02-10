## Solidity builder

* [enable/disable builder](SolidityBuilder#enable-disable-builder)
* [solidity builder preferences](SolidityBuilder#solidity-builder-preferences)
	* [Installed solidity compilers](SolidityBuilder#installed-solidity-compilers)
	* [Solc Builder Preference Page](SolidityBuilder#solc-builder-preference-page)
* [configure builder](SolidityBuilder#configure-builder)
* [install without the modeling stuff](SolidityBuilder#install-without-the-modeling-stuff)

The compiler support plugin adds preferences to manage the solidity compilers and the builder. 
The builder uses the selected compiler to generate a combine json file from the given sources files. 

to enable the compilation of solidity files in eclipse:
* add the compiler to the preferences
* add the builder to the project
* configure the builder 

### enable disable builder

The builder is added via context menu _configure_ on the project.

![installed compiler pref](images/addSolcBuilder.png)

![installed compiler pref](images/removeSolcBuilder.png)

### solidity builder preferences

The builder preferences are divided in the preferences part and the project specific setting. The builder is always configured by the project settings.


#### Installed solidity compilers

The preferences for the solidity builder contains a list of available compilers and where to find them.

![installed compiler pref](images/installedSolidityCompilers.png)

* add - Select a solc file to add a single compiler
* remove - Removes a selected entry
* search - Searches recusive the given directory for solc files

Each solc is checked and queried for the version, only valid compilers are added to the view.
From this view you can select the 

#### Solc Builder Preference Page

Uses the list of compilers to set the compiler for a project. The main preferences are used as template for the project preferences. 

![installed compiler pref](images/solcBuilderPreferences-1.png)


### configure builder

The builder setting is taken from the project properties and will be configured via the context menu _properties_ on the project.

![installed compiler pref](images/project-properties.png)

![installed compiler pref](images/solcBuilderPreferences-2.png)

The source directory is the directory in which the solidity files are searched, all found files will be compiled together to a combined json file defined by the 'compile to file'.
In the combobox you choose one of the installed compilers. Note that the 'gas optimization' is really expensive.

### install without the modeling stuff

Don't want to use the modeling approach? 
You don't need the modeling and generation stuff to compile solidity code.

The compiler feature is a separate install able feature.

![installed compiler pref](images/install-compiler.support-alone.png)