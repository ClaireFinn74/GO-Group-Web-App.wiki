# Welcome to the GO-Group-Web-App wiki!

##Downloads before use of application:

1. You'll need to type "go get github.com/gorilla/mux" into Cmder to before using the app (without the quotations obviously)
2. You'll need to type "github.com/gorilla/securecookie" into Cmder to before using the app
3. You'll need to type "database/sql" need to type "github.com/go-sql-driver/mysql" into cmder to use

![goGet](https://almahdali9.files.wordpress.com/2014/10/7.jpg?w=705)

## Using the App:
Firstly, you'll need a registered account to sign into the app.
Once logged in you will find a textbox with a placeholder saying "your name here" to show a string being written back to you as you write into the textbox.

There are 3 main features of the app. A Joblist drop-down list, Hours-Worked drop-down list and an additional information textbox. When a value is chosen within the two drop-down lists a calculation will be done to see how much that worker should be paid for that week's work. The textbox will then allow the user to enter any information they want to send to their boss about that week's work. Once the submit button is clicked then the three values will be sent off to an email (The boss' is the intended target here).

## History of the development of the Application:

## Starting up:
1. Started off by installing GO on all team member's machines. Set up GoPath to install Macaron package.

To set up the go path you go into your "Advanced System Settings" on your machine and choose "Environment Variables" like so:

![EnvVars](https://i.stack.imgur.com/ZeExG.png)

Next you choose where on your machine you want your GoPath (must be set to get, build and install packages outside the standard Go tree) to be set up:
![GoPathSetup](http://www.webseekerz.com/sites/default/files/Webseekerz-golang-gopath.png)

Then you can set up your Go Root (directory where you installed golang): 

![GoRoot](http://lh3.googleusercontent.com/-avU2Xmk_KjU/VinR1BhJ2jI/AAAAAAAAFYE/awMQ3ps_aPg/go-root-variable_thumb%25255B1%25255D.png?imgmax=800)

2. We installed Macaron using Visual Studio Code. Set up the path to execute code using CMDER command line. We tried out a template for Macaron in Visual Studio Code called "main" using the GET method to return a string on the port 4000. Once the port was opened on Cmder using the command "go run main.go" we were able to go to the url http://localhost:4000/ and see our displayed string.


3. Downloaded Redis 3.0, couldn't get that working for Windows. Found an earlier version (Redis 2.8.19) and then got the Client and the Server running correctly. Tried out the tutorial on http://try.redis.io/ and got an understanding of how to use the Redis Database.

4. After researching some GO examples we decided we were going to try out making a drop-down list for our tradespeople. In time, we will add an overall template but for now we'll be trying out different GO features.

5. We had an issue with using Reddis and refactored the project idea to include sql instead.

## Finally deciding on the layout of our HTML Page:
6. We backtracked from using Macaron as we were having issues with getting the CSS to show up. We instead used Angular JS by placing 'ng-app' within the HTML tag to allow HTML to become the route element for AngularJS. All AngularJS applications must have a root element. Only one instance allowed, if there are more than one instances included then the first one will be used.

```
<html ng-app>
```

To use a template from Bootstrap you include a link to it within the head tags in your HTML page:

```
<head>
	<title>WorkTracker</title>
	<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
	<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css">
</head> ```

After a few attempts on getting the layout right we decided to display a header and a welcome message first:

``` <body>
	<!-- Main jumbotron for a primary marketing message or call to action -->
    <div class="jumbotron">
      <!--Changed the top header here to include a name being entered and shown back to the user with a friendly hello-->
      <div class="container">
        <h2><input type="text" placeholder="Your Name here" ng-model="yes"></h2>
		      <h3><p>Hello <span ng-bind="yes"></span></p></h3>
        <p>This is a place where you can record all of your daily duties in one place, ready to show the boss. </p>
      </div>
    </div>
```

As you can see we use a placeholder which includes a hint for the user on what to write into the textbox. We use Angular here to bind to the page what the user writes into the textbox using ng-model and ng-bind.


We then add a navbar, fixed to the top of the page. We include the title of the webapp (WorkTracker) using navbar-brand and then we use the navbar form controls to include a Username and Password textbox with a Login button. The Login button is of type "btn-success" to give it it's green colour.
```
<nav class="navbar navbar-inverse navbar-fixed-top">
      <div class="container">
        <div class="navbar-header">
          <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar" aria-expanded="false" aria-controls="navbar">
            <span class="sr-only">Toggle navigation</span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
          </button>
          <a class="navbar-brand" href="#">Work Tracker</a>
        </div>
        <div id="navbar" class="navbar-collapse collapse">
          <form class="navbar-form navbar-right">
            <div class="form-group">
              <input type="text" placeholder="Email" class="form-control">
            </div>
            <div class="form-group">
              <input type="password" placeholder="Password" class="form-control">
            </div>
            <button type="submit" class="btn btn-success">Sign in</button>
          </form>
        </div><!--/.navbar-collapse -->
      </div>
    </nav>
```

We then include a dropdown list to display our different Tradesmen's jobs:

```
<div class="row">
        <div class="col-md-4">
          <h2>Job Title</h2>
          <!-- Dropdown list with Tradesperson's job titles
  adapted from https://www.socketloop.com/tutorials/golang-populate-dropdown-with-html-template-example -->
          <select>
    <option value="Beautician">Beautician</option>
    <option value="Builder">Builder</option>
    <option value="Carpenter">Carpenter</option>
    <option value="Cleaner">Cleaner</option>
    <option value="Delivery">Delivery</option>
    <option value="Electrician">Electrician</option>
    <option value="Farmer">Farmer</option>
    <option value="Gardener">Gardener</option>
    <option value="Hair and Beauty">Hair and Beauty</option>
    <option value="Hairdresser">Hairdresser</option>
    <option value="Mechanic">Mechanic</option>
    <option value="Painter">Painter</option>
    <option value="Plumber">Plumber</option>
    <option value="Technician">Technician</option>
    <option value="Tiler">Tiler</option>
    <option value="Transport">Transport</option>
    <option value="Other">Other</option>
 
  </select>
  ```        

And an "Hours Worked" dropdown list:

```
<!-- Code adapted from http://www.w3schools.com/html/html_form_elements.asp -->
        <div class="col-md-4">
          <h2>Hours Worked This Week</h2>
          <select name="HoursWorked">
  <option value="Less than 10 hours">Less than 10 Hours</option>
  <option value="10-15">10-15 Hours</option>
  <option value="15-20">15-20 Hours</option>
  <option value="25-30">25-30 Hours</option>
  <option value="30-40">30-40 Hours</option>
  <option value="40+">40+ Hours</option>

</select>
```

We included our "Additional Information" textbox and added a function to send the form:

```
<div class="col-md-4">
          <h2>Additonal Information</h2>
          <!--Adapted from http://www.w3schools.com/tags/tag_input.asp-->
          <form action="demo_form.asp">
              <input type="text" name="AddInfo" value=""><br>
              <!--<input type="submit" value="Submit"> -->
              <button onclick="sendFunction()">Send Form</button>
    
<script>
function sendFunction() 
{
    alert("Thank you for sending us your details!");   
}
</script>    
    
<button onclick="clearFunction()">Clear</button>   
```

Lastly, we thought it fitting to include a logo for our 'company' as a footer:

```
<footer>
        <p>&copy; 2016 WorkTracker, Inc.</p>
      </footer>
```

At the bottom of our html page we include a reference to the angularjs library to be able to use it within our website:

```
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.2.3/angular.min.js"></script>
```

## The go code