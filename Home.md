Welcome to the reactdemo wiki!

# See also 👀

* README https://github.com/prawinn555/reactdemo


# How to use the application.

# Part 1 : dymanic forms

## Architecture

***
<div style="width:500px" >
🌐 Web Client  ↔️  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="40" height="40" /> ReactDemo (Javascript app)  ↔️  
<img src="http://icon-library.com/images/rest-api-icon/rest-api-icon-23.jpg" width="40" height="40" /> REST Service
</div>

***

The REST service is https://github.com/prawinn555/nodejs-sql

## Managing Forms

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

## Managing data (form instances)

In this page https://prawinn555.github.io/reactdemo/?menu=./demo/ManageData/ManageData
we can list and manage form instances.

![image](https://user-images.githubusercontent.com/50048285/81423500-cebd1500-9154-11ea-9c89-b267c33b0a45.png)

* **Filter by an object type** : Filter by type (ex. only show instances of Movie).
* 📝 : Edit a form with the RJSF framework (https://github.com/rjsf-team/react-jsonschema-form), the form is generated automatically from the FORM definition.
* ✎ : Edit the object in JSON format. 
* 🔍 : View the object (in JSON)
* 🗑 : Delete the object.
* ✚ (New instance) : create a new instance

## Example of data structure with inheritance


https://prawinn555.github.io/reactdemo/?menu=./demo/DynamicForm/JsonFormExample



[![](https://mermaid.ink/img/eyJjb2RlIjoiY2xhc3NEaWFncmFtXG5cdGNsYXNzIE5ldGZsaXhQcm9ncmFtIHtcblx0XHRcblx0fVxuXG5cdFNob3cgPHwtLSBNb3ZpZVxuXHRTaG93IDx8LS0gU2VyaWVzXG5cbiAgTmV0ZmxpeFByb2dyYW0gKi0tIFNob3dcbiAgY2xhc3MgU2hvdyB7XG4gICAgIHRpdGxlOiBTdHJpbmdcbiAgfVxuXHRjbGFzcyBNb3ZpZSB7XG5cdFx0Z2VucmU6IEVudW1cbiAgICBib3hPZmZpY2VSYXRpbmcgOiBpbnRcblx0fVxuICBjbGFzcyBTZWFzb24ge1xuICAgICAgc2Vhc29uIDogc3RyaW5nXG4gICAgICByZWxlYXNlRGF0ZSA6IGRhdGVcbiAgICAgIG51bWJlck9mRXBpc29kZXMgOiBpbnRcbiAgfVxuXHRjbGFzcyBTZXJpZXMge1xuXHRcblx0fVxuICBTZXJpZXMgKi0tIFNlYXNvblxuXG5cdFx0XHRcdFx0IiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiY2xhc3NEaWFncmFtXG5cdGNsYXNzIE5ldGZsaXhQcm9ncmFtIHtcblx0XHRcblx0fVxuXG5cdFNob3cgPHwtLSBNb3ZpZVxuXHRTaG93IDx8LS0gU2VyaWVzXG5cbiAgTmV0ZmxpeFByb2dyYW0gKi0tIFNob3dcbiAgY2xhc3MgU2hvdyB7XG4gICAgIHRpdGxlOiBTdHJpbmdcbiAgfVxuXHRjbGFzcyBNb3ZpZSB7XG5cdFx0Z2VucmU6IEVudW1cbiAgICBib3hPZmZpY2VSYXRpbmcgOiBpbnRcblx0fVxuICBjbGFzcyBTZWFzb24ge1xuICAgICAgc2Vhc29uIDogc3RyaW5nXG4gICAgICByZWxlYXNlRGF0ZSA6IGRhdGVcbiAgICAgIG51bWJlck9mRXBpc29kZXMgOiBpbnRcbiAgfVxuXHRjbGFzcyBTZXJpZXMge1xuXHRcblx0fVxuICBTZXJpZXMgKi0tIFNlYXNvblxuXG5cdFx0XHRcdFx0IiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

<!-- source 

https://mermaid-js.github.io/mermaid-live-editor

classDiagram
	class NetflixProgram {
		
	}

	Show <|-- Movie
	Show <|-- Series

  NetflixProgram *-- Show
  class Show {
     title: String
  }
	class Movie {
		genre: Enum
    boxOfficeRating : int
	}
  class Season {
      season : string
      releaseDate : date
      numberOfEpisodes : int
  }
	class Series {
	
	}
  Series *-- Season

					

-->


## Part 2 : How to use MangoDB : 🎞️ Movies 📽️ Examples 🎬 🎥

<img src="https://webassets.mongodb.com/_com_assets/cms/MongoDB_Logo_FullColorBlack_RGB-4td3yuxzjs.png" width="150" alt="LogoMongoDB" />

* See [[Movies Demo with MongoDB]] 📽️
* See https://github.com/prawinn555/MongoDBMoviesDemo  for the service code. 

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