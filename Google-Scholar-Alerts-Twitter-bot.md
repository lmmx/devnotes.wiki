Google Scholar lacks an API, but unlike PubMed **links directly to papers**. Often the stream of a Pubmed-sourced bot is filled with papers not deposited with direct links. *Occasionally* they will have a DOI, but Medline's indexing of these is inconsistent (the XML for articles themselves can be pretty inconsistent as I found out on [a previous excursion under Pubmed's bonnet](https://github.com/lmmx/watir-paper-scanner)).

Even when a paper is deposited with this identifier, the DOI minting process means it's not guaranteed that the link will work - I myself have felt, and have seen expressed by other scientists online the same frustration at having a line of enquiry rudely interrupted by technical issues.

Preprints are [coming into the fold of bioscience research](https://www.youtube.com/watch?v=G1ffCDBPiOA), with the pracitce of physics/mathematical sciences [creeping in through the common ground of quantitative biology]().

[![](https://pbs.twimg.com/media/Bd3Hj2GCIAABX-E.jpg)](http://arxiv.org/year/q-bio/13) <small>*[via](https://twitter.com/nextgenseek/status/422713358668668929) @nextgenseek*</small>

There are various dedicated sites/accounts monitoring particular subfields (e.g. [Haldane's sieve](haldanessieve.org)/@[haldanessieve](https://twitter.com/haldanessieve) for population/evolutionary genetics).

Google Scholar welcomes preprints from all fields, and in my own experience this leads to casual interdisciplinary reading: a facet of research which the [*BBSRC*, *MRC* and the *Society of Biology* feel is lacking amongst bioscientists](http://www.bbsrc.ac.uk/news/people-skills-training/2015/150204-n-report-vulnerable-research-skills-capabilities.aspx).

### Creating a feed of interest through Google Scholar

* Google Scholar Alerts can provide up to 20 results in an e-mail
* Gmail for instance (other e-mail providers are available!) has various accessible APIs - an [official package for Python 2.6-2.7](https://developers.google.com/api-client-library/python/apis/gmail/v1) and [`gmailr`](https://github.com/jimhester/gmailr) for R
* Twitter likewise has [`python-twitter`](https://github.com/bear/python-twitter) and [`twitteR`](https://github.com/geoffjentry/twitteR)

So, in theory you'd just need a Google Scholar Alert coming into a Gmail account, and either locally or on EC2 *etc.*:
* a Gmail checker (perhaps automated with a cron job like Lynn Root used for her [*IfMeetThenTweet*](https://github.com/econchick/IfMeetThenTweet/) IFTTT alternative)
* a quick parse through the message for paper titles and links
* send the list of new articles through to Twitter ([Buffer](https://bufferapp.com/guides)ing if so desired)