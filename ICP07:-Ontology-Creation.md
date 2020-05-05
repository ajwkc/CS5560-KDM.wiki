## Ontology creation with Protégé

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/01.png)

To run Protégé, I downloaded and extracted its tarball into my KDM virtual environment. Using the `run.sh` script opens the desktop program.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/02.png)

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/03.png)

Here is what the application looks like. Tabs displaying the active ontology and its individual entities appear on screen.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/05.png)

This is a sample ontology provided by Protégé that relates to pizza. The window above is a summary of the active antology.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/04.png)

Here is the ontology's hierarchy, separated by food, topping, level of spiciness, etc.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/06.png)

I installed the optional plugin GraphViz to produce a graphical depiction of the entire ontology, seen here.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/07.png)

To get started, I created a simple 'family' ontology, composed of People, Gender and Ethnicity.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/08.png)

Here is that ontology as viewed through WebVOWL.

### A New Ontology

I decided to create my own ontology relating movies, actors and directors. This ontology will be fairly small, but demonstrates the functionality of Protégé and how it can be used to store real world information.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/09.png)

My classes are simple: an entity is either a movie, or a person associated with a movie. A person may either act in or direct a movie.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/10.png)

Here are the object properties that relate one object to another. In other words, these are the _predicates_ that relate subject to object. `actsIn` and `starring` are reflexive, as are `directedBy` and `directs`. 

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/11.png)

These are the data properties available to our objects.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/12.png)

Finally, the individuals. Again, the dataset is limited to one actor (Tom Cruise), two directors (Tony Scott and Paul Brickman) and three films (Risky Business, Top Gun, and True Crime).

The NLP triples are as follows:
* (TomCruise starsIn RiskyBusiness)
* (TomCruise starsIn TopGun)
* (PaulBrickman directs RiskyBusiness)
* (TonyScott directs TopGun)
* (TonyScott directs TrueCrime)
* (TopGun stars TomCruise)
* (TopGun directedBy TonyScott)
* (RiskyBusiness stars TomCruise)
* (RiskyBusiness directedBy PaulBrickman)
* (TrueCrime directedBy TonyScott)

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP7/13.png)

Here is the ontology visualized in WebVOWL. Notice that both Person subclasses, Actor and Director, share the string field fullName.