Welcome to the Dylos2Thingspeak.

I have written a small Python script that reads values from a Dylos 1100 air quality monitor via a USB to Serial cable to a Raspberry Pi, then transmits the values to Thingspeak.

The script logs any exceptions and does retries, so there is some very limited error recovery.

Thingspeak allows up to 8 fields to be written in a channel, so you can log multiple Dylos devices from multiple Pis by using an offset parameter when you launch the script.

A comment at the head of the script provides an example of how to get it to launch automatically when the Pi boots.

This is my first use of both Python and Raspberry Pi, so moderate your expectations accordingly.
