Creating Custom Nodes
=====================

There will probably come a time in your Audiolet using life when it becomes necessary to write your own custom AudioletNode, either to add some extra DSP capability, do some tricky maths, or handle a difficult piece of routing between different inputs and channels.  Whilst in theory writing custom nodes is relatively straightforward there are a few tricks which are used throughout Audiolet for performance or clarity, so in this tutorial we will run through the creation of a node step-by-step and try to highlight any areas which may not be immediately clear.

For this example we will look at a simple node which calculates Math.pow(sample, n) for each sample.  To start with we can create our basic template for a node:

```js
var Pow = function(audiolet, value) {
    AudioletNode.call(this, audiolet, 2, 1);
};
extend(Pow, AudioletNode);

Pow.prototype.generate = function(inputBuffers, outputBuffers) {
};

Pow.prototype.toString = function() {
    return 'Power';
};
```

Here you can see we create the new class as a subclass of AudioletNode.  Where we call the constructor of AudioletNode we give three arguments, the audiolet object, a request for two inputs (one for the audio input, and one allowing us to dynamically control what power we are using), and a request for a single output.  Finally we also create a generate function which will be automatically called to do our signal processing, and a simple toString method which can come in handy when debugging.

With our basic template we now need to fully populate the constructor:

```js
var Pow = function(audiolet, value) {
    AudioletNode.call(this, audiolet, 2, 1);
    this.linkNumberOfOutputChannels(0, 0);
    this.value = new AudioletParameter(this, 1, value || 1);
};
extend(Pow, AudioletNode);
```

This adds two further lines to the constructor.  The first line calls the function linkNumberOfOutputChannels for the first input and the first output.  This ensures that the output buffer has the same number of channels as the input buffer, so a mono input gives a mono output, a stereo input creates a stereo output and so on.  The second line creates a parameter linked to the second input with an initial value of 1 for controlling which power we are raising the audio to.

With the constructor complete we can now start to look at the generate function which actually processes the audio.

```js
Pow.prototype.generate = function(inputBuffers, outputBuffers) {
    var inputBuffer = inputBuffers[0];
    var outputBuffer = outputBuffers[0];

    if (inputBuffer.isEmpty) {
        outputBuffer.isEmpty = true;
        return;
    }

    var valueParameter = this.value;
    var value, valueChannel;
    if (valueParameter.isStatic()) {
        value = valueParameter.getValue();
    }
    else {
        valueChannel = valueParameter.getChannel();
    }
    ...
```

The first half of the generate function is basically preparation for the actual processing loop.  The first two lines get the audio input and output buffers for reading from and writing to.  Note that we get them both from the 0 index, corresponding to the node's first input and the first output.

The next few lines are there for performance reasons.  Buffers can have a flag set which indicates that they are empty (i.e. filled with zeros).  Instead of processing each sample only to end up with another empty buffer we can just propagate the isEmpty flag and return.

The final lines prepare the value parameter for use.  If the parameter is using the static value then it will not change during the processing of the block of samples, so we store the value in a local variable.  Otherwise if the parameter is dynamic we call the getChannel method which returns a Float32Array containing the values to be used for each sample.

Now all of the preparation is complete we can move onto actually looping through and processing the audio.

```js
    ...
    var numberOfChannels = inputBuffer.numberOfChannels;
    var bufferLength = inputBuffer.length;
    for (var i = 0; i < numberOfChannels; i++) {
        var inputChannel = inputBuffer.getChannelData(i);
        var outputChannel = outputBuffer.getChannelData(i);
        for (var j = 0; j < bufferLength; j++) {
            if (valueChannel) {
                value = valueChannel[j];
            }
            outputChannel[j] = Math.pow(inputChannel[j], value);
        }
    }
};
```

Hopefully this final section is fairly self-explanatory.  We loop through each channel in the input, getting the Float32Arrays representing the relevant input and output channels.  For each channel we then loop through each sample, getting the corresponding parameter value if necessary.  We then read from the input channel, calculate the power, and place it in the output channel.

As you can see, when writing nodes there are a couple of little tricks you can use which you will see repeated throughout Audiolet's source code.  Hopefully this tutorial will help you through using these tricks, and clears up the process of writing custom nodes.  If you have written any nodes which you think would be more widely useful then please submit a pull request and we'll try to get them integrated fully into Audiolet.
