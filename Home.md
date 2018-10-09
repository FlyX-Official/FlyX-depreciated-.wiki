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
<p>4.3 <a href="#database">Database</a></p>
</li>
<li>
<p><a href="#vis">Visualizations</a></p>
<p>4.1 <a href="#wireframes">Wireframes</a></p>
<p>4.2 <a href="#flow">Flow Diagrams</a></p>
<p>4.3 <a href="#usecase">Use-Case Diagrams</a></p>
</li>
<li>
<p><a href="#toolsandlibraries">Tools and Libraries</a></p>
<p>5.1 <a href="#github">Github</a></p>
<p>5.2 <a href="#sketch">Sketch</a></p>
<p>5.3 <a href="#lucidchart">LucidChart</a></p>
<p>5.4 <a href="#nodejs">Node.js</a></p>
<p>5.5 <a href="#expressjs">Express.js</a></p>
<p>5.6 <a href="#vuejs">Vue.js</a></p>
<p>5.7 <a href="#databa">Database</a></p>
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
<h2 id="vis">4. Visualizations</h2>
<h3 id="wireframes">4.1 Wireframes</h3>
<a href="https://github.com/We-Fly/wefly/tree/master/Visualizations/Wireframes">/master/Visualizations/Wireframes</a>
<h3 id="flow">4.2 Flow Diagrams</h3>
<a href="https://github.com/We-Fly/wefly/tree/master/Visualizations/Flowcharts">/master/Visualizations/flowdiagrams</a>
<h3 id="usecase">4.3 Use-Case Diagrams</h3>
<a href="https://github.com/We-Fly/wefly/tree/master/Visualizations/Usecase">/master/Visualizations/usecase</a>