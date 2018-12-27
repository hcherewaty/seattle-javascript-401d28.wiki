# EventEmitter

### Here's a very broad breakdown of EventEmitter methods and what they're used for:

* First we require EventEmitter: `const EventEmitter = require('events').EventEmitter;`
 
* Next, we'll create a new object from the class to use it:  `const catsOnlyWantFood = new EventEmitter;`

* `.on` method sets the listener:  `function feedCat(noms) { 
alertCat('Your ${noms} are ready, your majesty.');
}`  
`catsOnlyWantFood.on('feedCat', feedCat);`

* `.emit` method to trigger event:  `function hungryCat(Lily) { 
catsOnlyWantFood.emit('feedCat', Lily);
}`

* `.removeListener` method to remove a listener: 

`function callCat(meow) {
document.write(meow);
}` 

`function feedCat(noms) { 
catsOnlyWantFood.on('meow', callCat);
}`  

`catsOnlyWantFood.on('feedCat', feedCat);`

`catsOnlyWantFood.removeListener('meow', callCat);`