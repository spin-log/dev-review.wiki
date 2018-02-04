TODO:
- finish sections off marked TODO
  - explain why it's important to structure `dev-propose` by date rather than just having a wiki of all ideas
  - explain how dev-log arose from physical log book, and what the plan is for that log book now
    - consider moving this sort of documentation to project documentation rather than [just] this month's review
- forgot to mention `web-log`, `lus-log` etc.! go through all logs to ensure all have been covered
- note where you expect more logs to come
  - upload all of January's `epi-log` notes! then mention them [with a link] here
- note that though there's time involved on admin, there's also time regained from being able to address your own memory of what you were reading with specificity, as well as that due to the gain of focus when getting rid of open tabs
  - note that there is potential to take this too far, i.e. to incentivise opening "too many" tabs since they're now easily stowable
  - as a corollary, note that it's harmful to not revisit, and state a clear plan for how next month I will prioritise doing so [OPEN QUESTION]
- on this note, look at the downsides of the behaviours adopted this month
  - not to be negative, but to treat this like a self-performance review
  - e.g. do all these logs allow oneself to avoid work
    - perhaps possible, but only insofar as prior habits might, and it's not been the case this month - keeping a diary blocking out time [even though not always successful in noting all time usage] helps
      - note that I tried apps (including the A.I. one, which I just saw again today on ProductHunt) and realised the key is actually to not be using a mobile to be doing the logging at all, since it's a low information bandwidth channel [cf. a computer keyboard, full size screen, etc.]
