## 1 liner

To get my reading history from Pocket, I'm going to use [`pocketr`](https://github.com/filipstachura/pocketr) kindly shared by [Filip Stachura](https://twitter.com/FilipStachura) :slightly_smiling_face:

- (not on CRAN, doesn't seem to be the full workflow necessary, presumably omitted from the git repo for privacy reasons)
  - also note [this code](https://github.com/filipstachura/pocket_analytics),
    a Shiny dashboard which appears to build on this to view time-based stats with plotly

## Why?

After I get this, I'm going to analyse what I've read to hunt down something I remember reading [vaguely] about Stephen Hawking (see [tweet](https://mobile.twitter.com/permutans/status/890325794173722627), 26th July 2017 :rocket::rocket::rocket:)

## Documenting the Pocket developer API:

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