
=Universal Puzzle Controller API v2.0.0=
Our Puzzle Controller is network-enabled - and we know the power and opportunity that a device with a well-documented and open API can bring.

So here it is! '''Our UPC API!''' ''Designed for creators like you!'' If you ever get stuck, ping us at [[mailto/hello@escaperoomsupplier.com|hello@escaperoomsupplier.com]]
==How to find UPC on local network?==
The UPC is especially designed to work with ERCC. So to find the UPC on the LAN, we need to mimic the ERCC and send a UDP packet with payload '''<code>Hello_from_ERCC</code>''' on broadcast address (for example IP address <code>192.168.0.24</code> it is '''<code>192.168.0.255</code>''', you can use this [https://www.site24x7.com/tools/ipv4-subnetcalculator.html subnet calculator] or another [https://jodies.de/ipcalc?host=192.168.0.24&mask1=24&mask2=#:~:text=Broadcast%3A%20192.168.0.255 calculator] to calculate your own address) at port '''<code>9811</code>'''.

''To test this, you can use the great open source tool called [https://packetsender.com/download Packet Sender] created by [https://github.com/dannagle Dan Nagle]!''

As soon as UPC receives our ''&quot;magic packet&quot;'', it will start sending it's own UDP packet to the &quot;sender of hello&quot; address also on port '''<code>9811</code>''' with payload: '''<code>UNIVERSAL_XXXXXXXXXXXXXX</code>''' (where <code>XXXXXXXXXXXXXX</code> is a 14-character UPC serial number). '''It's called &quot;the hearthbeat&quot; and is sent approximately every 9 seconds.''' ''If you don't receive the hearthbeat message for more than 10 seconds, it could mean that the UPC is turned off or it's offline.''
==How the UPC informs about it state chnage?==
It's simple! The UPC makes an HTTP POST request ''([https://en.wikipedia.org/wiki/Webhook#Function HTTP webhook])'' to the <code>/</code> path on port <code>4000</code> of the &quot;ERCC&quot; IP address (it's the last one from which the UPC received the <code>Hello_from_ERCC</code> packet from) with a state payload.

The payload is described in the [[#sample-response|sample response]] section of the &quot;Actual state info&quot; API request.

&lt;WRAP left round tip 60%&gt; ''Remember!'' '''You can't use the ERCC and your own HTTP server to get the UPC state at the same time!'''

The UPC will always make the &quot;state webhook&quot; to the last IP address from which it received a Hello packet. &lt;/WRAP&gt;
==Available API requests==
To make an API request to the UPC, you must send JSON POST data to the controller's IP address on port <code>80</code>.
:?: //Info:// Each request has an <code>id</code> field. It is the serial number of the Universal Puzzle Controller that is '''required'''.
''To test these requests you could use the pretty good [https://insomnia.rest/download Insomnia - The Collaborative API Client and Design Tool] or the more complex [https://www.postman.com/downloads/ Postman - an API platform for building and using APIs]. Maybe a CLI fan? Then go with [https://en.wikipedia.org/wiki/CURL cURL]'' 😉

Example cURL command:

<syntaxhighlight lang="bash">curl --request POST \
  --url http://_IP_ADDRESS_:80/ \
  --header 'content-type: application/json' \
  --data '{
    "id": "_UPC_ID_",
    "command": {
        "name": "state"
    }
}' </syntaxhighlight>
-----
===Actual state info===
====Actual state info====
===Description===
UPC stores info about the current game and the whole universal state. This data can be retrieved through this command.
===Syntax===
{| class="wikitable"
|+
!Request Method
!Command name
!Requires command object
|-
|GET             
|state         
|no                       
|}
===Sample request===
<code json> curl http://<UPC_IP_ADDRESS_HERE>/?command=state </code>
===Sample response===
<code json> {
  "id": "14032987114600",
  "sv": "11",
  "hv": "1",
  "puzzle_state": {
    "number_of_steps": "1",
    "current_step": "0",
    "attempt_number": "0"
  },
  "universal_state": {
    "machine_state": "2",
    "output_state": "1",
    "input_states": "63"
  },
  "message": {
    "type": "info",
    "content": "OK!"
  }


} </code>
*'''id''' - Universal Puzzle Controller Serial Number
*'''sv''' - Its Software Version
*'''hv''' - Its Hardware Version
*'''puzzle_state''' - This object stores data about the current game state. It contains data like progress and so on.
**'''puzzle_state'''.'''number_of_steps''' - This value informs us about how many steps our game has. For game ''&quot;state&quot;'' it will be one, but for ''&quot;sequence&quot;'' game it will be &gt; 1.
**'''puzzle_state.current_step''' - Current step of our game. We can see the progress of game by making <code>(current_step / number_of_steps)*100</code>
**'''puzzle_state'''.'''attempt_number''' - This value will increase every time when players broke good sequence. Eg. in ''&quot;sequence game&quot;'' this will occur when correct pattern is <code>1,2,4,3,2,1</code> and players do <code>1,2,4,5| &lt;sequence broken - ATTEMPT NUMBER UP&gt;</code>.
*'''universal_state''' - This object stores data about UPC itself. User can get from it info about current state, output relay state and so on.
**'''universal_state'''.'''machine_state''' - This is machine state ID described in [[upc/upc-api#command-object|table]] above.
**'''universal_state'''.'''output_state''' - If <code>1</code> relay is triggered if <code>0</code> it isn't, simple?
**'''universal_state'''.'''input_states''' - Oh, that is very interesting. This number is the decimal representation of its binary version which represents inputs state of Universal Puzzle Controller, eg. according to this [https://www.rapidtables.com/convert/number/decimal-to-binary.html converter] <code>(63)10 = (111111)2</code> - which means that none of six sensors was triggered while requesting this command.
*'''message''' - This object will contain info about confirmation or other events send by UPC.
**'''mesage'''.'''type''' - This type can be on of these: '''info''', '''confirm''', '''hearthbeat''', '''error''' or '''other'''.
**'''message'''.'''content''' - “Content is king.” [https://medium.com/@HeathEvans/content-is-king-essay-by-bill-gates-1996-df74552f80d9 Bill Gates Essay] - just simple text content of the message.
-----
===UPC state change===
====Description====
Universal can be in progress, can be won or it can be armed (waiting for the players). You can override this state by using this command.
====Syntax====
{|
!Command name
!Requires command object
|-
|settings
|yes
|}
=====Command object=====
<syntaxhighlight lang="json">"universal_set": {
  "machine_state": "<UPC_MACHINE_STATE_ID_>"
} </syntaxhighlight>
*'''UPC_MACHINE_STATE''' - One of the machine states ID described as below:
{|
|
|Machine State ID
|Description
|-
|ARMED
|0
|Puzzle is ready
|-
|IN PROGRESS
|1
|User started solving the puzzle
|-
|WIN
|2
|User won the puzzle
|-
|LEARNING
|3
|Puzzle is learning new modes
|}
====Sample request====
<syntaxhighlight lang="json">{
  "id": "_UPC_ID_",
  "command": {
    "name": "settings"
  },
  "universal_set": {
    "machine_state": "_UPC_MACHINE_STATE_ID_"
  }
} </syntaxhighlight>
====Sample response====
<syntaxhighlight lang="json">{
  "id": "14032987114600",
  "sv": "11",
  "hv": "1",
  "puzzle_state": {
    "number_of_steps": "1",
    "current_step": "0",
    "attempt_number": "0"
  },
  "universal_state": {
    "machine_state": "_UPC_MACHINE_STATE_ID_",
    "output_state": "1",
    "input_states": "63"
  },
  "message": {
    "type": "info",
    "content": "MACHINE_STATE_CHNG"
  }
} </syntaxhighlight>
-----
===Remote state of inputs override===
====Description====
If players can't solve puzzle then the game master can manually override the state of universals input.
====Syntax====
{|
!Command name
!Requires command object
|-
|settings
|yes
|}
=====Command object=====
<syntaxhighlight lang="json">"universal_set":{
  "input_number":<INPUT NUMBER>,
  "input_state":<NEW INPUT STATE>
} </syntaxhighlight>
*'''universal_set'''.'''input_number''' - Index of input number.
*'''universal_set'''.'''input_state''' - State can be one of below:
**<code>0</code> - input is manually untriggered
**<code>1</code> - input is manually triggered
**<code>2</code> - input state is automatically read from its pin (manual mode off)
====Sample request====
<syntaxhighlight lang="json">{
  "id":"_UPC_ID_",
  "command":{
    "name":"settings"
  },
  "universal_set":{
    "input_number":_INPUT_NUMBER_,
    "input_state":_NEW_INPUT_STATE_
  }
} </syntaxhighlight>
====Sample response====
<syntaxhighlight lang="json">{
  "id": "14032987114600",
  "sv": "11",
  "hv": "1",
  "puzzle_state": {
    "number_of_steps": "1",
    "current_step": "0",
    "attempt_number": "0"
  },
  "universal_state": {
    "machine_state": "0",
    "output_state": "1",
    "input_states": "63"
  },
  "message": {
    "type": "confirm",
    "content": "INPUTS_OVERRIDED"
  }
} </syntaxhighlight>
-----<references />
