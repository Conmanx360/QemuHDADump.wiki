I went out and bought all the ca0132 cards, so I now have dumps for the ZxR, AE-5, and Recon3D. I'll leave this up in case people want to try it themselves or something, but I no longer need anymore dumps.


# OLD GUIDE
Here's a guide I wrote awhile ago for how to do the dumps:

First, before you capture, you need to make sure that Crystalvoice and Prostudio are disabled before. So boot into Windows and turn them off if they're on.

Now, begin capture. Let it increment the current verb counter until you no longer see the verb address incrementing. Write this address down, this is "startup complete." Now, we'll need to cycle through every output type. Write down the address before the switch and afterwards. Cycle through headphone, speaker, and then surround. Try to finish on speakers, even if you have to redo one. Then, enable and  disable pro studio. That will end the output part.

Now, for input. Switch between rear mic, rear line-in, and front mic. Then, enable and disable crystalVoice.  Now, you 
should have all the commands.	

Take all the frame files from running QemuHDADump, put them into an archive, and send them to my email: conmanx360@gmail.com .

Please send me what card you actually have, and then I should be able to get to work on figuring out how to setup your card. You will probably need to know how to compile your own kernel to test the modules I make, or you could just figure out how to compile modules for the kernel you're already on. 