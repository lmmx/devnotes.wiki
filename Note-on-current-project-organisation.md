Current project organisation (may be useful for others to see/compare to) is:

- `/gits/` contains git-versioned repositories
- Time-based projects (e.g "`msc`" for MSc year, "`benev`" for internship with _benevolent.ai_ _etc._) are stored under `~/`
- In the case of `~/benev/`, there are 2 types of sub-node: development (code) and notes (documentation in and around projects, which isn't the code itself).
  - the code is symlinked to a repo under `/gits/`, e.g. to `/gits/benev/projectnamegoeshere`
  - the notes folders are related to other repos I've made in the past, so under `~/benev/` there are:
    - `copermut` - service that spins up Wiki with various levels of interactivity, enrichment, connectivity etc. as Wiki projects tend towards with linked data automated services: see [permut.co](http://permut.co/)
    - `devnotes` - useful for just jotting down pure plaintext notes rather than worrying about going carefully into a notes repo such as this straight away - allowing maturation and ensuring proper confidentiality _etc._ in sharing technical details on the fly (guarding against accidental disclosures that would otherwise make open source style programming untenable or undesirable)
    - `spin` - see [spinneret](https://github.com/spin-systems/spinneret), [spin.systems](https://github.com/spin-systems/) in general [_ongoing_] and ideas around literature feed services as enrichment (_e.g._ [scholaRbots](http://biochemistri.es/scholaRbots) - at time of writing on hiatus due to technical breakdown)

### Why?

- nicer to look at ~/ than full `git` path down to project
- separation of structure and functional linkage - e.g. overly chaotic gitmodule / git submodule avoidance
  - [[as seen previously with Jekyll 3 pre-launch testing|Use-Jekyll-3-with-GitHub-Pages]]

## Why not?

- Doesn't work nicely with `tmux`: split into a new pane, will show `/gits` hidden path... workaround available
- If not careful [i.e. without systematic avoidance] splintering of versioned services [e.g. devnotes], falling behind master branch

---

## Further resources

- Talk by Mozilla Open Science team member (`TODO:annotate`)
  - [blog.abigailcabunoc.com/how-to-bring-open-source-to-a-closed-community](http://blog.abigailcabunoc.com/how-to-bring-open-source-to-a-closed-community)

---

## Space for improvement

- The movement aliases that go to things would be better done with the tool Samuel Lampa shared a while ago and I never got round to using (Go tool?)
  - see: [dotfiles ∷ `bashrc_movement`](https://github.com/lmmx/dotfiles/blob/master/bashrc/bashrc_movement)

---

- Note lowercase ensuring deterministic behaviours without `-i` for example with tools like `grep`