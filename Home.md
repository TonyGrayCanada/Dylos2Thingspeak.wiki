Welcome to the Dylos2Thingspeak.

I have written a small Python script that reads values from a Dylos 1100 air quality monitor via a USB to Serial cable to a Raspberry Pi, then transmits the values to Thingspeak.

The Dylos reports particle concentrations in units of particles per cubic foot /100.

http://www.dylosproducts.com/dcproairqumo.html

https://www.amazon.ca/gp/aw/d/B01CCF6V3A/ref=yo_ii_img?ie=UTF8&psc=1

https://www.amazon.ca/gp/aw/d/B00QUZY4UG/ref=yo_ii_img?ie=UTF8&psc=1

The script logs any exceptions and does retries, so there is some very limited error recovery.

Thingspeak allows up to 8 fields to be written in a channel, so you can log multiple Dylos devices from multiple Pis by using an offset parameter when you launch the script.

A comment at the head of the script provides an example of how to get it to launch automatically when the Pi boots.

This is my first use of both Python and Raspberry Pi, so moderate your expectations accordingly.

I have just returned to find that several days of data were lost from one of my units because the USB port changed.  This is likely because the serial cable fell off of the Dylos and I just plugged it back in.  It would be nice if the script would 
1. Save up uncommunicated data in a local file so it wouldn't be lost (wouldn't have helped here)
1. Check for the presence of ttyusb devices 1,2 and 3 if ttyusb0 isn't responding.
