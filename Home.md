Welcome to the upgraded-parakeet wiki!

Here is how to follow the design of this.
- Data is communicated through Rabbit MQ.
- Data is communicated in either binary or yaml format. 

## Ideas
### Getting around blocking callbacks
As a point, due to the callback method for recieving messages, it does become painful on processing big messages. A method for getting around this is to write it to a file and then have another state machine that waits to see if a file exists/contains data. If we want this to be even faster, we can use a RAM disk to do this.