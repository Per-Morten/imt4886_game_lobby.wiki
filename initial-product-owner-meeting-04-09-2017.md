# Meeting with Simon
* Put the markdown stuff in the wiki.  
    * Can decide on confluence or github wiki.
* Simon want access to the discord channel.  
* CLI Jira plugin (if we want)  

# About the project
* We should help writing user stories.

## Background
Wanting a game lobby.
Not large enough for bachelor thesis.
Don't trust bachelor students.
Nothing is innovative, novel, etc.
Solid stable service with documentation,
which bachelor groups can use.
We will have access to PROD-3 server. (PROD-3.dev.imt.hig.no //something (virtual server))
Apache and NodeJS on it.

### Want students to:
* Start a network game
* Register their game
    * With some data
    * Course
    * Services they need
    * Might require authentication (or using FEIDE etc)
* Get key for registration their game.
    * When running the game, the process should be:
        * Game registers itself with the service
        * Game checks itself with the service

Game requests to host
match is registered towards the game id on service
Client asks for valid matches currently active on the lobby
Server responds wih a list of available matches
Client can request to join match
Game Server can choose to start game 
    * either locks entry to game and starts (default)
        * Starting peer to peer match.
            * Giving ip address to the host.
    * Or people can join while the match is running
        * Match stays in lobby as alive and joinable.
Lobby still needs to remember that the match was started
so that the host can report matches back to the lobby.
    * Can be offered to the game developers using it.
    * End of game statistics package.

Initially want:
Lobby to work. (Matchmaking)
End of match statistics
Later:
End of match statistics for single player games. (useful for serious games) (Can do continuously after started match)
Configuration information.
Matchmaking.

About the games:
* Meta information
    * Authors etc. (Need to find out)

* For the game lobbies
    * Developers can include the library
    * Examples in:
        * Both for unreal and for Unity
        * One for SDL (socket library) (C++, can build around boost)

* Find commercial alternatives (What options are out there, pros and cons)
* Has a lot of tests.

# Summing up
Initially: Lobby
* Developers register a game with the service
* Hosters send a request to host a match
* Clients search lobby for active matches (potentially game id)
* Join a match
* Service connects
* Players play together
* Once finished
* Host sends end of match report to service
* Developers can look at end of match report (Depending on what needs to be stored)

* Event logging is not directly tied with the lobby, but it would be nice if it could be merged.
* Can look at event logging for end of match report.
* What are the other interfaces we need to create. (That is up to us).
    * Potentially add download link, so you can download.

# Three parts:
* The "application/web page" that the user interacts with to use the service
* The API that the developers code against
* The service running on the server

# Importance:
* Easy to use
* API Documented to hell and back (examples)
* Extensibility is useful

# Progression
* Start creating user stories.
* Will have meeting each retrospective.
* Choose what we want at this sprint.
* Simon think we should be able to get to:
    * Game that has already been manually registered
    * Starts a match
    * A person joins the match
    * Its handed of

* Talk to third years, about what they want. (Maybe they can test our games).

# Languages
* NodeJs


