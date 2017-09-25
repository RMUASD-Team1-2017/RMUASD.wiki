The VF61 use a very convoluted method of defining GPIO numbers. The process is as follows:

Select a pin you want to use on the carrier board. For the iris, look at page 22 [here](http://docs.toradex.com/100069-iris-datasheet.pdf).

Look up which signal name the pin corresponds to. Match it with the signal name for the VF61 [here](http://docs.toradex.com/101355-colibri-vf61-datasheet.pdf)

Find the port and match it to CPU pin number [here](http://developer.toradex.com/knowledge-base/gpio-alphanumeric-to-gpio-numeric-assignment#Vybrid)

### Example

Pin 13 on the X16 iris header have the signal name 98.
98 corresponds to the PTC1 CPU port, which corresponds to CPU pin 46.