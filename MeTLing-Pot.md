MeTLing Pot is a data store of events emitted by other systems (most notably MeTL).

## MeTL Events

MeTL action | MeTLing Pot receives
--- | ---
Join Conversation | Join event
Leave Conversation | Leave event
Text on Canvas | Text entered
Ink on Canvas | Text analysed from ink
Image on Canvas | Text analysed from image

## Search MeTLing Pot

1. Login to AWS
2. Open the Lambda Console (under Compute)
3. Go to Functions
4. Select the searchMeTLingPot function
5. Actions | Configure test event

Enter the following query:

    {
      "before":9999999999999,
      "after":1482551459596,
      "query":{
        "source":["canvasContentChunkAnalyzer","metlRoom","metlActor"]
      }
    }
