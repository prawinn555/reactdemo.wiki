Welcome to the reactdemo wiki!



# Architecture


<div style="width:500px" >
🌐 Web Client  ↔️  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="40" height="40" /> ReactDemo (Javascript app)  ↔️  
<img src="http://icon-library.com/images/rest-api-icon/rest-api-icon-23.jpg" width="40" height="40" /> REST Service
</div>

# How to use the application.

# Managing Forms

A form is like a Class. It defines attributes of an Object. For example, we can create a form 'Movie', with attributes 'title', 'genre', 'main actors'.

![image](https://user-images.githubusercontent.com/50048285/81422123-d67bba00-9152-11ea-8358-1a6df3f09d9a.png)


In this page, we can list all the forms.

https://prawinn555.github.io/reactdemo/?menu=./demo/ManageForms/ManageForms

![image](https://user-images.githubusercontent.com/50048285/81422645-88b38180-9153-11ea-9989-da849f95d36a.png)

* ✚ (New form) : create a new form
* ⚙ : Edit the form (ex. add / remove attributes)
* ✎ : Edit the form in JSON format. We can apply advance features, such as define complexe structures, define REGEX on the attribute values. 
* 🔍 : View the form data (in JSON)
* 🗑 : Delete the form.
* ✚ (in the table rows) : Instanciate an object from the form.

# Managing data (form instances)

In this page http://localhost:3000/?menu=./demo/ManageData/ManageData
we can list and manage form instances.

![image](https://user-images.githubusercontent.com/50048285/81423500-cebd1500-9154-11ea-9c89-b267c33b0a45.png)

* **Filter by an object type** : Filter by type (ex. only show instances of Movie).
* 📝 : Edit a form with the RJSF framework (https://github.com/rjsf-team/react-jsonschema-form), the form is generated automatically from the FORM definition.
* ✎ : Edit the object in JSON format. 
* 🔍 : View the object (in JSON)
* 🗑 : Delete the object.
* ✚ (New instance) : create a new instance

# Example of date structure with interitance


http://localhost:3000/?menu=./demo/DynamicForm/JsonFormExample

[![](https://mermaid.ink/img/eyJjb2RlIjoiY2xhc3NEaWFncmFtXG5cdEFuaW1hbCA8fC0tIER1Y2tcblx0QW5pbWFsIDx8LS0gRmlzaFxuXHRBbmltYWwgPHwtLSBaZWJyYVxuXHRBbmltYWwgOiAraW50IGFnZVxuXHRBbmltYWwgOiArU3RyaW5nIGdlbmRlclxuXHRBbmltYWw6ICtpc01hbW1hbCgpXG5cdEFuaW1hbDogK21hdGUoKVxuXHRjbGFzcyBEdWNre1xuXHRcdCtTdHJpbmcgYmVha0NvbG9yXG5cdFx0K3N3aW0oKVxuXHRcdCtxdWFjaygpXG5cdH1cblx0Y2xhc3MgRmlzaHtcblx0XHQtaW50IHNpemVJbkZlZXRcblx0XHQtY2FuRWF0KClcblx0fVxuXHRjbGFzcyBaZWJyYXtcblx0XHQrYm9vbCBpc193aWxkXG5cdFx0K3J1bigpXG5cdH1cblx0XHRcdFx0XHQiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiY2xhc3NEaWFncmFtXG5cdEFuaW1hbCA8fC0tIER1Y2tcblx0QW5pbWFsIDx8LS0gRmlzaFxuXHRBbmltYWwgPHwtLSBaZWJyYVxuXHRBbmltYWwgOiAraW50IGFnZVxuXHRBbmltYWwgOiArU3RyaW5nIGdlbmRlclxuXHRBbmltYWw6ICtpc01hbW1hbCgpXG5cdEFuaW1hbDogK21hdGUoKVxuXHRjbGFzcyBEdWNre1xuXHRcdCtTdHJpbmcgYmVha0NvbG9yXG5cdFx0K3N3aW0oKVxuXHRcdCtxdWFjaygpXG5cdH1cblx0Y2xhc3MgRmlzaHtcblx0XHQtaW50IHNpemVJbkZlZXRcblx0XHQtY2FuRWF0KClcblx0fVxuXHRjbGFzcyBaZWJyYXtcblx0XHQrYm9vbCBpc193aWxkXG5cdFx0K3J1bigpXG5cdH1cblx0XHRcdFx0XHQiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

<!-- source 


-->

# Online live demo 🐇

Visit Live demo
* On Github page : https://prawinn555.github.io/reactdemo/
* On stackblitz : https://stackblitz.com/edit/dynamic-form5
* On codesandbox : https://codesandbox.io/s/github/prawinn555/reactdemo/tree/codeSandBox

# How to install & run 🏃‍♀️

see Readme
https://github.com/prawinn555/reactdemo


# Understand the code 🐇

See [[Code explanation]] 🤓