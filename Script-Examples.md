### Tile scrolling
Here is an example of using the right scroll wheel on the Model 3's steering wheel to scroll through tiles on CANgage. The following LUA script will read the "ticks" from the scroll wheel, which indicates to the script that the wheel is being scrolled up or down, and then use that to increase or decrease the current page number and provide that as a variable that can be subscribed to by CANgage. 

```lua
-- get current page number
local page = CANServer_getVar("page")
if (page == nil) then
	page = 0
end    
local prevTicks = CANServer_getVar("prevTicks")

-- set how many pages you want
local totalPages = 3

-- get the number of ticks from scroll wheel and use it to change pages
if (CANServer_getAnalysisVar("SwitchStatusIndex") == 1) then
	ticks = CANServer_getAnalysisVar("RightScrollTicks")
	-- check ticks value against previous value so the action is not duplicated
	-- and ignore the result 21 which is caused when there is a multiplexor timing glitch
	if ((ticks ~= prevTicks) and (ticks ~= 21)) then
		page = page + ticks

		-- loop page number when out of range
		if (page > totalPages) then
			page = 0
		elseif (page < 0) then
			page = totalPages
		end

		CANServer_setVar("page", page)
		CANServer_setVar("prevTicks", ticks)
	end
end
```

The following Analysis Items must be imported to your CANserver for this script to work:
```json
{
	"n": "SwitchStatusIndex",
	"bid": "-1",
	"fid": 962,
	"sb": 0,
	"bl": 2,
	"f": 1,
	"so": 0,
	"s": false,
	"bo": true,
	"log": false,
	"v": 3
}
{
	"n": "RightScrollTicks",
	"bid": "-1",
	"fid": 962,
	"sb": 24,
	"bl": 6,
	"f": 1,
	"so": 0,
	"s": true,
	"bo": true,
	"log": false,
	"v": 3
}
```