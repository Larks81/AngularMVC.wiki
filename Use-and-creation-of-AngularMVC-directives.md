Program generate itself the controller base of WebApi. 
For instance, if the Controller of model is named "PersonController" this generate the Angular "personCtrl" with all base call of Resource service (also autogenerate).

this controller is used by some directive controller with base helper as:
 - crud
 - simpleList
 - filteredList

T4 generate an example template html with model prefix (ex: personCrud)

this finalize in a use as:
`<crud modeltype="person" model="selectedPerson" eventexecname="onactionexecutedSimple"></crud>`

the parameter "eventexecname" declare the name of communication channel of event for communicate between components.

For example this 2 component create a simple complete crud

`<simplelist modeltype="person" selected="selectedPerson" eventexecname="onactionexecuted"></simplelist>`

`<crud modeltype="person" model="selectedPerson" eventexecname="onactionexecuted"></crud>`

But you can make also:

`<filteredlist modeltype="person" selected="selectedPerson" eventexecname="onactionexecuted"></filteredlist>`

`<crud modeltype="person" model="selectedPerson" eventexecname="onactionexecuted"></crud>`

Because the the two components are of the same type, and share the same eventexecname and model/selected.