- try and find some logic behind `qu`/`spin` namings (sure it's not totally arbitrary, just forgotten the reasoning)
- note how the forcible denial of attention to Twitter/Facebook feeds as the 'end' (liking/sharing a link) and replacing the mental representation of the resource as residing in something you own(/control/can formulate as you wish) achieves a psychological devaluation (probably the notion of this at some serotonin 'hook' level is too simplistic, but is a fair 1st approximation) as well as a loss of regard paid (i.e. a loss of the obligate tie) to whether the _consumption_ of said resource is accurately reflected in social network signalling. That is to say it's not seen as a duty to like/retweet something to mark it as valuable for others/yourself at a later date since you've already recorded it. This is quite a relief of effort and mental calculation, especially when it's seen as poor etiquette to share something you've not read entirely. Logging things as 'to-read" refigures this process towards something more aligned with personal development and deprioritises the objective of "consisting in" or "comprising" one's profile (a word which purports at self-representation, but out of step with this practical usage of social media).
- don't call it a day after writing some prose, get some data
  - make a section analysing which sites appeared in logs, what their content was, etc.
- actually, perhaps split the review process into 3: diarised, log analysis, and resolve
- [this](https://www.epicpeople.org/theory-in-design-research/) is very good on personal workflows
- make a site for this to live in! antichronological, obviously

# I ⠶ diarise

## New browser, new me

After a long time trying to work within and according to the Google way of life, I've given up. This change precipitated a virtuous cycle of reordering the way I use my computer. What follows is an account of the changes, not as advice so much as to document this process to myself, as part of my own growth as a developer, and to highlight specific aspects which I began paying attention to within January 2018.

- **Prologue: so long Chromebook.** My Chromebook battery stopped holding its charge, then the flimsy, cheapo plastic they used to make the casing cracked open, random pieces fell out of the gap, then the charger broke, then after I bought another the charge pin wouldn't connect and I just wrote it off.

  You get what you pay for I guess - it had a good run for a time. If I could go back, I'd buy [this cute little number instead](https://www.amazon.co.uk/GPD-Pocket-Aluminum-Windows-x7-Z8750/dp/B0721SKXQJ/)) and stick Linux on it.

- **No more Chrome dev.** Developing for Chrome was fun, but I'm no longer willing to do so now I'm no longer using the browser.

- **Chromix.** One pretty unique extension (made by someone else) I used was [Chromix](https://github.com/smblott-github/chromix/), however it didn't help me automate Chrome on Linux as I'd hoped (I recently rediscovered [this issue](https://github.com/smblott-github/chromix/issues/9) I'd left on the project)

- **No more tab hell.** I'd heard from multiple people to use _OneTab_ - this is just avoiding the problem, and in practice I never revisited dead tabs (silly) and in a general state of disorder.

- **CPU gobbling began to feel like the condoned conditions of play.** I had the sense that researchers in big labs had powerful desktops, so the people making this technology were fundamentally out of touch with the experience on a laptop like mine. Maybe I'm wrong, but I was beyond frustrated with the whole 'Chrome vicious-entropy-spiral-CPU-hog' way of life, and did see a Google employee once tweet about having Chrome taking up several GB of RAM so just assumed we were all going through the same thing. Unhealthy!

- **Chrome alternatives.** I used the [primitive, to say the least] terminal-based browser `elinks` in ~2016 here and there under the impression that it was 'more focused', but it's infeasible for browsing modern day sites. On a similar note, the Min browser is now unmaintained [and as such I wouldn't particularly trust it to be safe to use].

  In late 2017 I (like many others) switched to Firefox when they brought out Firefox Quantum, and I no longer see myself going back (other than for some Chrome apps I can't get any other way, and once I'm finished using them I make sure to run `killall chrome && killall chrome && killall chrome` [until all the processes disappear]. At times it's been the `google-chrome` process too, I'm not sure why the difference.

  It's been unsettling to see recently, when my system load begins to creep up, I'll receive notifications that my Chrome extensions crash (when I have zero windows open), hence the need to kill the processes.

- **New order.** The opposite of 'endlessly proliferating tabs' isn't 'endlessly shovelling tabs into unmarked boxes', just as in an ideal world we wouldn't fight [cancerous growth](https://en.wikipedia.org/wiki/Carcinogenesis) with wholesale growth blockers, but [stratify](https://en.wikipedia.org/wiki/Stratified_medicine) patients and target precise phenotypes.

  Tab proliferation is a kind of behavioural disorder, which shouldn't be countered by avoiding addressing the root cause: insufficient focus, insufficiently aggressive [monoideism](https://en.wiktionary.org/wiki/monoideism) (call it what you like, but I like this term as it was coined to indicate a nonstandard mental state by an early practitioner of hypnotism).

- **Anti-catastrophe.** 'Catastrophes' are not just browser crashes, but following a train of thought so far that you move too far from something you want to read, 'declare tab bankruptcy' under system load, at which point the time spent on that tab was to very little effect, if not entirely a waste of your time. This is not a trivial point: there is a very real danger of establishing habits of _low quality time_, which stymies growth, and stops us from achieving goals.

  When Chrome reaches the point of overload, it locks up my operating system GUI (Cinnamon) and I would lose not work, but the workspace (i.e. the simultaneous set of terminal/browser/application windows open in specific directories, with specific files being edited, and so on). When this happens repeatedly, not only do projects become littered with [swap files](https://vi.stackexchange.com/a/179), but the _workspace_ disappears, and [unless you were to somehow automate your windowing system] it's irretrievable. A workspace in this context is analogous to a mental state at the point in time. The corollary of losing a workspace is ensuring you either come back to it in confusion of where you were up to, or forget to come back to it altogether.

  Only through:

  1. taking seriously the harmful effect of 'catastrophe' (conversely, valuing the integrity of your _workspace_)
  2. breaking the cycle, coming up with rules and heuristics on how to manage your activity differently
  3. thinking deeply about the assumptions you're making and behaviours you're condoning/foreclosing on (in using both a computer, the web, the time of those you interact with, etc.)
  4. refusing to accept that the state of affairs as they are is a necessary evil, "because everyone does it"
  5. addressing the mundane activity of browser use as actually of primary importance, not a minor concern (i.e. not explaining it away as "inherent in doing complex work")
  6. identifying that the root of the problem is behavioural, and as such the mentality can be changed
  7. identifying that 'multitasking' in this way comes down to assenting to a backlog, when the amount of activity surpasses what's possible, and as such it's crucial to clarify more singular notions of activity (e.g. with use of diary blocks)
  8. devotional commitment to packaging up the results of your computer activity (both online and offline) such that greater complexity, depth, and breadth of work is possible
  9. regularly stepping back from what's going on and simplifying/packaging away etc. when things are overcomplex

  can you use browsers [more broadly, computers] with any hope of not letting quotidian processes spiral into catastrophic ends. The above points omit the main technique I found works to counter this 'expansionist' tendency, which is use of logs

## logs: so many logs

### `spin`⠶`log`

In the general projects I use as a sort of memory palace (some parts of which have proven more robust over time than others), I have a couple of main projects - "[spin.systems](http://spin.systems/)" (abbrev. `spin`) and "queck" (abbrev. `qu`). _spin.systems_ came about towards the end of my time at university, as I was reading into optics, graphics, and physics alongside some advanced mathematical topics in algebra and machine learning, and the overwhelming amount of information seemed to call for a creative approach to organisation. _queck_ started off as a planned concept for a writing application, and turned into a broader project of reconsidering organisation/conceptual compartmentalisation. They're each quite conceptually dense, but they've provided a satisfying constancy over the last couple of years, and I see them as ultimately far more sustainable, nourishing, and enabling than my previous workflow equivalents in spreadsheets and proprietary, unnecessarily self-limiting notemaking environments.

`log` is a subproject of _spin.systems_ with a couple of meanings, though here the focus is simply that it is 'responsible for' all logs under `spin` [and queck, with which `spin` 'interacts with']. [See [dev-propose](https://github.com/spin-log/dev-propose/wiki/develop-spin%E2%A0%B6fan) for details of other aspects of `log`]

The log I've been using longest (since mid-/late-2017, itself an evolution of a prior notebook I had which became very disorganised but nevertheless a very fertile host of ideas) is a physical notepad of 'epigrammatic discourse' (for want of a better phrase). When a unique thought or novel way of thinking hits me, I write it down (the title usually serving as a sort of 'epigram'), then develop this thought out a bit longer (but for no longer than is concise where I can help it) giving a very satisfying form of extended writing, and overall increasing my confidence to draw out, express, and build upon the unique thoughts I have (and conversely, to deprioritise received/petty/jejune ideas).

### `qu`⠶`reed`⠶`log`

In the shorthand I use for my projects (some of which is more robust than others), I have a subproject of `queck` (which started off as a writing application and turned into a broader project of reconsidering organisation/conceptual compartmentalisation) called `reed` ([after Pascal](https://github.com/lmmx/reedme#the-human-being-is-only-a-reed)).

A year and a half after that first glimmer of an idea, I'm now categorising away my readings in various forms according to need, one of which is in making logs (some on paper, some in GitHub wikis, some at the time of reading, some in retrospect).

On January 1st (or a few days afterwards if I remember correctly, filling in retrospectively) I began logging every single bioscience paper I wanted to read, keeping them in a checklist with the first author's surname, year of publication, a short all-lower case title, and a DOI link.

What followed came as something of a revelation, though I already knew it - "it's just not possible to read all the papers I want to". Or not quite. More accurately, it's infeasible to read all the papers I want to under my current workflow, which doesn't make any attempt to automate collection of the metadata around readings, and just kind of hopes that anything I don't immediately read will resurface in some way.

It's a very frustrating experience to play this game of seeking out salient papers, the ones you feel are noteworthy, and then not get around to reading [anywhere near] the majority of them. I've had periods of time, as a student, when I automated aspects of this - Google since rudely deprecated the API I was querying to get this metadata from Google Scholar from a URL (I don't think it was meant to be open anyway) and scientists are too busy on their research to be doing the dirty work of web metadata munging. I'd politely suggest that one of the richest companies in the world should really not be sitting on this when it could do exponentially more good as open data, but this thinking isn't quite in vogue.

I'm not polemically anti-Google here for the sake of it, nor out of allegiance to the vague anti-Big Tech wave that's passing over the world, though perhaps if they showed more grace in situations like this - 'giving back to the community' in terms of open indexes - they wouldn't have such an image problem. The headline _"Google Gives Research Community Trove Of Scholarly Data"_ would surely change not just their fortunes, but that of entire nation states... alas.

While I try to avoid dogmatism, I made a concerted disavowal of Google [circa 2015-16], to push myself [and those I interact with] to move towards a state of affairs in which we take up greater autonomy, make our own indexes of the world, not just follow the path of least resistance as 'users'. As I wrote last year, echoing the words of a friend

> “My plans for myself are greater than any the state can dream up” — and I'd extend to extant tech companies' ego complexes.

Dropping the Chrome browser feels like just another step along this path.

### `dev` ⠶ {`log`, `pro`, `rev`}

#### dev-log (`spin`⠶`log`⠶`dev`)

- TODO

#### dev-propose (`spin`⠶`log`⠶`dev`⠶`pro`)

- TODO

#### dev-review (`spin`⠶`log`⠶`dev`⠶`rev`)

I consider making logs in this way as probably inspired by the ideas of the 'quantified self' movement, and while I'd like to get to a point where automation/alerts systems could interface with them, they're pretty revolutionary on their own, i.e. as 'just physical aids', or 'just lists on a website', 'just wikis', etc. Obviously, adding a programmatic element to the process would just mean it takes less of my day to do admin work on, and that's certainly something to work towards. However, the main goal is to improve my way of thinking and processing - 'meta-heuristics' or what have you.

To this end, I'm writing a monthly review of what I've learnt as a developer each month. Sometimes, like now, the most important thing will just be in organisational/logistical aspects, though in future I'm sure there'll be entries about code. I feel any more frequently than monthly would only lead to arbitrary, rote updates, and would become a resented duty in times of slow progress. On a monthly basis at the minimum all that's needed is to note any changes to the same time last month.

## over-ear headphones

I bought over-ear headphones for the first time mid-January, and feel like they've brought a change to my life I didn't know I needed. This might not sound related to development, but it's pretty common for developers to wear over-ear headphones, and I almost feel like I missed a memo.

I've had bluetooth headphones for years now, but after breaking a few consecutive pairs of LG HBS-730 I got annoyed repeatedly paying so much, and just used the ones that came with my phone (broke), then the ones from a previous phone (broke), then cheap corner shop headphones (broke, broke, broke - within weeks, sometimes days). For a few months I just stopped wearing headphones and listening to music/Pocket TTS reader articles quite so intensely.

...now that I have headphones again, I went running for the first time in a while, which as everyone knows is good for thinking.

More than anything though, my concentration is at 100% when I put them on. I'm unsure if it's the simple blocking off of ambient noise or some psychological effect I'll only figure out over time, but the effect has been strong, unexpected, and lasting. As soon as I clocked it had happened I put two and two together and made a 300+ hour techno playlist (which both sounds better in these headphones and is a total productivity cliché).

---

## ƒin

A pretty great month in terms of my organisation and general sense of growth trajectory overall, it really does feel like I'm compounding virtuous cycles one after another. I haven't written about studies and programming in this review, but the logistic side of things was the most pertinent development. Next month I'm hoping to really power forward with this new infrastructure, get some sites up (I've started with `noto`⠶`fr`), and so much more.

🙂 

# II ⠶ log analysis

## `reed` ⠶ `log`

Going through `reed`⠶`web` (a collection of web links), I realised there should be a few more categories added, and subsequently split the list into `src` (source code I wanted to read), `doc` (documentation I was in the process of reading or marked to read), `pol` (geopolitically related links, under the purview of the `poll` project but not warranting a full entry in `poll`⠶[`pen`](https://github.com/qu-poll/pen/wiki/)), `edu` (educational material, from full courses to guides/walkthroughs/tutorials on specific tasks/aspects of ML research/practice)

- TODO: finish section

## `epi-log`

- I've found myself saying "step change is possible" a lot

# III ⠶ resolve

- new objective function is to maximise time spent in flow state (flow is a good theme to concentrate on in `epi-log`)
- second new objective function is to maximise revisitation of what wasn't read last month
  - perhaps also do something with this: what can you do to narrate this process of visitation (obviously not seeking the very misguided attempts to 'blog everything')
- working through as much maths as possible
- work through more data science tutorials
- revive naïve oculus and AUTOMATE !
- organise `poll` regulatory reports and read, also finish 4IR book
- first draft of DDS (see `foci`)
- first draft of [queck feeds](https://github.com/spin-log/dev-propose/wiki/queck-feeds) (for alerts on DDS)
- prepare LG submission
- work in EC2/PaperSpace/Colab
- GUI dev (I've done it in Java so Python won't actually be so hard)