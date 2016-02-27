![LOGO](http://res.cloudinary.com/yellowfire/image/upload/v1453013880/logo_a37wse.png)
### Design
***

To be completed soon

### Demonstration
***
A demo is available on the Heroku platform running the latest version of the ThreeSixty web application at https://yellowfire-threesixty.herokuapp.com. The demo is using the Hobby Dynos plan therefore it might be slow at times

### How to run
***
To run the ThreeSixty web application the following Java command should be executed

**Unix**

    java -jar target/threesixty-0.1.0.jar --spring.profiles.active=prod --server.port=$PORT --spring.data.mongodb.uri=$MONGOLAB_URI --threesixty.mailing.key=$SENDGRID_API

**Windows**

    java -jar target/threesixty-0.1.0.jar --spring.profiles.active=prod --server.port=%THREESIXTY_PORT% --spring.data.mongodb.uri=%THREESIXTY_MONGOLAB_URI% --threesixty.mailing.key=%THREESIXTY_SENDGRID_API%

**spring.profiles.active** Enables the production profile within the web application

**server.port** The server port that the web application should listen on for requests

**spring.data.mongodb.uri** The MongoDB database connection URL (i.e. mongodb://127.0.0.1:27017/test)

**threesixty.mailing.key** The Send Grid mailing API key to be used by the application


### User interface
***
![Assessment screen](http://res.cloudinary.com/yellowfire/image/upload/v1456549916/Assessment%20screen.png)



