You can directly contribute to this project.  
The source projects are [here](https://github.com/Krzmbrzl/SQF-EclipsePlugin/tree/master/Source)  
  
The project is based on [Xtext](http://www.eclipse.org/Xtext/) so you have to install Xtext to your eclipse and then afterwards import the four source project. The main part of the developments performs mostly in the raven.sqf folder. In there there is the src folder where the [grammar](https://github.com/Krzmbrzl/SQF-EclipsePlugin/blob/master/Source/raven.sqf/src/raven/SQF.xtext) is located. From that grammar Xtext creates the eclipse features in the src-gen, so don't touch this folder because all changes will be overwritten.  
To create the eclipse features from the grammar you have to rightclick on the grammar and select RunAs Mwe2 Workflow.  
 
For further instructions on how to use Xtext see the [documentation](http://www.eclipse.org/Xtext/documentation/index.html).  
If you have questions about editing the plugin feel free to post them [here](http://armaworld.de/threads/457-Projekt-SQF-plug-in-f%C3%BCr-eclipse) (German is appreciated in this forum but not strictly necessary)