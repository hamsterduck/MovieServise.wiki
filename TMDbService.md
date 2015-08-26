##The Setup
In order to use the TMDb Service you will need to create an instance of type IMovieService and initiate it like so:

    static void Main() {
    IMovieService service = MovieServiceFactory.GetMovieService(MovieServiceFactory.TMDB);    
    }

* **IMovieService** is an Interface that MovieService classes are required to implement.
* **MovieServiceFactory** is a Class used as a factory for creating Movie Services.
* **TMDB** is a constant field member in MovieServiceFactory and it is used to specify the service you are intrested in creating.

That's about it. You are good to go.  

##Authentication
To gain access to certain functionality of the TMDB service a session ID is required.
You can receive a session ID using a valid TMDB user name and password. you should use the method
**Authenticate** providing a valid TMDB user name and password. 

type:

    service.Authenticate(yourUserName, yourPassword);

##SearchMovie(movieTitle)
Now, you can use the instance you created to invoke the method **SearchMovie**.

###Examples
Lets say you want to find the movie "Fight Club" (David Fincher, 1999). 
The **SearchMovie** method receives a string, representing the movie title. In our case, the string is "Fight Club". The function return a list of movies that go by the title "Fight Club" with their release year.

type:

    service.SearchMovie("Fight Club");

result: a list of string containing the title "Fight Club"

* Fight Club (1999)
* Fight Club: Members Only (2006)
* Superhero Fight Club (2015)
* Zombie Fight Club (2014)
* Buena Vista Fight Club (2000)
* On Location: Fight Club (2000)
* Florence Fight Club (2010)
...

##GetMovieInfo(movieTitle)
You can get more information about the movie "Fight Club" if you use the **GetMovieInfo** method.
The method searches your request using the service.SearchMovie() method and return the info of the first 
movie in the list of the results. 

###Examples
type:

   services.GetMovieInfo("Fight Club");

result: A MovieInfo object containing strings that represent info about the movie. You can present the object as a whole or pick a specific field to view by calling its property.

type:

    MovieInfo fightClub = service.GetMovieInfo("Fight Club");

and then 

    fightClub.Plot

to get only the plot of the movie.

## MovieInfo - Available Properties

* Title
* Year
* Rated
* Released
* RunTime
* Genre
* Director
* Writer
* Actors
* Plot
* Language
* Country
* Awards
* Rating

*Keep in mind that not all information is available in all the movies . 