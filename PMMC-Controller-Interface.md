 * Controller
  1. Init processes:
    - Finds boards
    - Sends Controller IP for master board, through a GET request
  2. Post-init GET commands:
    - erase old images
    - list images
 * Board-rgb (master)
  - starts read init-conf process
 * Board-nir (slave)
  - starts read init-conf process

***

 * init-conf process:
  - starts a background thread that runs in a infinity loop each 3 seconds and collects data (imagery-plan) for the next flight
  - waits for a imagery-plan.launch data 

***

 * imagery-plan:
  - launch (true|false): If launch is true, it disables wifi interface

***

 * Notes:
   1. Both boards just send responses to Controller, through a basic http server implementation using Python SimpleHTTPServer module;
   2. Board-rgb (master): The board that has the barometer and the one that sends data to slave board take pictures and turn on/off the wifi interface;