### What is a function and where is it useful?

A function is a mathematical algorithm that satisfies a very convenient requirement. For each input-value, there is precisely one output-value. You may remember this as the rule that a function must pass the 'vertical-line test'. The 'vertical-line test' means that, as I was taught, if you run a vertical line (ie. roll a pencil) over the graph, with the pencil pointing toward yourself, the pencil will never touch more than one point on the line at once. The graph below mostly passes, but I can't draw apparently, so it does fail. Woops.

![a graph of a toy car moving over time](https://raw.githubusercontent.com/SplendidStrontium/splendidstrontium.github.io/master/notes/wiki/img/600x300-cardisplaced.png)

This ensures that the graphs show what they're supposed to show; an object moving through physical space. An object cannot be in two places at the same time, nor can a car have two velocities at once. To describe motion such as this, you may use notation such as `y = mx + b`. This is a very useful notation because we have one input: `x`. Every unique `x` has its own, single value for `y`. This is great because computers like to follow a list of very specific instructions to get their output. If we want to tell our computer to draw a shape, we need a very simple list of instructions for it to follow. However, we do not want to draw lines; We are trying to predict the motions of the planets. 

We will try to construct the necessary foundation for reducing the motions of the planets to a set of coordinates generated in time-steps.

