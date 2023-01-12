# General outline of agenda's:

- ## CTSM Software wins for the week
- ## FATES Update
- ## Short term issues/decisions
- ## Longer term issues/decisions
- ## Information gathering that's needed
- ## Brainstorming on new ideas
- ## Go through issues: next, high priority
- ## Go through upcoming tags

# Future events for the year:

- Jan 5th, 2023 -- First meeting of the new year
- Jan 12th, 2023 -- What needs to be done by the LMWG meeting? Winter Qtr
- Jan 26th, 2023 -- Last meeting of January
- Feb 9th, 2023 -- What do we need to adjust based on the LMWG meeting?
- Feb 23rd, 2023 -- Last meeting of February
- Mar 30th, 2023 -- Last meeting of March
- Apr 13th, 2023 -- Spring Qtr
- Apr 20th, 2023 -- SEA Conference cancelled
- Apr 27th, 2023 -- what did we learn from the SEA conference? Last meeting of April
- May 4th, 2023 -- Star Wars Day, More on SEA conference
- May 18th, 2023 -- What do we need ready for the CESM workshop?
- May 25th, 2023 -- Last meeting of May
- Jun 15th, 2023 -- cancelled, CESM Workshop
- Jun 22nd, 2023 -- What do we need to adjust based on the CESM workshop?
- Jun 29th, 2023 -- Last meeting of June
- Jul 13th, 2023 -- Summer Qtr
- Jul 27th, 2023 -- Last meeting of July
- Aug 31st, 2023 -- Last meeting of August
- Sep 28th, 2023 -- Last meeting of September
- Oct 5th, 2023 -- First meeting of FY2024
- Oct 12th, 2023 -- Fall Qtr
- Oct 26th, 2023 -- Last meeting of October
- Nov 23rd, 2023 -- Cancelled Thanksgiving
- Nov 20th, 2023 -- Last meeting of November
- Dec 14th, 2023 -- AGU
- Dec 21st, 2023 -- Last meeting of December
- Dec 28th, 2023 -- Cancelled Christmas
- Jan 4th, 2023 -- First meeting of the new year
- Jan 11th, 2023 -- What needs to be done by the LMWG meeting?

## 

# January 12th, 2023
## Agenda

- ## CTSM Software wins for the week
- Adrianna is back!
- Penelope is growing and on her way in the world. Future scientist or engineer?
- Teagan is officially part of ESCOMP and CTSM on github

