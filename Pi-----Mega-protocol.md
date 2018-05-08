Arduino is connected to Raspberry pi usb, so it is accesable by UART communication. Transactions from Pi to Mega are called commands, while transactions from Mega to Pi are called events.

# Commands
* printText(x, y, len, message)
* clear()

# Events
* button(id, type)