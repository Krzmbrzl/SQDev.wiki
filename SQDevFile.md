A SQDevFile is a special file I have introduced in my plugin and basically it serves as an information storage for the plugin. However these information are meant to be visible and editable by the user.<br>
**That means any changes you make in one of these files will affect the way the plugin or one of it components behave!**

You can easily recognize this fileType by the extension ".sqdev"

There are several syntactical rules within a SQDevFile that have to be followed when editing such a file.<br>
If a SQDevFile contains wrong syntax or is invalid because of anything else the plugin will bring you a popup telling you that there is an invalid SQDevFile but whatever task has been dependent on that particular file will be canceled.<br>
<br>
The syntax is the following:<br>
 * Every information has to end with a newLine
 * Every information must be specified in it's own line
 * An attribute has to assign it's value via "<code>=</code>"
 * Every attribute may only be used once
 * Every attribute has to be closed with a semicolon on the same line
 * An annotation has to start with "<code>@</code>"
 * The argument for the annotation has to be encapsulated in quotation marks

As you can see there are **attributes** and **annotations**. So what is the difference?<br>
<br>
### Attributes
Attributes are information that have to be present in your files. Although some of them have a default value I advice everybody to take them into the file as it might lead to some confusion when the plugin uses the default values.<br>
The syntax for attributes is **<attributeName> = <value> ; \n** (\n = newLine)<br>
Currently the following attributes are implemented:
* **autoExport**: This attribute defines whether the respective project should be in autoExport mode meaning that it exports the project into the ArmA missions directory everytime a contained SQF-file is being saved.

WIP