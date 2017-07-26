To get my reading history from Pocket, I'm going to use [`pocketr`](https://github.com/filipstachura/pocketr) (not on CRAN, doesn't seem to be the full workflow necessary, presumably for privacy reasons)

Documenting the Pocket developer API:

- Make a new app [here](https://getpocket.com/developer/apps/new)
  - Give it a name (mine is `qupo` for "queck-pock" :duck:),
     - to [eventually] correspond to the repo at [`queck/pock`](https://github.com/queck/pock)

- To handle 'secrets' (confidential credentials for the API authorisation process) 
  I will follow the guidance of Jenny Bryan [here](http://happygitwithr.com/api-tokens.html)
  which is [in brief] to use .Renviron, as was the consensus [ish] in the replies 
  to her thread [here](https://mobile.twitter.com/JennyBryan/status/668908727852896256)
  (2015, and apparently still in 2017)
  - Jenny's piece was recommended in [this tutorial](http://thingsinflow.dk/en/2015/06/03/handling-oauth-secrets-securely-with-rstudio-on-your-mac/),
    _"Handling OAuth secrets securely with RStudio on your Mac"_