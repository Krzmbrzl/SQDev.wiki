You can directly contribute to this project.  
The source projects for the plugin are [here](https://github.com/Krzmbrzl/SQF-EclipsePlugin/tree/master/Source)  
  
The project is based on [Xtext](http://www.eclipse.org/Xtext/) so you have to install Xtext to your eclipse and then afterwards import the four source project. The main part of the developments performs mostly in the raven.sqf folder. In there there is the src folder where the [grammar](https://github.com/Krzmbrzl/SQF-EclipsePlugin/blob/master/Source/raven.sqf/src/raven/SQF.xtext) is located. From that grammar Xtext creates the eclipse features in the src-gen, so don't touch this folder because all changes will be overwritten. The grammar has an ANTLR like syntax (note that Xtext uses ANTLR v3 so a few features from ANTLR v4 are not supported).
To create the eclipse features from the grammar you have to rightclick on the grammar and select RunAs Mwe2 Workflow.  
  
The parser created from on that grammar has it limitations especially when it comes to validation of the input. For that reason the grammar doesn't distinguish between variables and arrays or local and global statements. Things like that are handled in the [validation file](https://github.com/Krzmbrzl/SQF-EclipsePlugin/blob/master/Source/raven.sqf/src/raven/validation/SQFValidator.xtend). It is written in [Xtend](http://www.eclipse.org/xtend/documentation/index.html), which is later on converted into java code. If you prefer using java you can do this as well because Xtend files also accepts normal java syntax.   
In this file there are several methods starting with the @Check notification. This has the effect that this function will be called every time the parser matches the rule specified in the parameter.  
  
A nice introduction to Xtext and how you can use it can be found in these [videos](https://www.youtube.com/playlist?list=PL468A71CA73C999C1)
 
For further instructions on how to use Xtext see the [documentation](http://www.eclipse.org/Xtext/documentation/index.html).  
If you have questions about editing the plugin feel free to post them [here](http://armaworld.de/threads/457-Projekt-SQF-plug-in-f%C3%BCr-eclipse) (German is appreciated in this forum but not strictly necessary)
  
  
Apart from contributing to the pluginProject itself you can help with the misc project which is responsible for gathering the commands with their syntax and afterwards sort these syntaxes so they can be integrated in the plugin 
via program.  
There is a description on how these programs work and what is to do [here](http://armaworld.de/threads/457-Projekt-SQF-plug-in-f%C3%BCr-eclipse?p=2985&viewfull=1#post2985) but it's in german. If you need an description in english create an [issue](https://github.com/Krzmbrzl/SQF-EclipsePlugin/issues) and I will see what I can do.