# Technical Overview of Application 

**How to use -- run npm install and open the index.html file in a browser**

The general purpose of this JavaScript application is to offer the user a fully functional to do list.
It performs all the operations you would expect from such an app such as, write to-dos, complete to-dos, edit to-dos, complete all to-dos and filter and clear to-dos. <br/>

Due to the high level of user interaction, an MVC framework is used here, Utilising an MVC framework, the app is structured into 3 core sections:<br/>

**Model** --- Handles the data of the application, so any changes made by the user is handled through here. <br/>

**View** --– The user interface, the view will observe the model and make any necessary updates to itself as and when required.<br/>

**Controller** – Handles user input, for example adding, deleting or editing to-dos. It will then update the model. <br/>

**A to-do item has 3 possible user interactions once added to the list:**<br/>
	Mark as complete by clicking the checkbox <br/>
	Edit to-do by double clicking <br/>
	Delete to-do by hovering and clicking on the red ‘x’<br/>

**The functionality and flow of the application follow this pattern**<br/>

Using an immediately invoked function expression, App.js sets up a to-do object and on window load or hashchange will call the setView function. The Set view function sets the correct ‘route’ for the to-dos, for example if the to-do is completed, active, all to-dos or not completed. <br/>

The **controller.js** file handles all the events that could be fired on the to-do, in here you have newTodo, itemEdit, itemEditDone, itemEditCancel, itemRemove, itemToggle, removeCompleted and toggleAll. The controller takes a model and a view and manages the relationship between them, once one of the events above is called it will fire that event and update the model accordingly. The controller also contains the updateFilterState function which will update the filters based on the selected states clicked by the user, it also stores a reference to the active route in order to re filter when a new option is checked.<br/>

The **helpers.js** file contains some functions that allow for easier programming, for example there is two functions that shorten the querySelector and querySelector all taking in two parameters, selector and scope and will return scope or document.querySelector(all).  The $delegate function will attach an event handler to all elements that match with the selector : if(hasMatch); and will call the handler with the target element and event as arguments. The window.$parent function will find and return the parent node of an element IF it matches with the tag name, toLowerCase() is used here.<br/> 

The **model.js** file holds a Model function that creates a new to-do model instance and sets up the storage, it accepts elements from storage and will go through the controller and update the view.
When looking for a to-do model in storage it will accept a string or object, if no query is given it will return all of the models. If using an ID for model lookup you would pass in this for example model.read(1); this will return the model with and ID of 1, or you can match and object to model.read by matching the object elements within the query to the model in storage. <br/>

The **store.js** file will create a new client side storage object, if none exists it will create a new empty one. It sets up the functionality to find storage models based on a JS object, find all data, save new data, remove individual models and drop all models. <br/>

The **template.js** file holds some HTML escapes at the top in order to code using markup sensitive characters. It also sets up the default template for the to-do using the Template function, this defines the overall structure of the to-do element. <br/>

The **view.js** file takes the template as an argument and creates a new View object. The rest of file handles the different events upon the view object, such as remove item and set filter. <br/><br/><br/>



# Performance analysis of app and competitor app 

**Both the competitor app and our app has been tested with cache disabled, to prevent skewing of test results  **

**Competitor** - http://todolistme.net/ 

![competitorperformance](https://user-images.githubusercontent.com/40371755/46922488-c432ac00-d001-11e8-8940-4b8a3c48157d.png)

Performance audit taken using Googles lighthouse audit service.

Performance metrics:

**todolistme**<br/>

**Able to handle user input after:** 8.4 seconds<br/>
**Websites primary content is visible:** 2.1 seconds <br/>
**Website fully interactive at:** 8.96 seconds <br/>
**Performance index:** 59/100 <br/>
**Best practices score:** 73/100 <br/>
**Progressive App Score:** 35/100 <br/>

**Total download size is around 1.8Mb**

**Our App** <br/>
![ourappperformance](https://user-images.githubusercontent.com/40371755/46922498-d9a7d600-d001-11e8-836f-ec2857738d96.png)

**Able to handle user input after:** 4.2 seconds<br/>
**Websites primary content is visible:** 2.7 seconds<br/>
**Website fully interactive at:** 4.9 seconds<br/>
**Performance index:** 83/100<br/>
**Best practices score:** 80/100<br/>
**Progressive App Score:** 35/100<br/>

**Total download size is around 50.0Kb**

As you can see our web app beats the competitor in all categories listed above, more than doubling the speed of time to fully interactive.<br/>

**However there are a few areas in which can be improved to boost performance, these are:**

**1.** Consider delivering critical JavaScript inline rather than from external files<br/><br/>
**2.** Minify JavaScript before deployment, this will reduce file size and cut down load times as there is less text to parse<br/><br/>
**3.** Use viewport meta tag to improve performance on mobile devices.<br/><br/>
**4.** Potentially combine external JavaScript files into one, or cut down on code in external files and deliver inline, as the external JavaScript files are taking a combined 2 seconds to load.<br/><br/>

In order to improve the competitors web app, the following could be done for **performance**:<br/>

**1.** Eliminate render blocking resources, critical scripts can be delivered inline and non critical scripts delivered using 'async' or 'defer' . For CSS stylesheets, split them into separate files and adding a media attribute to each stylesheet link. Then organise them using a media query depending on what device the user is using, this allows the browser to call only the stylesheet needed for that device. This will give a speed improvement of 0.32 seconds.<br/>

**2.** Improve ad loading times. One particular ad took almost 0.5 seconds to load, with a file size of 49.2kb, there are 3 total ads on the page, consider reducing these or resizing current ads for better performance. Also ensure all tags are loaded asynchronous <br/>

**3.** Image streamlining, with a total of 37 loaded images and a collective loading time of around 5 seconds, consideration needs to be taken on whether they are all necessary, for example the background image (129kb) takes 1.2 seconds to load, perhaps no background would work better here, given the purpose of the app. <br/> 

**4.** Viewport meta tag should be included to cater for mobile devices efficiently and increase performance.<br/>

**5.** JavaScript should be minified, this will give an estimated loading boost of 0.28 seconds<br/>

**6.** Serving images in next gen formats such as JPEG 2000 offers better compression than older formats such as PNG and standard JPEG<br/>

**7.** Main thread work takes a total of 9.8 seconds, with script evaluation on its own taking almost 6 seconds, this could be sped up by delivering the JS in smaller payloads.<br/>

**8.** Put all CSS in one file and minify it, currently there are two CSS files unminified. <br/>

**9.** Improve 3G loading times, currently on a 3G connection the time to fully interactive is over 10 seconds, greatly reducing the portability of the app.

# Testing

* Testing of the project was done using Jasmine, Jasmine us a behavior driven development framework used to test JavaScript code. A test suite begins with a call to the global function 'describe' with two parameters, a string and a function, the string being the name of the test suite or spec and the function contains the block of code to execute to implement the suite.</br>

* Specs contain one or more expectations that test the code, a spec is defined by calling the global function 'it' which also takes a string and a function as an argument, an expectation in jasmine is an assertion that is either true or false, for example if a spec returns all true then it has passed, if it returns one or more as false, then it has failed.<br/>

* Expectations are built using the 'expect' function, this takes a value which is called the actual and using a mather function compares to the expected value. 
Any matcher can evaluate to a negative assertion by inserting a 'not' before calling the matcher.

Written tests can be found in ControllerSpec.js and the results of the tests are viewed when running SpecRunner.html

