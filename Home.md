Little bit of back story.


The [first version](https://github.com/wisesabre/MovieDbExample/tree/Version1.0) of this code base was [submitted to Reddit](http://www.reddit.com/r/iOSProgramming/comments/2x9iga/can_someone_code_review/) for a code review. 

for the record, I justified by design decisions by
>Project has been structured so that each folder/group has clear responsibility.

>**Core data**
>I am using Coredata for persistence. Coredata comes handy for support since it has built in support for searching, sorting, displaying and persisting data. CoreData model is divided into 2 sections. _CDMovie will be regenerated in the event of any change in model design, but CDMovie will never be regenerated. 
>Models are also responsible for making their network requests.
>We are using parent/child model for saving coredata objects.

>***StoryBoard***
>We are using Storyboard, with combination of Xib’s so that story board stays small and manageable.

>***Appdelegate***
>We have moved auto generated coredata code from app delegate to special singleton. Which also manages the coredata contexts. 

Here is the summary of issues raised by follow redditors. 

### Networking
* Use NSURLSession and avoid AFNetworking.

###Model layer
* MovieDatabaseContext is leaking implementation details. CDMovie shouldn't have to know that it needs to save 3 contexts, move the save logic into the context
* CDMovie is doing too much. Models should generally be pretty dumb objects just for storing data. Move the network calls and the parseMovieResponse methods somewhere they make sense (And ideally aren't static).
* multi-nested blocks... screams for an extraction to separate methods, even if only for readability.

### Unit Testing
* tests seem a little sparse. what's the coverage?

### General
* When you're making calls to fetch data it's usually best to call the completion blocks on the main thread. That way your UI doesn't have to worry about it (and have multiple blocks to move back to the main thread)
* Using valueForKeyPath is very old school. Use [] where possible. It just looks so much cleaner
* Some of the string formatting is raising warnings because of using NSInteger without casting to long.
* NSDateFormatters are expensive to create and should be reused where possible. These are created on demand right now
* Right now when you handle a response you do a lookup by each movie ID, it's much more efficient to get the movies for all the IDs you're going to need and stick them in a dictionary. This is an ugly pattern but it's a big win for performance
* It always irks me when people leave in the auto generated comments and methods. If you're not using didReceiveMemoryWarning then just delete it
* that big ass try/catch block in CDMovie.m
* uses of self within blocks causes memory leaks
* cell reuse isn't correct (not clearing values before setting new)
* tightly coupled dependencies. (not a big deal for a small project, but if you're trying to get on a large scale app/team this is big)


So basically, I will be addressing these issues one by one in the master branch. 

