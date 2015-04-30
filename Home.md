# Introduction to JS - Practice
These are javascript challenges relevant to Tikal’s JS Roadmap Workshop.
The Workshop consists these:
* Introduction to Javascript - The Language
* Introduction to DOM Scripting
* Introduction to jQuery
* Introduction to OOP with Javascript  

## Main App
we’ll create a todo list application as described at [todomvc.com].  
[github repository of solutions to the practical’s steps].

## Practicals - Table Of Contents  
1. [Javascript Basics](#javascript-basics)
  1. [step 1](#step-1a)
  1. [step 2](#step-2)
1. [Javascript DOM](#javascript-dom)
  1. [step 3](#step-3)
1. [Jquery](#practicals-jquery)
  1. [step 4](#step-4)
  1. [step 5](#step-5)
1. [OOP](#oop)
  1. [step 6](#step-6)
  1. [step 7](#step-7)
  1. [step 8](#step-8)

## Javascript Basics
### step 1a
create a TodoApp object.  
the TodoApp object should have few properties:  
1. list - a function that should log few items to the console  
2. filters - a function that should log few filters (strings) to the console

### step 1b
create a todo item prototype - TodoItem
should get an object with these properties: description.  
the object will add these properties:  
* description (string)  
* isDone (boolean)  
should support these methods:  
1. mark as done  
2. mark as undone  
3. edit description  
// should create date for each

create a todo factory object (singleton) that will have:  
1. create method - to create a new todo  
BONUS upon creation, it will log the new item to the console

### step 2
* use [devdocs.io]  

#### Todo Item
* create a unique id for each todo item (try using Date, Math.rand)  
* add a new property - isArchived  

#### Factory
this object will replace the todo factory object
create a TodoList prototype
should get an array of json objects (in the structure of todo items)
should convert each object to a  TodoItem prototype
should support these methods:
1. add todo item
   1. add should take 2 arguments:
     1. json object
     2. (optional) index where the item would be injected (use splice)
2. remove todo item (also remove from archive)
  1. should take an id
3. archive todo item (should get the todo Item object)
4. get archived items (Array.filter)
  
## Javascript DOM

### step 3  
This step should create a Todo List View for the Todo List factory.  

create an array of **json** objects of todo items (4-5 items).  
loop through this array and create a Todo Item View for each Todo Item Model (JSON).  

#### TodoItemView
it should:  
1. get a TodoItem Instance (model) as a model  
2. set class attribute of “todo-item”  
3. set text content as some description (lorem dolor...something...)  
4. create an inner input (of type ‘checkbox’) element which its “checked” property should be set to true if the todo item is “done”  
5. create an event listener of “click” for the input - the callback function should update the done property of the todo item model as well as toggle a class of “done” according to the ‘checked’ property on the parent element (the div)  

#### TodoListView
The Todo List View should get the Todo List (a reference, acting as a model) and render the items.  
1. It should get a TodoList instance as a model.  
2. It should have a render method which will render the todo list.  
3. It should create a single todoView for each item  

## Practicals jQuery  
### step 4
this step should connect step 2 and step 3.  
1. Convert step 3 to use jquery instead of native javascript methods.  
  1. Please use **$.proxy** wisely for keeping the context of “this” where necessary.  
2. Divide each object to its own file.  
3. add “remove” for both view and model for a todo item (should be able to delete)  
  1. the html should display a “remove” button for each todo  
  2. add a proper “removeEventListener” (jquery “off”) for each ItemView  

### step 5
using **jquery**, please add these operations to the **list view** (and according to the item view):  
1. add item view  
2. remove items  
This step should emulate a full todo application where you can add todo items from the ui.  

## OOP
### step 6
complete refactoring of the app by adding finishes touches with jquery.  
1. This step should create filters for the todos.  
2. This step should use ajax for fetching the data.json for the TodoList.  

### Ajax
create a new file (data.json) and move the json todo objects from “start.js”.  
TodoList object should get a url source in its constructor to initiate an ajax call to fetch the items.  
use promises in ajax  
eventually, the todo app should work the same as in the previous step.  
### TodoList  
should have a **“fetch”** method which will populate the “this.items” with new the result.  
The “fetch” method should return a promise object (look at $.ajax api).  
The “view.render()” should be invoked after a promise “done” state.  
**BONUS** - you can also handle an “error state” with **promises** and notify the user with error.  

### OOP - Filters
The filters should:  
1. show only “done” todo  
2. show all todos (done and not done)  
3. show “not done” todos  

### Filter
1. should be a prototype object (as a Model)  
2. should also have dom button element (as A View)  
3. should display the value of the filter (“done”)  
4. should be 2 value switch  

Create a FiltersView which should get a list of filters (configuration) and a selector to render it to. This view should create a FilterView for each filter. It should trigger a “change” event for anyone who’de like to register to this event.

TodoList object should have a “filterBy” method which will return an array according to the filter.
the view should render the new result after the applied filter.
### step 7
This step should create more filters by extending or enhancing the main Filter prototype.

1. Create A new filter - search filter which gets a dynamic value as a filter value.
  1. one way to achieve that is by creating a common interface for a Filter prototype. A “check” method should be created for each filter - this method gets an item as an argument, and will be invoked in the ”filterBy” method of TodoList. In the end, there should be: Filter, DynamicFilter.
  2. second way - up to you :)
2. The list view should be filtered by the search filter value.

### step 8
*(bonus)*  
use localStorage to store the first data.json so items can be retrieved from the storage on the next time the app load.
Add a “refresh” method which will fetch items from the “data.json” and will override the existing items saved in the model.

[devdocs.io]:http://devdocs.io
[todomvc.com]:http://todomvc.com
[github repository of solutions to the practical’s steps]:https://github.com/tikalk/Javascript-Roadmap