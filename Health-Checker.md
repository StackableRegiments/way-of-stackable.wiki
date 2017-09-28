# Status Bars

There are 4 status bars at the top left of a MeTL conversation. Measurements are stored for a period of 60 minutes.

1. Health Status. This displays an aggregate score, which includes latency (time taken to send a packet to the server and back) and render time (time taken to render all stanzas to the board).
2. Attendance Status. 
3. Conversation Activity.

If the success rate of either server or latency are less than 1 (ie there have been one or more errors during the stored period), the background of the status bars becomes red until the success rate for the entire stored period returns to 1.