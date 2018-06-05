Brainstorm about the Software components we need.

# Server side
## Must have
### Web or Mobile frontend
* Ability to scan QR code or barcode with badge serial
* Ability to Enter the name displayed and register it on the backend
* Opt Out of communication functionalities so only Name and Orga broadcasts will be received but no data sent
* Ability to send messages to a specific device or to the broadcast API
## Backend with API
* Store registration data
* Each registered device has a message bus and there is one broadcast message bus
* API endpoint for sending messages (to be used from frontend), receiver and txt-content
* API endpoint for receiving messages, this will get called with the device ID as parameter and the response will be either empty list or a list of messages to be displayed. It will look for new message in the personal message bus and it will fetch all new messages from the broadcast message bus. Messages have a type, ACTION=methodName(parameter) the method with the given parameter allows for different actions triggered from the message it receives. 


## Nice to have
### Web or Mobile frontend
* Small Application that allows anonymous users to scan the serial QR and set what name should be displayed (dependent on firmware ability to redisplay serial QR)
* Voting application (dependent on firmware to have interactive voting queries)

# Firmware
## Must have
### Libraries
* write simple libraries to talk to the sensor board and get all the data
### Basics
* Monitor buttons and trigger action accordingly
### Display functions
* [#3](../../issues/3) If no display name set yet, show QR code or barcode with serial number for scanning
* When action displayName gets received, it will need to display this name accordingly
* when action messageDisplay gets received, it will scroll the message on the display until one of the buttons gets pressed, after that it will resume in standard mode which displays the name.
* With a button press, display the MakeZurich logo
* With a button press, display the high level schedule of the hackathon
* With a button press, display all sensor data
## Communication
* Wake up if sleeping and pull new messages from the backend, if there is one display it and otherwise go back to sleep
* Connect to Kraftwerk wifi
## Nice to have
### Display functions
* With a Key press combination, display the serial QR again
* With a button press, cycle trough the sponsor logos. This might be challenging because of the available space on the badge itself
* Simple pong, snake, TicTacToe or similar game which makes use of the buttons and is suitable for the EPD


