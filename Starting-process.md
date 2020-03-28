The purpose of this page is to explain the process that starts the Project Editor after you launched the executable (not in REPL mode).
 <br>
 

## 1) The VM
VM stands for Virtual Machine. The virtual machine is what is contained in the executables. It includes a parser for GP textual representation and is where all the primitives functions are defined. 
When the VM is fully launched it will then load the libraries.
<br>

## 2) The libraries
The libraries are the files in `runtime/lib/` that uses the `.gp`  extension. Those files contains the definition of global functions and classes. The VM parses those files and includes them in the (topLevelModule).
When the VM finished loading the libraries it will then prints a message in the console with the following structure :
`Loaded [***] library files from runtime/lib`
<br>

## 3) `startup.gp`
Once the libraries are fully loaded the VM will read the `runtime/startup.gp` file.  The VM will execute every code contained in this file (this code will usually print some informations in the console).
But the most important thing in this file is the definition of the `startup` global function.

<br>
<br>

_This page is work in progress_