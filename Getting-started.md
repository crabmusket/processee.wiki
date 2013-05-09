Ready to code some pictures?
Then read on!
This guide will walk you through constructing a simple program like the flower demo.

## The Basics

If you already know CoffeeScript, or you're really impatient, you can skip this first section.

### The CoffeeScript Arrow

To get started with Processee, you only need to know a bit about CoffeeScript.
The most important symbol you'll see is the arrow: `->`.
It defines a _function_, or a chunk of instructions that can be performed and _return_ some value.
For example, we can write a function to add one to a number:

    addOneTo = (number) -> number + 1

`number` is the number we want to add one to.
The value _returned_ is simple `number` plus one.
The arrow separates the function's _argument_ (`number`) from its _definition_ (`number + 1`).

Functions are _called_ by putting an argument after them, like this:

    x = addOneTo 3

Of course, `x` is now `4`.
If a function has no arguments, you can define and call it like this:

    sayHello = -> console.log "Hello"
        sayHello()

Note there are no parentheses on the left of the arrow (because there are no arguments),
but there are parentheses after the function name when we call it.
(Note how we _call_ the `console.log` function with the _argument_ `"Hello"`!)

Now, what about this?

    someFunction -> console.log "Hello"

This is actually _calling_ `someFunction` with an _anonymous function_ (which prints `"Hello"`) as an argument.
It's the same as this:

    tempFunction = -> console.log "Hello"
    someFunction tempFunction

Okay, now let's get started!

### The `processee` object

Most of what you do in Processee will be inside calls to some _methods_ of the `processee` _object_.
If that doesn't mean much to you, have a look at this:

    drawStuff = ->
        @canvasSize = dim 200, 200
        @drawSquare
            x: 100
            y: 100
            size: 30
    
    processee.once drawStuff

`once` is one of the `processee` object's _members_, which just means functions that belong to an object.
It takes a function, and calls that function one time at the start of the program.
If you wanted to save a couple of lines, you could also write this:

    processee.once ->
        @canvasSize = dim 200, 200
        # And so on

This uses the _anonymous function_ pattern I told you about in that section you might have skipped.
You can think of this as just replacing `drawOnce` with everything from the arrow onwards.

## Drawing stuff

You probably noticed that funny block of code above that looked like:

    @drawSquare
        x: 100
        y: 100
        size: 30

This is a function call, where the argument is an _object_ with three _members_: `x`, `y` and `size`.
Don't worry about the `@` in front of the function name; just know that most Processee functions need it to be there.
Processee knows that those three lines make an object because they're indented further out than the function call itself.

Guess what this function does.

Yes!

It draws a square at coordinates `100, 100` with size 30.
(That means the square is 30 pixels wide and 30 high.)
The _members_ of the object can be in any order, and you can even leave some out:

    @drawSquare
        size: 30

Processee will substitute some default values for the ones you leave out.
If you want to save space, you can wrap your _object_ in curly braces and write it all on one line, like this:

    @drawSquare {x: 100, y: 100, size: 30}

Notice how you have to put commas between the members if they're on the same line.

### Primitives

Now you know how to call a drawing function, let's explore some different ones.

`@drawRect` draws a rectangle.
It needs a `width` and a `height`, instead of just a `size` like we gave `@drawSquare`.
But like `@drawSquare`, it needs `x` and `y` coordinates.
If you don't give it any, they'll default to `0`.

