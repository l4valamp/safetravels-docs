---
tags:
  - page
Categories: Tech Design
header image url: https://bugsblog.neocities.org/cabbypics/Screenshot%202026-07-22%20223828.png
---

# Creating Passengers

#### STEP 1: CREATING THE PASSENGER
- **Create passenger blueprint** 
	- Content > Blueprints > Passengers
	- Make a new folder with the passenger's name
	- Create a new child of BP_Passenger_Base
		- Name it BP_Passenger_(PassengerName)
	- Add your new passenger to DT_PassengerTagsToClasses
- **Create a new Data Table using S_Dialogue**
	- In the passenger Blueprint, set their dialogue data table to your new data table
	- Create a tag for your passenger in Passengers.(PassengerName)
- **Make your passenger testable in-level**
	- In your level, select BP_GameFlowManager if available (it should be)
	- Set the starting passenger to be your new passenger. 

#### STEP 2: WRITING THE DIALOGUE
Right now, all dialogue is being written in the data tables. In the future, we may convert these to be written in google sheets and ported over. For each line of dialogue, you will need to fill out several columns:

- ***Row Name***
	Row names serve no mechanical purpose. Mis-naming a row should not effect the row correctly playing in game. My current row names are sporadically named and I need to get them onto a system. They just need to be understood by designers. 
	`[Context]_[Qualifier]_[Variant]`
	EX: `OffRoad_FirstIncident_01` `OffRoad_Repeated_01` `Stopped_Prolonged_01`
- ***Dialogue***
	What they say. We'll get into this later.
- ***Trigger Tag***
	The trigger tag is what actually initiates the dialogue. All trigger tags (sorry this is confusing) are under Passenger.Signal.(Whatever). Explore these trigger tags to see what options are available to you. A trigger tag often calls dialogue whenever a specific event is trigger (EX. Stopped) but it can be paired with conditions to call things later. (EX. if you wanted to call dialogue after the player has been stopped for 10 seconds, pair a stopped trigger tag with a StoppedDuration condition).
- ***ConditionGroups***
	Condition groups are what get evaluated for dialogue to run. You can combine several conditions on one line of dialogue. (EX, if the player is stopped AND offroad. or if the player swerves OR hits something. or if the player misses a turn BUT the passenger has NOT mentioned the hotel before.) We will go into these in-depth later. 
- ***Priority***
	High priority beats out low priority. Kind of vibes-based right now.
- ***RepeatPolicy***
	How many times can this dialogue row play?
- ***Facts To Set On Played***
	For example, if the passenger mentions the hotel,  Passenger.Flag.MentionedHotel. This is if other dialogue rows check for it elsewhere.
- ***Cooldown Seconds***
	How long before it can play again
- ***ChainID***
	For chained dialogue
- ***ChainIndex***
	What order of the chain does this come in 
- ***Delay Before Line***
	How long before this dialogue plays in the chain?