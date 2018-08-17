# App.Core.View
App Core View is written with constructor pattern.

- This Core is inheritted like this;
```
App.View.Sample = function () {
    App.Core.View.call(this, 'SampleCard', '', [])
}
```
## Constructor
```App.Core.View = function (name, id, classes) {```
* name : used by view to load the template.
* id : used by view when creating container element. Sets container elements id to this parameter
## App.Core.View Functions
* ### prepare
``` Sample.prepare(document.body, {}) ```
Prepare function must be called before any other.
This function creates the container element, loads the template and fills [data-resource] fields from ResourceManager
#### Parameters
* parent : HTMLElement where this view will be showed.
* attr : Sets attributes to cElement object
* ### display
``` Sample.display(true) ```
appends cElement to parent
#### Parameters
* prepend : option to append the object as first-child or the last
* ### addEventListener
Wrapper to HTMLElement addEventListener function
* ### fillCustomData
Fills the cElement with given values
1. Sample.Html template before: ```<div>{{key}}</div>```
2. calling the function: ``` Sample.fillCustomData({key:"value"}) ```
3.  Sample.Html template after: ```<div>value</div>```
* ### fillDynamicResource
fillDynamicResource is basically multilanguage support.
This function calls ResourceManager for the value of dynamic-resource and appends the result in the HTMLElement
1. Sample.Html template before: ```<div dynamic-resource='key'></div>```
2. calling the function: ``` Sample.fillDynamicResource()```
3.  Sample.Html template after: ```<div dynamic-resource='key'>value</div>```
* ### remove 
This function clears the parent and cElement objects and removes cElement from parent's child list.
* ### focus
This function adds focus class to cElement's classes list.
* ### clearFocus
This function removes focus class from cElement's classes list