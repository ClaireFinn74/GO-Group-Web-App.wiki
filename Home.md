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
1. Started off by installing GO on all team member's machines. Set up GoPath to install Macaron package.
To set up the go path you go into your "Advanced System Settings" on your machine and choose "Environment Variables" like so:
![goPathEnvVariables](https://www.google.ie/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwiV76CmgrjQAhWJBcAKHUTWDysQjRwIBw&url=http%3A%2F%2Fgolang.dotnetjalps.com%2F&bvm=bv.139250283,d.ZGg&psig=AFQjCNE9LrLO2S7uopr3oFtrrbyGK4RwfA&ust=1479754757951413)

Next you choose where on your machine you want your GoPath to be set up:
![GoPathSetup](https://www.google.ie/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwjj-Lu2g7jQAhXJJcAKHQchA6cQjRwIBw&url=http%3A%2F%2Fwww.webseekerz.com%2Fblog%2Fhow-setup-golang-windows-7.html&bvm=bv.139250283,d.ZGg&psig=AFQjCNE9LrLO2S7uopr3oFtrrbyGK4RwfA&ust=1479754757951413)
2. We installed Macaron using Visual Studio Code. Set up the path to execute code using CMDER command line. We tried out a template for Macaron in Visual Studio Code called "main" using the GET method to return a string on the port 4000. Once the port was opened on Cmder using the command "go run main.go" we were able to go to the url http://localhost:4000/ and see our displayed string.
3. Downloaded Redis 3.0, couldn't get that working for Windows. Found an earlier version (Redis 2.8.19) and then got the Client and the Server running correctly. Tried out the tutorial on http://try.redis.io/ and got an understanding of how to use the Redis Database.
4. After researching some GO examples we decided we were going to try out making a drop-down list for our tradespeople. In time, we will add an overall template but for now we'll be trying out different GO features.
5. We had an issue with using Reddis and refactored the project idea to include sql instead.
6. We backtracked from using Macaron as we were having issues with getting the CSS to show up. We instead used Angular JS by having 'ng-app' within the HTML tag to allow HTML to become the route element for AngularJS. All AngularJS applications must have a root element. Only one instance allowed, if there are more than one instances included then the first one will be used.
![ngApp](http://angularjs.learnwebtutorials.com/graphics/adding-ng-app-directive-html-tag.jpg)