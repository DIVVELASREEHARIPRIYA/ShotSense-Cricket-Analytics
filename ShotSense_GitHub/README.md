# ShotSense | Cricket batting analysis

**Divvela Sree Hari Priya · Data analysis and manual video review · Team project**

How does a batter’s balance change between scoring shots and dot balls? On the ShotSense team, I compared scoring patterns with frame-by-frame observations of batting technique.

[View the 18-second design walkthrough](ShotSense.mp4)

![ShotSense batting mechanics design showing a side-on view at contact](mechanics.jpg)

*These are interface designs with demo data. I reviewed footage manually. The pose overlay and force readings illustrate proposed features.*

## How I reviewed a shot

1. **Start with the outcome.** I looked at how many runs the batter scored and compared outcomes across deliveries.
2. **Review the movement.** I stepped through the footage to examine posture, balance and the direction of the batter’s movement.
3. **Choose a coaching question.** I flagged changes in technique to review alongside the outcomes. A single delivery cannot establish why a shot succeeded.

## What the scorecard can tell us

![Batting dashboard with runs, balls faced, average, strike rate and boundary counts](scoring.jpg)

One check on the demo figures is to recalculate strike rate. With 186 runs from 142 balls, the result is **130.99 runs per 100 balls**. The next question is which deliveries contributed to that rate. The aggregate alone cannot identify a technique issue.

## What video can tell us

![Design concept pairing a batting frame with hypothetical force plate data](balance.jpg)

Footage can show a change in body position. Measuring the force under each foot would require synchronized sensors. For a video-only review, I would record visible movement and mark unclear frames for a second look.

## Next step

Compare clips of the same shot against similar line and length. Record the delivery ID, video timestamp, shot outcome and a short observation so a coach can revisit the evidence.
