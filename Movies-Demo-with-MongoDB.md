# 🎞️ Finding movies !! 🎬 

This demo aim to provide a cool example how to use ReactJS + NodeJS + MongoDB.
We can also learn how to query data with Mango DB (with JSON Syntax).

## 🎮 Try it 🎳 

https://prawinn555.github.io/reactdemo/?menu=Movies/Movies


## Architecture

***
<div style="width:500px" >
🌐 Web Client  ↔️  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="40" height="40" /> ReactDemo (Javascript app)  ↔️  
<img src="http://icon-library.com/images/rest-api-icon/rest-api-icon-23.jpg" width="40" height="40" /> REST Service
</div>

***

## Finding all movies

By default, 
* the results are limited to 10 😅. We do not want to system to crash (out of memory 😂).
* the movies are sorted by year (most récents first)

However, the sample database only updated until 2015 😁.  (`2015è` Extra letter `è` is the error in the sample database 😂😂😂).

![image](https://user-images.githubusercontent.com/50048285/81807634-b7987180-951e-11ea-9cd4-b438e8e4ac37.png)


## See movie details

* Hover on the title => Fullplot
* Click on "🎞️ More data" => see the JSON detail.

![image](https://user-images.githubusercontent.com/50048285/81808219-adc33e00-951f-11ea-89d1-d53d9596a79e.png)


## Add some criteria

Example Title  : type "prada", we see that the JSON Query `"title" : "/prada/"` is constructed.

![image](https://user-images.githubusercontent.com/50048285/81808347-dea37300-951f-11ea-8600-4184c67792bc.png)

## Try criteria with number comparison ex. "less than equal" 

![image](https://user-images.githubusercontent.com/50048285/81808787-828d1e80-9520-11ea-9c14-e859596ffabf.png)

## Try to filter by actors or genres

* Clicking on the actors (cast) or the genre, will create apply a filter.
* We can see the query with [$in](https://docs.mongodb.com/manual/reference/operator/query/in/).
* The filter can is removed later (clicking at ❎).

![image](https://user-images.githubusercontent.com/50048285/81809085-0c3cec00-9521-11ea-94d6-3fb75e675789.png)

## The code

https://github.com/prawinn555/reactdemo



## For the REST service code

See 🤓  https://github.com/prawinn555/MongoDBMoviesDemo 