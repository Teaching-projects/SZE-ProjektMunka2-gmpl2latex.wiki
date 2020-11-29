# User Guide

## Build source code
Download the source code from [here](https://github.com/Teaching-projects/SZE-ProjektMunka2-gmpl2latex)

### Use Docker
The repo contains a Dockerfile in the Docker folder. From that you can make a container, that has every package needed to build.  

OR

### Get the packges
Alternatively, you can download the required packages on your own. To install them type these commands to the terminal
~~~bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install g++ make flex bison
~~~
After that you should install RapidJSON according to [Rapidjson section](About_development_tools.md#rapidjson).

## Usage
Open a terminal in that folder where you compiled the software.

Type the following command to the command prompt:
~~~bash
gmpl2latex [input.mod] --createjson [vars.json]
~~~ 
and press enter. Then the program will generate the  **`vars.json`** file to the same folder. Open it with your favourite text editor and then you can change the variables equivalent in Latex document (right side) which will be generated for you.

Important notes: DO NOT change the filestructure just change the equivalents.

Then in the command prompt run the following command. 
~~~bash
>gmpl2latex [input.mod] --readjson [vars.json] --outputtex [example.tex]
~~~

It's generate you the result into **`example.tex`** LaTeX file which can compiled with LaTeX compiler.

### Flags
--createjson [**`vars.json`**]: create json file which contains a list of variables and equivalents which can be modified by user

--readjson [**`vars.json`**]: read the json file if it's exist

--outputtex [**`example.tex`**]: create a LaTeX output

--outputhtml [**`example.html`**]: create HTML output

--help: print information on how to use the program

