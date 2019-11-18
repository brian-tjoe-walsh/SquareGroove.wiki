 * Webpage will contain two grids full of possible programmable notes. The program will increment from left to right at a certain bpm--depending on what the user has set this to--which will begin from the left, and loop around once it has hit the end. 
* Webpage allows for sharing of content after it is created and saved to a users personal list of loops.
* Webpage will allow for improvisation on top of programmed loops

### MVP's:
* Create User Auth -- this will allow for users to have their own pages, where they can maintain their created loops
* Create Grid Class -- This will connect to a front-end component, but by having a backend it will allow for a specific grid to be saved to the database. The grid will consist simply of a 2-D Array
* Seed audio files to be used for each grid location's sound -- Although we've done this in Rails, this will most likely take some time figuring out within MERN.
* Grid Page -- contains both drum & notes grids, as well as preset drum patterns and BPM knob.
* User Show Page -- Page will show list of Grid's that specific user has made, which can also be played on the page.
* Search Implementation -- In order to allow users to find each others' loops, we will implement a search function 