- ## FATES Update
    - PR 971 needs testing in CTSM 
    - discussion for new dimension (LU-type and LU-type by PFT) and integration after E3SM5106
    - In progress: [971 (C starvation)](https://github.com/NGEET/fates/pull/971) (Jessie); units descriptions: [969 (bsap description)](https://github.com/NGEET/fates/issues/969); [968 (bleaf units](https://github.com/NGEET/fates/issues/968)), [E3SM#5106 (c-based harvest)](https://github.com/E3SM-Project/E3SM/pull/5106) (in testing ELM) up to date with [888 (c-based harvest)](https://github.com/NGEET/fates/pull/888)] deconflicted and up-to-date with API25; [769 (leaf memory)](https://github.com/NGEET/fates/pull/769): scientific testing ongoing; [964 (land-use-category history var)](https://github.com/NGEET/fates/issues/964) add new dimension for LU-type and LU-type by PFT (after E3SM5106)
    - Calibration: no update
    - PR prioritization: 
      - Add “refactor, reduce technical debt” to list for 1 [CTSM PR expectations](https://github.com/ESCOMP/CTSM/wiki/CTSM-PR-Expectations)
      - Discussion - bug fixes highlight biases, we should allow for this possibility
      - account for significant time from Ryan and Greg in testing CTSM-FATES for integration of PRs

- ## Short term issues/decisions
- [ ] Erik: I removed Negin from all her assigned issues, and made a bunch of them a "next" to figure out how to handle. I want to suggest that we need a dedicated person for WRF-CTSM work and as such should note that WRF-CTSM is stopped until there is funding for that person.
- [ ] Erik: Mariana's PR breaks the perl build-namelist to the point I think we need to dig up the idea of moving to python sooner than later.
- [ ] Erik: What would we like to have done before the LMWG meeting?
- [ ] Erik: Is run_neon.py --fates something hard to do?

### Longer term issues/decisions:
- [ ] Erik: In talking with Peter L. he thought we should have different columns for natural vegetation (primary and secondary forest, pasture, and grazeland). I think we should open up a discussion on this.
- [ ] Land use transitions with FATES, can we make some progress on theIs run technical side of passing information between the HLM and FATES?
- [ ] Erik: We've been talking about CESM grid aliases in CSEG because of mizuRoute. We plan to have mizuRoute grids spelled out for example: f09_f09_rHDMAlk_mg17. Is there still a need for tri-grids? And is there work where the atmosphere will run on a regular grid and CTSM on HRU's? We currently aren't testing tri-grids I think that's a problem.
- [ ] Erik: I'd like to establish some "norms" on how we plan on handling PR's (and issues as appropriate) so expectations for all are set. This would be things like when a new PR comes in, how soon we will assign someone to review it, how soon we will first schedule it, etc. There needs to be some flexibility, but also accountability and expectations on both our side and the author. One way to do this would be for me to come up with a straw man, and then bring in a few others for feedback. After we have a small group we bring it to this group and then to TSS and then CTSM science group.
- [ ] Erik: Things go from "that can be done anytime" to "needs to be done now" really quickly. One part of the problem is lack of transparency in priorities and sequencing of order (this thing needs to happen so X person can do Y which enables Z person to do ZZ). For our internal stuff maybe we can add a "Needed for:" attribute to issues and PR's, so we can start to track this. We have this for version milestones like CTSM5.2, maybe other things could use it.
- [ ] Erik: It's hard for us as individuals or groups to keep track of more than 3 things at once. I want to suggest a workflow where we each individually have three things we are working on. I'm not going to do anything with that other than for myself. But, as a group, for this meeting I'd like to have three goals we examine each work and work towards. The three goals I suggest right now are: CTSM3, CTSM5.2, and CTSM/FATES-v1. We should adjust to the three things that most of this group is working on. For each of these goals then we want to have a way to visualize how much progress we are making on that goal, with metrics to see progress and how far we have to go. Being able to see that we are making progress on a goal is motivating, adds interest, and feels good for all. I propose that we also highlight blockers and needs for the three goals.
- [ ] Erik: Suggestion for list for monthly meetings:
* Go through status on goals
* Go through project boards on each goal
* Go through high priority project board
* Go through high priority issues
* What do we need to accomplish next month?
* How did we do on this month?
* What are long term issues/priorities we need to bring up in TSS and/or CTSM-science?
- [ ] Erik: Suggestion for list of quarterly meetings:
* Go through all PR's and update status
* Go through issues that affect answers: label "bug impacts science"
* Long term priorities/issues that we need to bring up in TSS/CTSM-science?

# January 9th, 2023 - software standup

## Possible ways for outside SE to contribute to CTSM

Bill: There is an outside SE (a Google SE) who wants to volunteer some time helping with CESM, particularly if there are some refactoring / code cleanup tasks that he can help with.

Some ideas:
- Probably start with simple bfb stuff
- Documentation: could find some area of the documentation that isn't well fleshed out; he could learn how to do the given thing then document it for others
- Bigger project: Convert Peter's tool from C to Python
- Bigger project: Refactoring photosynthesis

# January 5th, 2023
## Agenda

- ## CTSM Software wins for the week
- Hope everyone had a wonderful holiday break.
- I thought the meeting on meetings with Beatrice was helpful

- ## FATES Update

- ## Short term issues/decisions
- ## Longer term issues/decisions
- [x] Erik: I think we should have some project meetings for longer term priorities on a monthly and quarterly basis. We might invite more people to these meetings.
- ## Information gathering that's needed
- ## Brainstorming on new ideas
- ## Go through issues: next, high priority
- ## Go through upcoming tags

## Recommendations from meeting with Beatrice

Some big recommendations
- Try to keep this meeting to an hour
- Try to move prioritization to either the monthly TSS meetings or a separate monthly-ish meeting with more people present, so that more people have a voice in this.

