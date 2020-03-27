When you first download the GP community edition mod and after you extracted the archive, you get a folder with multiples files and folder. This page list all those files and folder and explains for what they are used for.


# Root folder

The root folder is the place where the binaries are. You can also find `LICENSE` and `README.md `. The first one contains a copy of the license (Mozilla Public License  v2.0), the second contains useful informations about the mod.



## `doc/` 

This folder contains two files : 

 - `gestures.txt` gives informations about keyboard shortcuts.
 - `syntax.md` is a guide about GP textual syntax



## `runtime/` 

This folder is the hearth of the GP mod. It contains all the code of the project Editor and every file that can be used by the Editor. 

 - `runtime/instruments/` contains a lot of `.wav`` files GP can use to work with sounds.
 - `runtime/modules/` contains modules files stored with the `.gpm` extension.



### `runtime/lib/`

 The lib folder contains all the libraries that are loaded by the VM. 
This subFolder is the only one where you can put libraries that need to be loaded directly by the VM because  this process is hardcoded. It is possible to load libraries outside this folder if you don't need those loaded at startup (see 'coreLoader' branch for more infos) 



### `runtime/startup.gp`

This file does have an high importance because it contains the `startup` function that launches the application

### `cloudServer/gp/`

Adding this folder structure allows for your GP instance to host a cloud data server with the user 'gp'
You can start a local GP cloud server by making a new instance of CloudDataServer

`start (new 'CloudDataServer')`