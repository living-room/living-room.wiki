# LIVING ROOM BASICS

Living Room is a programmable space at Recurse Center.  <language goes here describing the biggest and most exciting goals, intentions and possibilities of the project>  Think of it as a protocol that can be used to create collaborative games, experiments in physical computing, magical real-world data visualizations and just about anything else you can think of.

At any given moment, Living Room’s coherence is defined only by the communication and collaboration of the people who are programming the space. 

To start hacking the room, there are just two concepts to understand:  *FACTS* and *PROCESSES*.

Let’s talk about facts first.  At the center of our universe is a database of strings.  We call these strings facts.  A fact can be any length and it can contain any information that you’d like.  A fact is basically just a sentence.  It’s a collection of words intended to express an idea.  

Anyone can add a fact to the database.  When you add a fact to the database, we call that an ASSERTION.  

Anyone can also delete any fact from the database.  When you delete a fact from the database, we call that a RETRACTION.  

What’s more, anyone is allowed to search for a fact in the database.  When you search the database for a fact, we call that a SELECT.

Here are some example assertions:

```js
assert(‘noah is a person at recurse center’)
assert(‘whiskers is a cat at (0.51, 0.40)’)
assert(‘socks is a cat at (0.72, 0.11)’)
assert(‘there is a mouse at (0.20, 0.85)’)
assert(‘whiskers is hungry’)
```

Maybe you’re wondering:  What are those numbers in parentheses, like (0.51, 0.40)?  Good question.  They’re normalized screen coordinates, because facts often describe something that we’d like to output to a projected screen in the room.

Here are some example retractions:

```js
retract(‘noah is a person at recurse center’)
retract(‘whiskers is a cat at (0.51, 0.40)’)
retract(‘socks is a cat at (0.72, 0.11)’)
retract(‘there is a mouse at (0.20, 0.85)’)
retract(‘whiskers is hungry’)
```

Performing a select is just a bit more complicated.  Selecting on a string will return all facts in the database that match it, like so:

```js
select(‘noah is a person at recurse center’)
```

But you can also use variables to match on any word at a given position in a fact and bind the resultant values in the return object:

```js
select(‘$personName is a person at recurse center’)
select(‘$animalName is a $animalType at ($x, $y)’)
select(‘$who is hungry’)
```

And there’s one more tool at your disposal:  The wildcard. Like a variable, the wildcard will match on any word at a given position, but it will not bind the word’s value in the return object.  To insert a wildcard, just use the $ symbol:

```js
select(‘$ is a $ at $’)
select(‘$ is a $animalType at ($, $)’)
select(‘$ is $feeling’)
```

So that’s FACTS.  

Now let’s move on to the other half of our universe:  

# PROCESSES

Processes are programs that consume facts and do things with them.  Processes often perform some small transformation on a fact, or control some behavior of an element in a fact, or use information contained within a fact to do something cool.  Consider the following hypothetical processes:

- at-recursecenter.js is a process that continuously searches the database for people who are at Recurse Center, and upon learning that a new person has arrived at Recurse Center, loudly welcomes them using speech synthesis.

- mouse-process.js is a process that continuously searches the database for mouse animals and moves them a random distance from their previous screen coordinates.

- hungry-cat-process.js is a process that continuously searches the database for cat animals who are hungry, and moves them toward the location of any known mouse animals in the database.

- cat-and-mouse-process.js is a process that continuously searches the database for cat and mouse animals that are located at normalized screen coordinates, and draws them to an HTML canvas, which we project onto the wall.

There are a few more things to understand, but the best way to learn is to come hack with us!  Here are just a few ways that you can get involved:

- Write a process that contributes logic to a group game

- Work on infrastructure optimizations

- Become a networked sensor and assert the output of your RC project to our database

- Think of cool things to do with the space

### logistics

If you are interested in hacking *right now* feel free to `git clone --recursive http://github.com/jedahan/living-room`, and start playing around in the `living-room-js` folder. Also we would love to chat and pair so just tap on @**Jonathan Dahan (S'14)**, @**Noah Levenson (SP1'18)**, or @**Ana Malagon (SP1'18)**'s shoulders. A good time to start hacking is 12:30pm every friday in Lovelace, where we go over [the state of the room](https://www.recurse.com/calendar/2005) - introducing it to new people, and going over the work. This week we will have a [game jam](https://www.recurse.com/calendar/2223) just after the state of the room.