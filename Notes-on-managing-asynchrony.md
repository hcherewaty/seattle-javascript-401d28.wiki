## Asynchrony

**Callbacks**
While callbacks are useful in JS by handling asynchrony in programs, they're not necessarily the best way to handle this issues, especially as JavaScript evolves.  Callbacks are sometimes difficult to manage as they're not written in a linear, sequential way; therefore, it's easy to get lost in callbacks and may present more opportunities for bugs.
  
Callbacks also have _inversion of control_, meaning that they hand over the handling of data (or whatever you're receiving/producing) to something else in order to finish the program.  This can potentially create trust issues, because it's sometimes uncertain how many times a callback may be called.

**Promises**
Instead of the _inversion of control_ issue seen in callbacks, Promises handle the received data themselves, avoiding the trust issues that come with handing off control of a party.  

Promises don't get rid of callbacks, they manage them.

Promises also handle async issues in a more sequential manner.

**Async Function**
Returns an asynchronous object by operating asynchronously from the event loop.  It uses an implicit promise to return the result of the function, or be rejected if an uncaught exception is present.


