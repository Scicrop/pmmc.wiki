 * Controller
  - Finds boards
  - Sends Controller IP for both boards, through a GET request
 * Board-rgb
  - starts read init-conf process
 * Board-nir
  - starts read init-conf process

***

 * init-conf process:
  - starts a background thread that runs in a infinity loop each 3 seconds and collects data (imagery-plan) for the next flight

***

 * imagery-plan:
  - launch (true|false)

