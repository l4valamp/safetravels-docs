---
tags:
  - page
Categories: Tech
header image url: https://bugsblog.neocities.org/cabbypics/tech/Screenshot%202026-11-15%20175917.png
---

# Passenger Commentary System Breakdown

## Resources and References

## Notes

**Passenger Commentary** is all passenger dialogue spurred as a reaction to **How** or **Where** the player is driving, excluding Instructions and Babble (to keep the focus clear). 

This happens in 3 stages:
- Triggering: BPC_DrivingTelemetry detects an event and triggers a dispatch
- Evaluation: BPC_PassengerDialogue checks Dialogue Data-Table row conditions against the current driving state
- Selection: ??? Selects and queues dialogue for playback. 

#### Triggering:
- Takes place in BPC_DrivingTelemetry (Attached to BP_Player).
- On tick, BP_Player calls BPC_DrivingTelemetry's "Sample Driving" 
- **Sample Driving Does:**
	- Gets Seconds Elapsed Since Last Tick
	- Makes Sure It Isn't Being Called Twice
	- Uses Elapsed Seconds, Forward Vector, and Velocity to calculate:
		- Forward Acceleration
		- Forward Speed
		- Yaw Rate
		- Last Yaw
		- Lateral Speed
		- Speed
	- Calls "Read Cab Road Contact":
		- Checks if each wheel is touching asphalt (Passenger road contact int value set when wheel determines its own surface material.) Returns 1(asphalt), 2(other), or 0 (for null)
	- Calls "Update Manuevers":
		- Currently Disconnected, updates Brake Active nad Brake Time, potentially calls **Harsh Braking (Qualified) Driving Event**. 
		- Uses Forward Speed, Min Maneuver Speed, Forward Acceleration, Brake Threshold. 
	- Calls "Update Swerve"
		- Not for Swerve detection, for turning off the swerve after swerve window. 
	- Calls "Track Lateral Direction"
		- Detects Swerves, calls **Swerve (Qualified) Driving Event**.
	- If Road Contact is VALID...
	- Call "UpdateOffRoad"
		- If OffRoad is Active, and wasn't before, set OffRoadStarted game time, OffRoad to true, and **OffRoad (Started) Driving Event**. (No Duration or Severity)
		- If OffRoad is Not Active, and it was before, calculate the total time spent off road, set OffRoad to false, then **Call OffRoad (Ended) Driving Event**. (With Duration this time).
	- Call "UpdateStopped" - Structured Similarly to "Update Off Road"
		- Either calls **Stopped (Started) Driving Event**. (Only Timestamp)
		- Or calls **Stopped (Ended) Driving Event**. (Timestamp + Duration)
	- Call "Update Trip Off Road Stop"
		- Sets how many times the player has been offroad and stopped this trip.
	- Call "Publish Passenger Duration"
		- Calls **DrivingState Update Driving Event**. (Just timestamped)
		- This calls every .2 seconds and tells the passenger to check all of the values in BPC_Telemetry itself.

- All Update Driving Events are dispatched. They are listened to by BPC_PlayerPassengerManager (in the player) which sends them to the current active passenger (BP_PassengerBase) **RecieveDrivingEvent**.

![[Pasted image 20261115212752.png]]


#### Evaluation:
BPC_PlayerPassengerManager calls Receive Driving Event in BP_PassengerBase
Recieve Driving Event:
- Tells the BPC Passenger Brain Base to handle car speed
- Receive Driving Event is responsible "Select Triggered Driving Dialogue" from BPC Passenger Dialogue. It inputs a Trigger Tag, Dialogue Table, and "Is Of Road" bool (remove) 


Select Triggered Driving Dialogue
- Gets Data Table and loops through rows.
- For each, check if triggered tag matches event input. (First filters all triggered tag dialogue options)

- Evaluate Driving Row (Is Off Road)
- For Each Condition Group
- Evaluate Driving Group
- If any pass, return true
- If all fail, return false. 

- Evaluate Driving Condition
- (The Meat)
- Takes Condition Struct



- Currently just returns the first thing found. 


SYSTEM CAPABILITIES:

**Events Initiate Dialogue Evaluation.** 
- Examples
	- WentOffRoad
	- BackOnRoad
	- Stopped
	- Swerve
	- Collision
	- WrongTurn
	- ArrivedAtDestination

Designers should be able to add events just by adding new gameplay tags. Events will fire no matter whether the passenger is listening for them. 
Designers can make new lines reacting to existing events without modifying event detector or passenger blueprints.

**Condition evaluation:**
Event initiates evaluation, then conditions inside the data table row are analyzed. 

**Dialogue selection considers every viable option.** 
- Finds all rows matching trigger
- Evaluates each row's conditions
- Removes disqualified rows from valid rows pool
- Finds highest priority among eligible rows.
- Randomly chooess among rows tied at highest priority

Dialogue can change facts. Specific flags... "Facts"
HasMentionedHotel. Dialogue can form sequences. 

History is kept. 


EvaluateDrivingCondition handles 4 specific facts.
- WentOffRoad
- Stopped
- OffRoadDuration
- StoppedOffRoadDuration

Replace with centralized resolver. 

ResolveFact (FactTag, Scope)
Returns (Found, ValueType, ActualValue)

Condition evaluation becomes generic.

### Gameplay Signals, Facts, Flags

- Signals trigger dialogue
	- Passenger.Signal.WentOffRoad
	- Passenger.Signal.BackOnRoad
	- Passenger.Signal.swerve
	- Passenger.Signal.Collision
	- Passenger.Signal.Stopped
	- Passenger.Signal.MovingFromStop
- Facts
	- Passenger.Fact.IsOffRoad
	- Passenger.Fact.IsStopped
	- Passenger.Fact.OffRoadDuration
	- Passenger.Fact.OffRoadCount
	- Passenger.Fact.SwerveCount
	- Passenger.Fact.Mood


Signals are triggers. (WentOffRoad) is both a trigger and condition right now. FACTS are conditions. 

Gameplay Facts available in dialogue:

| FactTag                             | Type  | Scope    | Source       |                                                      |
| ----------------------------------- | ----- | -------- | ------------ | ---------------------------------------------------- |
| Passenger.Fact.IsOffRoad            | Bool  | Current  | DrivingStats |                                                      |
| Passenger.Fact.IsStopped            | Bool  | Current  | DrivingStats |                                                      |
| Passenger.Fact.OffRoadDuration      | Float | Incident | DrivingStats |                                                      |
| Passenger.Fact.StoppedDuration      | Float | Incident | DrivingStats |                                                      |
| Passenger.Fact.OffRoadCount         | Int   | Trip     | DrivingStats | distinct offroad episodes. counts when going offroad |
| Passenger.Fact.StoppedCount         | Int   | Trip     | DrivingStats | distinct stop episodes                               |
| Passenger.Fact.SwerveCount          | Int   | Trip     | DrivingStats |                                                      |
| Passenger.Fact.Mood                 | Int   | Current  | FactStore    |                                                      |
| Passenger.Fact.TotalStoppedDuration | Float | Trip     | DrivingStats |                                                      |
| Passenger.Fact.TotalOffRoadDuration | Float | Trip     | DrivingStats |                                                      |
| Passenger.Fact.TripDuration         | Float | Trip     | DrivingStats |                                                      |
| Passenger.Fact.WrongTurnCount       | Int   | Trip     | DrivingStats |                                                      |

FactStore keeps track of passenger memory and flags. 

Passenger.Flag.Sap.MentionedSecretBrother.
Passenger.Flag.MentionedSecret

These flags are kept in the FactStore.
