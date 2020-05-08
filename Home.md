Welcome to the reactdemo wiki!

<script src="https://cdnjs.cloudflare.com/ajax/libs/mermaid/7.1.2/mermaid.min.js"></script>
<script>
mermaid.initialize({startOnLoad:true});
</script>

```mermaid
  graph LR
      A --- B
      B-->C[fa:fa-ban forbidden]
      B-->D(fa:fa-spinner);
      
```
Alternately you can use HTML syntax:

html

<div class="mermaid">
graph LR
  A --- B
  B-->C[fa:fa-ban forbidden]
  B-->D(fa:fa-spinner);
</div>

# Architecture


```
Web Client ===> ReactDemo (Javascript app)  ===>  REST Service
```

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