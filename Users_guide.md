# User Guide

## Build source code
Download the source code from [here](https://github.com/Teaching-projects/SZE-ProjektMunka2-gmpl2latex)

Install flex and bison with type these commands to the terminal
~~~bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install flex bison
~~~
Then navigate to folder where you cloned the source and run make command.

## Usage
Open a terminal in that folder where you compiled the software.

Type the following command to the command prompt:
~~~bash
>gmpl2latex --generate-table input.mod
~~~ 
and press enter. Then the program will generate the  **`vars.json`** file to the same folder. Open it with your favourite text editor and then you can change the variables equivalent in Latex document (right side) which will be generated for you.

Important notes: DO NOT change the filestructure just change the equivalents.

Then in the command prompt run the following command
~~~bash
> gmpl2latex -t vars.json input.mod -o result.tex 
~~~

The output is a LaTeX source file which can compiled with LaTeX compiler.


