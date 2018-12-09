# WE FLY(name pending)
## Table of Contents 
<ol>
<li><p><a href="#team">Team Members</a></p></li>
<li>
<p><a href="#introduction">Introduction</a></p>
<p>2.1 <a href="#purpose">Purpose</a></p>
<p>2.2 <a href="#process">Process</a></p>
</li>
<li>
<p><a href="#description">Description</a></p>
<p>3.1 <a href="#client">Client</a></p>
<p>3.2 <a href="#server">Server</a></p>
<p>3.3 <a href="#database">Database</a></p>
</li>
<li>
<p><a href="#requirement">Requirements</a></p>
<p>4.1 <a href="#uiReq">Non-Functional Requirements</a></p>
<p>4.2 <a href="#funcReq">Functional Requirements</a><p>
<li>
<p><a href="#vis">Visualizations</a></p>
<p>5.1 <a href="#wireframes">Wireframes</a></p>
<p>5.2 <a href="#flow">Flow Diagrams</a></p>
<p>5.3 <a href="#usecase">Use-Case Diagrams</a></p>
</li>
<li>
<p><a href="#toolsandlibraries">Tools and Libraries</a></p>
</li>
</ol>
<h2 id="team">1. Team Members</h2>

* Mahesh Ravuri

* Nina Lee

* Bryce Remick

* Matt Cagle

<h2 id="introduction">2. Introduction</h2>
<h3 id="purpose">2.1 Purpose</h3>
<p>The idea behind WeFly(name pending) is to automate the process of finding the cheapest available airline tickets. There are many websites that exist to find cheap tickets, but they only search from one city to another. This is a one-to-one relationship. Our idea is to expand this search into a many-to-many relationship. Instead of searching for the cheapest tickets from a specific airport to a different specific airport, our website will search for the cheapest tickets from airports within a certain radius to airports within a certain radius. This enables a larger ticket dataset, which will inherently increase the odds of finding an extremely low priced airline ticket.
</p>
<h3 id="process">2.2 Process</h3>
<p>We will require a user to input a source airport and destination airport along with a radius(miles) and a calendar date or span of days. Once we have this user data, we have two options: 

1. Plug this data into several REST APIs which will return all the ticket data(price, date, airline, city, etc..) for the specified dates.

2. Compare this specified user data with a database full of routinely prefetched ticket data. (This could be a years worth of ticket data or more).

Whatever option we choose, we will then have to find the cheapest tickets and then display them on the front end. Each ticket object will contain a url of the source, which is where the user can actually purchase the ticket. 
</p>
<h2 id="description">3. Description</h2>
<h3 id="client">3.1 The Client </h2>
<p> 
The client is the user interactive experience. This is a web-application that users utilize to interact with the rest of the components. The client’s role is to use the location that was inputted by the user to acquire the city and the cities in the surrounding area. In addition, the client will also filter the cities with airports and display them on a map to visualize it. The client will also provide preferences that users can choose from, such as the radius of the surrounding cities, one-way flights, round trip prices, and a filter to filter the cheapest price on the flight tickets acquired from the server. Lastly, the client will display the ticket prices and store them in a data structure and filter out the cheapest tickets. 
</p>
<h3 id="server">3.2 The Server</h2>
<p>
The server is responsible for processing all requests from all clients, then it interacts with the database if necessary, and then relays the responses back to the users. The server is always running, handling user requests or just gathering flight data up to the next 9 months for major destinations so we can get responses with very minimal latency</p>

<h3 id="database">3.3 The Database ( elasticsearch )</h2>

<p>The database is interacted through nodejs. The database will also store real-time information such as Airports, ticket prices, origin location( City, Country [lat,long] ), destination location( City, Country [lat,long] ), trip duration, origin departure time, destination arrival time, airline
</P>

<h2 id="requirement">4. Requirements</h2>
<h3 id="uiReq">4.1 Non-Functional Requirements</h3>

