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
</li>
<li>
<p><a href="#functionalrequirements">Functional Requirements</a></p>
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
<h2 if="team">1. Team Members</h2>
Team Members:
* Mahesh
* Nina Lee
* Bryce 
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
<h2>3. Description</h2>
<img src="https://github.com/We-Fly/wefly/blob/master/Visualizations/usecase/Screenshot_from_2018-09-26_16-31-47.png?raw=true">

