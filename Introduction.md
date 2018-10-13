Welcome to the Hacker-UI-Base-Prison-Architect wiki!

This page will show you some of the basic methods to make a UI using the mod
The pages on the side bar will show you everything the mod currently has to offer

# Creating your first UI
Take a look at this example. It creates a UI through the Update() function
_Sadly you cant do this without basing it off timing from my knowledge_ 

     `
	local Time = Game.Time;
	local UIDelay      = 0.1; -- game seconds
	local UIReady      = Time();
	local UIcur = 0
	function Update() 
		if Time() > UIReady then
			if UIcur == 0 then
				UI = Object.Spawn("UIStarter",0,0)
				ens = this.GetNearbyObjects("Workman",9999999999)
				for i,v in pairs(ens) do
					following = i
				end
			end
			if UIcur == 1 then
				UI.posX = 50
				UI.posY = 50

				UI.ele = "Caption"
				UI.termText = "Haha Yes!"
				UI.newEle = true
			end
			if UIcur == 2 then
				UI.ele = "Patch"
				UI.termWidth = 5
				UI.termHeight = 2
				UI.termSubType = 6
				UI.batchEle = true
			end
			if UIcur > 2 then
				UI.posX = following.Pos.x + 1
				UI.posY = following.Pos.y 
				UI.relocate = true
				
				UI.editAt = true
				UI.targetIndex = 1
				UI.termText = math.floor(following.Pos.x) .. "," .. math.floor(following.Pos.y) 
			end
			UIcur = UIcur + 1
			UIReady = Time() + UIDelay
			
		end  
	end
    `
Lets take a closer look at this

    `
     UI = Object.Spawn("UIStarter",0,0)
     ens = this.GetNearbyObjects("Workman",9999999999)
     for i,v in pairs(ens) do
         following = i
     end
    `
This spawns the UIStarter object _(An object needed for every UI)_ The rest of this script just grabs a staffmember for later

    `

	UI.posX = 50
        UI.posY = 50
	UI.ele = "Caption"
	UI.termText = "Haha Yes!"
	UI.newEle = true

    `

Notice how this works sort of like a function. That is because Prison Architect wont allow you to pass functions nor arrays through as properties. A workaround for this is to set each asking value of a function as a property of the object. and use set a value as true when you want it to start a function. This is the main reason why your forced to use a timing based system when making UIs

**posX/posY is the position of the element

ele is the element wanting to be spawned

termText is the text you want to put into the caption element

and finally newEle tells the UIStarter that you want a newElement** 

_(The bools relating to functions are to set to false afterwards so you can set it back to true any time you want to call a function)_

Now that you at least have some understanding try to fool around with this example to make your own UIs. Keep in mind everything you need is on the sidebar of this wiki