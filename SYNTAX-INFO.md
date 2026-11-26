# Terminology (IMPORTANT)
1. Meshes ARE the same thing as accessories.
2. When I say "data", I am talking about both FLAGS and MESHES/ACCESSORIES.

# How to Add Flags/Meshes to Teams
## Adding Flags
1. Start up the "Flag Viewer" map.
2. Then press A once you've loaded in.
3. Move on to the next set of instructions, "Assigning by Name".

## Adding Meshes
1. Copy paste the command "{ACCESSORY:{ALL:{ALLMUTATORS:FLAGS}}:{ALL:{ALLMUTATORS:MESHES}}}" into the "ACCESSORY" output without the quotes to assign meshes to all flags.
2. If you want to customize what meshes are assigned to which flags, you will need to learn how to use commands in "Assigning by Commands."

## Assigning by Name
1. Search for the data you want and click it. This will add it to your output to the top.
2. Once you've finished configuring, copy your output.
3. Go to the CONFIGURATION menu for the mutator, and paste your output into either Eagle or Raven.

Note that **meshes go in accessory outputs and flags go in flag outputs.**

Also it is possible to add MULTIPLE flags to a team. Bots are randomly assigned flags to them upon spawning in. The capture points they capture will have its flag texture changed to whatever the bot's assigned flag is.

You can visualize what a bot's assigned flag is using [accessory packs](https://steamcommunity.com/sharedfiles/filedetails/?id=3425849225).

<img src="https://i.imgur.com/czXAVYu.png"> 

This assigns Belgium and Brazil to the team with this config.

## Assigning by Commands (OPTIONAL, ADVANCED)
**WARNING: This sort of configuration is advanced and you might get lost. This is not required to learn. However it CAN be super useful if you are a person looking to create some interesting configurations.**

Commands are helpful tools used to automate or create interesting scenarios with datas for your game. For example, if you wanted to randomize what flag a team got at the start of the round, you could use the RANDOMIZE command to do so. Or if you wanted to assign every flag to a team, you could also do that in one command without typing out each flag.

For the example I will be showing below, I'll be getting every single flag from a pack and assigning it to one team.

1. To begin using a command, you want to press the one you want on the left. In our case, press **"ALL"**
2. Commands start and end with brackets. This tells the framework a command is being used.
3. Within the brackets, the first word before the first colon tells the mutator what command is being used
4. After that first colon are **arguments** which are additional information sent to the framework on how to deal with the command.
5. Delete the example text after the first colon
6. Place the cursor pointer in the text box for where you plan for the TEXT to spawn. In this case, it should be after the first colon.
7. Press the **MUTATORS** button to browse mutators
8. Select the mutator(s) you want
9. As you select, you will notice the text box will become populated with the mutators.

<img src="https://i.imgur.com/LE9Q4Re.png">

Congralutations! You've successfully completed your first command. This will add all the flags given here to a team. 

Keep in mind that every argument is treated as a list so you can add as MANY of a specific datatype as you want into an argument. For example, since the **"ALL"** command takes a **MUTATOR** input, you can add **MULTIPLE** mutators and **"ALL"** will grab the flags from ALL of them. Here's a visualization of what this might look like:

Assigning by Name: "Russia,Germany,USA,UK,Turkey,North Korea,South Korea"

Assigning by Command: {ALL:MIANPOLITICALFLAGS} -> OUTPUTS "Russia,Germany,USA,UK,Turkey,North Korea,South Korea"

See how much easier it is to add in all your flags because of the "ALL" command?

You can also use commands within commands. Here's an example: {ALL:{ALLMUTATORS:Flags}}
This command adds ALL flags from ALL of the flag packs that are installed. Note how there are more brackets within the "ALL" command. This is to indicate the next command which will then have its own set of arguments you need to define. In this case, we call "ALLMUTATORS:Flags" which outputs every single flag pack installed, then it passes it to the "ALL" command which then uses all those flag packs to then output every single flag from those flag packs. Here's a visualization:

