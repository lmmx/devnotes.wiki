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
  - Give it a description (mine is `Pick a peck of Pocket` :hot_pepper:)
  - Give it permissions (mine is just having `Retrieve` - I don't want to accidentally lose my Pocket info!)
  - Pick its platform/s (mine is just using `Desktop (other)` - I'll use R from RStudio)
  - <strike>Thoughtlessly</strike> After much deliberation, accept the [ToS](https://getpocket.com/developer/docs/tos)
    - they say don't _modify, translate, reverse engineer, decompile, disassemble, or create any derivative works based on the Pocket API or the Pocket API Specifications_, be nice and legal and don't spy on anyone etc.
    - also you can't use the names "Pocket" or "Read It Later"(!)
    - I'm just going to use it to get at my own data, but you do you

- To handle 'secrets' (confidential credentials for the API authorisation process) 
  <strike>I will</strike>you may want to follow the guidance of Jenny Bryan
  [here](http://happygitwithr.com/api-tokens.html) which is [in brief] to use
  `.Renviron`, loading credentials from outside your code repo, for maximum reassurance
  of not accidentally committing code to the cloud or GitHub etc., as was the consensus [ish] in the replies 
  to her thread [here](https://mobile.twitter.com/JennyBryan/status/668908727852896256)
  (2015, and apparently still in 2017)
  - Jenny's piece was recommended in
    [this tutorial](http://thingsinflow.dk/en/2015/06/03/handling-oauth-secrets-securely-with-rstudio-on-your-mac/),
    _"Handling OAuth secrets securely with RStudio on your Mac"_, however I don't want to follow the guidance there
    either (using 1Password)
  - Jenny's advice will apply across _all_ R sessions, and I don't need that.
  - instead I will store it in the code repo, but ensuring it is specified as private in the `.gitignore`