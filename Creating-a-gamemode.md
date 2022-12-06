<!-- How to create a Gamemode (JS)-->
# Creating necessary files
## Creating the gamemode folder
First, you need to create a folder for your gamemode. The folder name must be the same as the gamemode name. For example, if you want to create a gamemode called "My Gamemode", you need to create a folder called "My Gamemode" in the `gamemodes` folder.
## Creating the gamemode files
Then you need to create two files in the gamemode folder. The first file is the gamemode file. The gamemode file must be called "gamemode.js". The second file is the gamemode config file. The gamemode config file must be called "gamemode.json".
In the config file, you need to add the following code:
```json
{
    "name":"My Gamemode",
    "description":"Your gamemode description",
    "version":1, 
    "versionString": "v1.0",
    "hasTeams": true
}
```
## Adding the gamemode to the gamemode list
To add the gamemode to the gamemode list, you need to add this code to the `gamemodes.json` file in the `gamemodes` folder:
```json
"your-gamemode-name": {
    "path":"your-gamemode-folder-name/gamemode.js",
    "info":"your-gamemode-folder-name/gamemode.json"
}
```
This is needed to load the gamemode when the server starts. The `path` is the path to the gamemode file. The `info` is the path to the gamemode config file.

# Creating the code
## Creating the game class
First, you need to create a class called `game`. This class must contain the following functions, also export the class at the end of the file:
```js
class game {
  constructor(devices, ser) {
    // This function is called when the game class is created
    // devices is an object containing the devices
    // ser is the serial port
  }
  init() {
    // This function is called when the gamemode is loaded
  }

  start() {
    // This function is called when the gamemode is started
  }

  stop() {
    // This function is called when the gamemode is stopped
  }

  tick() {
    // This function is called every 0.5s
  }

  hit(player, target) {
    // This function is called when a player hits another player
    // player is the player who hit the target
    // target is the player who was hit
  }

  setTeams(teams) {
    // This function is only needed if the gamemode has teams (hasTeams is true in the config file)
    // This function is called when the teams are set using the GUI
    // Teams is an object containing the player id as the key and the team id as the value
  }
}

module.exports = game; // This is needed to export the class
```
## Needed variables
You need to create the following variables in the constructor:
```js
this.values = {}; //stores the values of the devices
this.teams = []; //stores the teams
this.players = []; //it is a list containing the ids of all participating players
this.ser = ser; //the serial port
Object.entries(devices).forEach(([key, value]) => { //adds all players to the players list and sets the values of the devices
  if(value.type == "gun"){
    this.values[key] = { //stores the values of the devices (you can change the standard values, and also add more if you want)
      HP: 100, //the health of the player
      MHP: 100, //the max health of the player
      SP: 100, //the shield of the player
      MSP: 100, //the max shield of the player
      ATK: 10, //the attack of the player
      MATK: 10, //the max attack of the player
      RT: 10, //the reload time of the player (not used in the gun code yet)
      PTS: 0, //the points of the player
      KILL: 0 //the kills of the player
    }; //these values are send to the guns, so they are needed
    this.players.push(key); //adds the player to the players list
  }
});
this.colors = [ //not needed, but it is useful, because the game uses these color ids
  {name:"Red", rgb:[255,0,0]},
  {name:"Green", rgb:[0,255,0]},
  {name:"Blue", rgb:[0,0,255]},
  {name:"Yellow",rgb:[255,255,0]},
  {name:"Purple",rgb:[255,0,255]},
  {name:"Cyan",rgb:[0,255,255]},
  {name:"Orange",rgb:[255,128,0]}
];
```
## Useful functions
There some useful functions that you can use to make coding easier and to ensure compatibility:


This function is used to send a message to the gun, you can specify a specific id or leave it empty to send the message to all guns
```js
function encodeMessage(type, message, id){ 
  if(id == undefined){
    buf = "@"+type+message+"\n"
  }else{
    buf = id+"@"+type+message+"\n"
  }
  return buf
}
```
This function is used to send a message with multiple valuesto the gun you can specify a specific id or leave it empty to send the message to all guns, this will take an arary as the message and send convert it to a string in a format that the gun can understand
This is used to send the color values and the values of the devices
```js
function encodeMessages(type, messages, id){
  if(id == undefined){
    buf = "@"+type
  }else{
    buf = id+"@"+type
  }
  for(i of messages){
    buf = buf + i + "#"
  }
  buf = buf.slice(0, -1)+"\n"
  return buf
}
```
Examples:
```js
this.ser.write(encodeMessages("color", [255, 0, 255])); //set the color of all guns to purple
```
```js
this.ser.write(encodeMessages("values", [this.values[id].HP, this.values[id].MHP, this.values[id].SP, this.values[id].MSP, this.values[id].ATK, this.values[id].MATK, this.values[id].RT, this.values[id].PTS, this.values[id].KILL], id)); //send the values of the device with the id "id" to the gun with the id "id"
```
```js
this.ser.write(encodeMessage("gamestate", 1)); //Set the gamestate to 1 (waiting to start)
```
## Gamestates
The gamestates are used to tell the guns what to do. The gamestates are:
- 0: Game is stopped
- 1: Game is waiting to start
- 2: Game is running