{ALL:{ALLMUTATORS:Flags}} -> {ALL:MIANPOLITICALFLAGS,MIANPRIDEFLAGS,EXAMPLEPACK2,EXAMPLEPACK3}

If you want to learn the rest of commands or want more examples, you can see below in "More Information on Commands:" and "Example Configs"

### More Information On Commands:
```
-- The below are commands that can be run in ANY output

LIST: "{LIST:ADD_OR_GET:ADD_NAMES_HERE}" -- Can be used to add or get a user-defined list filled with names
Example: {LIST:ADD:Super Powers:Russia,UK,US} -- Adds a user-defined list named "Super Powers" which includes Russia, UK, and the US
Example 2: {LIST:GET:Super Powers} -- Returns the list "Super Powers" which consists of Russia, UK, and the US

COUNT: "{COUNT:SOME_LIST}" -- When given a list, COUNT will return how many values is in it.
Example: {COUNT:USA,Germany,Russia} -- Returns three because there are three in the list.
Example 2: {COUNT:{ALL:MIANPOLITICALFLAGS}} -- Returns the amount of flags within the Political Flags pack.
Example 3: {COUNT:{LIST:GET:Super Powers}} -- Returns three flags which are Russia, UK and the US because they are part of the "Super Powers" list

OPERATOR: "{OPERATOR:OPERATION_TO_USE:A_NUMBER_TO_START:NUMBERS}" -- Returns a number modified by a certain operation and a list of numbers.
Example: {OPERATOR:ADD:2:5,10,13} -- Returns 30 because the starting number is 2, and the numbers to add onto 2 are 5, 10, and 13. This gives a sum of 30.

ALLMUTATORS: "{ALLMUTATORS:FLAGS_OR_MESHES}" -- Returns all the mutator ids
Example: {ALLMUTATORS:FLAGS} -- Returns every single flag pack in a list. This could be used in the ALL command to retrieve every single flag from the given packs.
Example: {ALLMUTATORS:MESHES} -- Returns every single mesh pack in a list. This can be used in the ALL command to retrieve every single mesh from the given packs.

ALL: "{ALL:MUTATOR_IDS}" -- Returns all the flags from select mutator(s)
Example: {ALL:MIANPOLITICALFLAGS} -- Returns all the flags from the Political Flags pack

RANDOMIZE: "RANDOMIZE:DATAS:A_NUMBER"
Gets a random specific number of data(s) from a given list.
Example: {RANDOMIZE:USA,Russia,Germany,UK:2} -- This would give me two random datas from the datas I chose: USA, Russia, Germany, UK.

PLAYER: "PLAYER:FLAGS_OR_MESHES:ADD_NAMES_HERE"
If you wanna be special, you can assign flags/accessories to yourself here. This is a separate list that is unique to you. Thus you will only get flags/accessories from this list and nobody else. If you wanted to be the only British person on your team, you could do that.
Example: {PLAYER:FLAGS:USA} -- Assigns the USA flag to the player actor
Example 2: {PLAYER:MESHES:Vest,Front Helmet} -- Assigns the vest and front helmet accessories to the player actor
Example 3: {PLAYER:FLAGS:Russia,Germany} -- Assigns the Russia and Germany flag to the player actor 

-- The below are commands ONLY for the accessories/meshes output
ACCESSORY: "{ACCESSORY:FLAGS:MESHES}" -- Assigns accessories to a list of flag(s). This is required if you want to set up accessories in your game.
Example: {ACCESSORY:USA,Germany:Side Helmet,Front and Back} -- Assigns the Side Helmet and Front and Back accessories to the USA and Germany flag. Any actors that spawn with these flags assigned WILL be given these meshes.

-- The below are commands ONLY for the flag outputs.
TEAMNAME: "{TEAMNAME:FLAGS:EXAMPLE_NAME}" -- Changes the team name for a list of flag(s)
Example: {TEAMNAME:USA:United States} -- This would change the USA flag's team name to the "United States" in game. Keep in mind, this DOES not add the flags to the team. This only changes its team name. If you want to add the flag, you need to add its name into the output as usual.

TEAMCOLOR: "{TEAMCOLOR:FLAGS:255,255,255}" -- Changes the team color for a list of flag(s)
Example: {TEAMCOLOR:Russia,Britain:0,0,0} -- This would change the team colors for Russia and Britain to the black color. Keep in mind, this DOES not add the flags to the team. This only changes its team color. If you want to add the flag, you need to add its name into the output as usual.

FLAGCOLOR: "{FLAGCOLOR:FLAGS:255,255,255}" -- Changes the flag color for a list of flag(s)
Example: {FLAGCOLOR:Britain:255,255,255} -- This would make the United Kingdoms flag extremely white. Keep in mind, this DOES not add the flags to the team. This only changes its flag color. If you want to add the flag, you need to add its name into the output as usual.


More commands may be added in the future! If you want have a command suggestion, reach out and I may add it!
```
## Example Configs
```
-- In the FLAGS output
Example 1: RUSSIA,Germany,USA,UK
This assigns Russia, Germany, USA, and the UK flags.

Example 2: RUSSIA,{TEAMCOLOR:{ALL:{ALLMUTATORS:FLAGS}}:255,0,0}
This assigns RUSSIA to the team and changes colors of all team colors for every flag to RED.

Example 3: {RANDOMIZE:{ALL:{ALLMUTATORS:FLAGS}}:20}
This assigns 20 random flags from all installed flag packs.

Example 4: BRAZIL,CANADA,{ALL:MIANPOLITICALFLAGS}
This assigns Brazil, Canada and then ALL the flags from the Political Flags pack afterwards.

EXAMPLE 5: {RANDOMIZE:{ALL:MIANPRIDEFLAGS}:{OPERATOR:DIVIDE:{COUNT:{ALL:MIANPRIDEFLAGS}}:2}}
This randomizes HALF of the flags within the MIANPRIDEFLAGS flag pack.

-- In the ACCESSORIES output
EXAMPLE 6: {ACCESSORY:{ALL:{ALLMUTATORS:FLAGS}}:{ALL:{ALLMUTATORS:MESHES}}}
This assigns ALL accessories you have installed to ALL flags you have installed

EXAMPLE 7: {ACCESSORY:{ALL:{ALLMUTATORS:FLAGS}}:{RANDOMIZE:{ALL:{ALLMUTATORS:MESHES}}:10}}
This assigns 10 RANDOM ACCESSORIES out of ALL accessories you have installed to ALL flags you have installed

```
## Some Tips
Nothing is case-sensitive. Do not worry about capitalization whatsoever.

You can add multiple datas and commands to any team as long as they are separated by commas.

The order of the output matters! If you want the framework to use a color and name from a specified flag for your team, that FLAG must be typed first in the configuration!

**ACCESSORIES** can only be added to flags in the **ACCESSORIES** output
**FLAGS** can only be added to teams in the **FLAG** outputs

**THE FOLLOWING PARAGRAPHS DO NOT APPLY FOR MESHES:** If using commands, it is important to note that the framework deliberately avoids adding in flags already assigned to a team for each command. For example, if you use the ALL command to add all flags to one team, and then use it on the other team, you will find that the other team WILL not have the flags given BECAUSE the other team already has those flags. This is to avoid giving teams the same flags in order to prevent players from getting confused on what team owns a capture point.

There is an option to choose whether EAGLE or RAVEN is assigned first in the CONFIGURATION menu. This likely matters to you if you use commands because of the given tip above (this doesn't matter for meshes). You can also choose if the framework should randomly decide for you if you are crazy like that.
