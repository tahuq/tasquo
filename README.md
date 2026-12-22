# tasquo

Clock page CLK2612221855C, published 2026-12-22 18:55 UTC.

tasquo tracks the tide and wind windows for small sailing crews who plan day trips along a coastline without a navigation laptop. It reads a locally stored table of forecast values, works out the hours when the current runs with the boat, and prints a one page plan that fits in a waterproof pocket.

## Who it is for

tasquo was written for crews of two to four people who sail small keelboats on sheltered water. These crews rarely carry a full chart plotter, and they often plan the trip on the dock with a paper almanac and a phone that has no signal. The tool is meant to make that planning quick, legible, and honest about what it does not know.

## Preparing data

tasquo does not fetch anything from the network. You supply a forecast table as a plain text file, with one line for each hour, and the tool reads it from disk. The file format is simple: a timestamp, a wind speed in knots, a wind direction in degrees, and a current value in knots with a sign that shows the direction of flow. Many agencies publish tables in similar shapes, and a short converter script in the tools folder handles the common layouts.

Check the timestamps before you trust the output. If the file is in local time but the tool expects universal time, every window will shift by the same number of hours, and the plan will look plausible while being wrong. tasquo prints the time zone it assumed at the top of every report to make this mistake easy to spot.

## Building a plan

Run tasquo plan with the file, the start time, the end time, and the name of the harbor. The command selects the hours that fall in your window and marks each one as favorable, marginal, or poor. Favorable hours have a following current, a steady breeze between eight and fifteen knots, and a direction that lets you reach the planned mark without tacking.

The plan then lists suggested departure and return times. It leaves a buffer of forty minutes at each end, because the first and last stretches of a day are the hardest to predict. You can change that buffer with a flag, but the default has been chosen to keep crews from pushing into a window that closes early.

## Reading the output

The report uses three columns: the hour, a short status word, and a note. Notes are only printed when something unusual happens, such as a wind shift larger than thirty degrees between two hours or a current that turns mid window. An empty note means the numbers were steady.

tasquo never claims certainty. Every report ends with a line stating the age of the forecast file and how many hours remain before it should be replaced. Crews who ignore that line do so at their own risk, and the tool's authors would rather that line be impossible to miss.

## Limits

tasquo does not know about tide heights, shallow banks, or buoys. It cannot replace a depth sounder or the judgment of a skipper who has sailed the water for years. It assumes wind and current are the only drivers of a plan, which is a reasonable approximation for sheltered coasts and a poor one for open water. If your route crosses a tidal gate, use the warnings file to add a manual note.

## Warnings file

The warnings file lets you attach a line of text to any hour or range of hours. Each warning appears in the plan as a bold marker. Use it for reminders about a closed slipway, a harbor pilot who has asked you to call, or a bridge that opens only on the hour.

## Keeping records

Every plan you print can be saved with the save flag. The saved file includes the forecast timestamp, the settings in effect, and the final plan. Keeping these files helps crews review what they expected and what actually happened, which is the best way to improve the defaults over a season.

## Building from source

The program is written in a single language with no runtime dependencies beyond the standard library. Build scripts produce a binary for each major platform. The sample forecast files in the fixtures folder are synthetic and should not be used for real decisions.