<h4><em>4.1.1 Non-Functional Requirements 1.1</em></h4>
<p><strong>ID: NFR1</strong>
<br>
TITLE: Home Page
<br>
DESC: Once the page has loaded, the user will be presented with a few search bars where they can input destinations, dates; a Round Trip, One Way, and Search Button; an empty sidebar in which the results will fill, and an interactive map.
<br>
RAT: In order for the user to see his/her options
<br>
DEP: None.
<br>
</p>
<h4><em>4.1.2 Non-Functional Requirements 1.2</em></h4>
<p><strong>ID: NFR2</strong>
<br>
TITLE: Round Trip Button
<br>
DESC: Given that the user has clicked on this button, the Return Date Calendar bar will remain
<br>
RAT: In order for the user to choose a return date
<br>
DEP: NFR1
<br>
</p>
<h4><em>4.1.3 Non-Functional Requirements 1.3</em></h4>
<p><strong>ID: NFR3</strong>
<br>
TITLE: One Way Button
<br>
DESC: Given that the user has clicked on this button, the Return Date Calendar bar will disappear
<br>
RAT: In order for the user to only choose the departure date
<br>
DEP: NFR1
<br>
</p>
<h4><em>4.1.4 Non-Functional Requirements 1.4</em></h4>
<p><strong>ID: NFR4</strong>
<br>
TITLE: Departure Search Field 
<br>
DESC: Given that the user has clicked on this search field, the user will be able to enter their departure location
<br>
RAT: In order for the user to choose the departure location.
<br>
DEP: NFR1
<br>
</p>
<h4><em>4.1.5 Non-Functional Requirements 1.5</em></h4>
<p><strong>ID: NFR5</strong>
<br>
TITLE: Destination Search Field 
<br>
DESC: Given that the user has clicked on this search field, the user will be able to enter a destination location.
<br>
RAT: In order for the user to choose a destination location.
<br>
DEP: NFR1
<br>
</p>
<h4><em>4.1.6 Non-Functional Requirements 1.6</em></h4>
<p><strong>ID: NFR6</strong>
<br>
TITLE: Departure Date Calendar
<br>
DESC: Given that the user has selected this field, the user will be able to select their departure date.
<br>
RAT: In order for the user to select the day they wish to depart from the location.
<br>
DEP: NFR1
<br>
</p>
<h4><em>4.1.7 Non-Functional Requirements 1.7</em></h4>
<p><strong>ID: NFR7</strong>
<br>
TITLE: Return Date Calendar
<br>
DESC: Given that the user has selected this field, the user will be able to select their return date.
<br>
RAT: In order for the user to select the day they wish to be returning from the location.
<br>
DEP: NFR1, NFR3
<br>
</p>
<h4><em>4.1.8 Non-Functional Requirements 1.8</em></h4>
<p><strong>ID: NFR8</strong>
<br>
TITLE: Radius Slider Bar
<br>
DESC: Given that the user has selected this field, the user will be able to select the radius(in miles) of their departure and destination location.
<br>
RAT: In order for the user to select the radius of their locations, searching for nearby airports.
<br>
DEP: NFI1
<br>
</p>
<h4><em>4.1.9 Non-Functional Requirements 1.9</em></h4>
<p><strong>ID: NFR9</strong>
<br>
TITLE: Search Button
<br>
DESC: Given that the user has clicked on this button or pressed Enter on their keyboard, the search will bring up an interactive web map of the destinations and the prices of the tickets of the selected destinations which will be presented in the empty sidebar. 
<br>
RAT: In order for the user to be able to see their cheapest ticket option and see a map of the surrounding destinations of where the cheapest tickets are available for departure.
<br>
DEP: NFR1, NFR4, NFR5
<br>
</p>
<h4><em>4.1.9 Non-Functional Requirements 1.9</em></h4>
<p><strong>ID: NFR9</strong>
<br>
TITLE: Interactive Map
<br>
DESC: Given that the user has clicked on the search button, the user will be presented with a map of the locations chosen. If the user has chosen a radius for the locations, the map will also show the nearby airports of the locations chosen. In addition, the map will also display a line connecting the departing airport to the destination airport.
<br>
RAT: In order for the user to see the location of the departure and destination flight and the nearby airports of the locations.
<br>
DEP: NFR1, NFR8, NFR9
<br>
</p>
<h4><em>4.1.10 Non-Functional Requirements 1.10</em></h4>
<p><strong>ID: NFR10</strong>
<br>
TITLE: Sidebar
<br>
DESC: Given that the user has clicked on the search button, the user will be presented with flight tickets of his/her location and flight tickets of the nearby airports if the radius was chosen by the user.
<br>
RAT: In order for the user to see their flight ticket prices and nearby airport flight ticket prices, to find the cheapest option.
<br>
DEP: NFR1, NFR9
<br>
</p>

