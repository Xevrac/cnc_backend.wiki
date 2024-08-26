<img src="https://i.ibb.co/PF3B9qn/logo.png">

<hr>

Welcome back commander,

This is the cnc_backend docs.

Here will reside as much documentation as possible, you are all welcome to contribute. I (Xevrac) will add as much as time allows me.

The intent behind this is so others can pickup on components, code and works where I leave off or don't have time or experience to implement. 

There's **no support** on getting the client running, nor any issues you run into. This is for advanced users only, the game is not in a playable state yet. If you're not a developer, check back later for a release!

## Client Information

* Published by Electronic Arts
* Developed by Victory Games
* Uses BlazeSDK `3.19.4.0`
* Uses EAWebKit `13.2.1.0`
   * Source Code for EAWebKit is readily available from EA via GPL and closest available version is [13.2.0.0](https://gpl.ea.com/packages/EAWebKit_13.3.2.0.0.zip)
* Uses Frostbite `1015362`
   * BF3 (FB2) is roughly `665523`
   * BF4 (FB3) is roughly `1235684`
   * CNC uses a very late FB2 or a very early FB3
* Some of the assembly structure can be identified by BF3 `.PDB`
* Client outputs basic data to `C:\Users\%userprofile%\Documents\CNCO_DL`
   * Folders: Screenshots, Temp Logs (Client), Server Logs
* Client configuration file is `./Scripts/Win32Game.cfg`

## Running the game
> ℹ️ This process requires a lot of configuration steps; in future this will be much more simplified. If you're not a developer, **do not proceed** as some of these changes can cause unintended consequences to your Windows operating environment if done so incorrectly.

* To run the game you need to have
   * Patch hosts in Windows 
      * [Here](https://xevnet.au/f/cnc_patched_hosts.txt) is the reference file to patch the hosts
   * Create a local loopback adapter and statically assign it with IPv4 address `10.20.102.99`
   * **Todo**: [Built-in webserver](https://github.com/Xevrac/cnc_backend/issues/5)
   * **Temporary**: Use a external webserver tool like RebexTinyWebServer for hosting the [www content](https://github.com/Xevrac/cnc_backend/blob/main/cnc_shellui_wwwroot-1.2.2.zip) locally on machine
       * ⚠️ If you don't do this, game will have black screen as the ShellUI web elements cannot be found
   * CNC build `150805`
   * Patched `cnc.exe` to bypass activation
      * MD5 `23769e6d2db774e230b786e37adda6be`
   * Patched `dinput8.dll` to redirect addresses
   * Create `.bat` file and add **only** these args:
      * `CnC.exe -thinclient 0 -Core.LogLevel Debug -Core.DiablogLevel Debug`

## Client Implementations

* Game is heavily server-sided in its architecture
   * Uses a new **javascript** layer that can be called upon using specified commands
   * [Here](https://xevnet.au/f/cnc_js_commands_eawebkit.txt) is a list of all the **JS** commands, this layer is powered by EAWebKit
   * [Here](https://xevnet.au/f/cnc_client_commands_fb.txt) is a list of all the **client** commands, these are compiled into the Frostbite game directly

> ℹ️ The JS layer can interact with the client layer via ..execute call which fires the client function inside the Webkit function for execution.
> E.g. gameclient.execute('Render.DrawFps true')

## Web Requests

The game when launched makes a request to an Amazon S3 bucket that no longer exists. That is why the screen is black if you just launch it with no shell to point it to. 

When the game launches it makes a GET request to `./config.cncg2/cncprod150805.cfg` and this is what establishes the games initial configuration or what we like to call _environment_.
* You can take a look at it [here](https://xevnet.au/f/cnc_prod150805_example.cfg)

URIs to note:
* s3.amazonaws.com/config.cncg2/
* https://stgwww.cnc.ea.com
* https://prdwww.cnc.ea.com

Some media content can be retrievable using Web Archive. However a lot of the core components that would have saved us a lot of time weren't captured due to a robots.txt unfortunately. 

We need to create the ShellUI again from scratch. This is a slow process and will take time. We do not have any reference `html`, `js` or `css`. 

## JS Requests

As mentioned above the JS layer can interact with the client layer via ..execute call which fires the function to the client for execution.

When recreating the ShellUI we can interact with the game using javascript but the catch is we need to dissect each request the game is expecting. Here are some simple examples for you to understand.

**Quit Game**

`function quitClient() {
    gameclient.execute('RTSClient.Quit');
}`

**Create Game (Blaze)**

`function createBlazeGame() {
    shellaccesslayer.execute({
        _response: ShellResult,
        url: "/blaze/createGame?gameName=XEVRAC&players=4"
    });
}`

**Start a WebsocketListener on port 9876 for example**

`function startWebsocketListener() {
                shellaccesslayer.startWebsocketListener(function(event) {
                    ShellResult(event.data);
                }, 9876);
            }`

**Try to connect to game locally (non Blaze)**

`function executeSalamanderGameReady() {    
                const request = {
                    _response: ShellResult,
                    _resource: "/salamander/attribute",
                    playerID: "999",
                    key: "GameReady",
                    value: "localhost"
                };
                shellaccesslayer.execute(request);
            }`

Tries to connect to game on port 54321.

You can see more complex examples in the .js implementation itself under /shell/js of the wwwroot directly attached to this repo.

## Network

Port for redirector is `42127`

Port for backend is `10071`

Internal serverIP is `10.20.102.99`

Default WebsocketListener() port is `9000`

"/blaze/joinGame?gameID=1" looks for `PORT = 3659 (0x0E4B)`