MeTLing Pot is a data store of events emitted by other systems (most notably MeTL).

## MeTL Events

Action | Note
--- | ---
Join Conversation | Join event
Leave Conversation | Leave event
Text | Text
Ink | Text from ink
Image | Text from image

## Search MeTLing Pot

1. Login to AWS
2. Open the Lambda Console (under Compute)
3. Go to Functions
4. Select the searchMeTLingPot function
5. Actions | Configure test event
    
    {
       "before":9999999999999,
       "after":0,
       "query":{
           "source":["canvasContentChunkAnalyzer","metlRoom","metlActor"]
       }
    }