<h3 id="funcReq">4.2 Functional Requirements</h3>
<p>This section contains all of the functional and quality requirements of the software system.</p>
<h4><em>4.2.1 Functional Requirement 1.1</em></h4>
<p><strong>ID: FR1</strong>
<br>
TITLE: Access web application
<br>
DESC: A user should be able to go to the web application on any browser.
<br>
RAT: In order for the user to use the web application.
<br>
DEP: None.
<br>
</p>
<h4><em>4.2.2 Functional Requirement 1.2</em></h4>
<p><strong>ID: FR2</strong>
<br>
TITLE: Search
<br>
DESC: Given that the user has loaded the web application successfully, the user will be posed with a few search fields that they can fill out accordingly and buttons to choose whether they want a round trip or a one way trip. Those search fields are From, To, Departure Date, Return Date, and Radius (optional). The buttons are Round Trip and One Way trip. If the fields aren't fill out correctly, it'll throw an error message to the user. 
<br>
RAT: In order for the user to search for cheap flight tickets based on the dates and their chosen airports.
<br>
DEP: FR1
<br>
</p>
<h4><em>4.2.3 Functional Requirement 1.3</em></h4>
<p><strong>ID: FR3</strong>
<br>
TITLE: Search results in a map view
<br>
DESC: Given that the user has entered all the correct information in the search fields, the results will be displayed in an interactive map. 
<ul>
<li> On the map, the relevant flight From and To locations will be shown according to what locations the user has inputted.</li>
<li> The surrounding airports of the From and To locations based on the radius</li>
</ul>
<br>
RAT: The way results are displayed on a map
<br>
DEP: FR2
<br>
</p>
<h4><em>4.2.4 Functional Requirement 1.4</em></h4>
<p><strong>ID: FR4</strong>
<br>
TITLE: Search results in a list view
<br>
DESC: 
<ul>
    <li>Given that the user has entered all the correct information in the search fields, the ticket results will be 
     displayed in the sidebar. The results will be displayed in a top-down fashion where the top of the list are the 
     tickets of the beginning date chosen till the ending date chosen.</li>
    <li> The ticket will be shown in a box which will display:
     <ol>
         <li>The airport you're departing from, to the airport you'll arrive at</li>
         <li>Ticket Price</li>
         <li>The time and date from departure and the time and date of arrival</li>
         <li>Duration of the flight</li>
         <li>How many layovers the flight will have</li>
     </ol>
 </li>
</ul>
<br>
RAT: The way results are displayed in a list
<br>
DEP: FR2
<br>
</p>

<h2 id="vis">5. Visualizations</h2>
<h3 id="wireframes">5.1 Wireframes</h3>
<a href="https://github.com/We-Fly/wefly/tree/master/Visualizations/Wireframes">/master/Visualizations/Wireframes</a>
<h3 id="flow">5.2 Flow Diagrams</h3>
<a href="https://github.com/We-Fly/wefly/tree/master/Visualizations/Flowcharts">/master/Visualizations/flowdiagrams</a>
<h3 id="usecase">5.3 Use-Case Diagrams</h3>
<a href="https://github.com/We-Fly/wefly/tree/master/Visualizations/Usecase">/master/Visualizations/usecase</a>

<h2 id="toolsandlibraries">Tools and Libraries</h2>
<ul>
<li>Github</li>
<li>Sketch</li>
<li>LucidChart</li>
<li>Node.js</li>
<li>Express.js</li>
<li>Vue.js</li>
<li>Database</li>
</ul>

