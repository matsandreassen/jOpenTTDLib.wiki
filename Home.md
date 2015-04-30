Welcome to the jOpenTTDLib wiki!

# Description
Library for polling OpenTTD-servers in java applications inspired by the PHP project OpenTTDLib.

# Usage
The entry point for the library is the GameQuerier interface. There is currently only one implementation: UDPGameQuerier. This object can be used thusly:

    GameQuerier q = new UDPGameQuerier( host, localPort, port );
    Game game = q.getAllInformation();
    System.out.println( game.toString() );

This prints all the information the GameQuerier has gathered.
If you want to monitor a server and listen for events:

    OpenTTDListener myListener = null; // Implement your listener
    ServerMonitor mon = new ServerMonitor( gameQuerier, 2000, false);
    mon.addListeners( myListener );
    mon.start();

Calling start will cause it to spawn a poller thread and start monitoring the specified server by polling it every 2 seconds. If you've added at least one listener, events will fire which your listeners can handle.

# About
## Project inception
**Inception Date:** December 10th, 2007
**Authors:**
* Mats Andreassen [matsa@pvv.ntnu.no](mailto:matsa@pvv.ntnu.no)
* Eivind Brandth Smedseng [eivbsmed@gmail.com](mailto:eivbsmed@gmail.com)

## Background
The project started out as a port of the PHP-project OpenTTDLib based
out of [http://www.ohloh.net/p/openttdlib](http://www.ohloh.net/p/openttdlib).
At the time of project inception OpenTTDLib was at version 0.3.
When the port was complete we decided to build more features into the
our library, to make it more flexible out-of-the-box.
Among the more challenging things that had to be done other than
reverse engineering what parts of UDP packets meant what there was
the parsing of OpenTTD's date format. Just as OpenTTDLib we ended up
having to consult the OpenTTD code, more specifically in date.cpp.

## Main features
* Getting general(1) server information through JOTLQuerier-class.
* Getting detailed(2) server information through JOTLQuerier-class.
* Continously updating a server and receiving notable events(3) as the game progresses by using the ServerHandler-class.

### (1) General information includes:
* Server name
* Current game date
* Game start date
* Maximum allowed number of companies
* Number of companies currently in play
* Maximum allowed number of clients
* Number of clients currently connected
* Maximum allowed number of specators
* Number of spectators current connected
* Game revision/version
* Language the server is running
* Is the server password protected?
* Is the server dedicated?
* Tileset of current game
* Map size of current game
* Map name in current game
* Number of new graphics in play

### (2) Detailed information includes:
Client information(Deprecated since 0.6.2):
* Name
* Spectator or player
* Join date

Company information:
* Current Id (useful for removing company from play when you're an admin)
* Name
* Inaugeration year
* Company worth
* Company balance
* Company income
* Is the company password protected?
* Company performance
* Number of vehicles
* Number of stations
* Clients connected to this company at the moment

### (3) Events include:
* End of game.
* Start of new game.
* When a new company manages to reach the top of the ranking.
* When the different kinds of rail becomes available. NOTE: If the server has deactivated electric rail through the patch this is undetectable through communication with the server.
* When new companies come into play.
* Pause/Unpause-events.
* Client joins/quits(pre 0.6.2)