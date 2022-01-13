Feel free to reorder items in the list. Put them in priority order rather than when entered.
We always need a good chunk of time for prioritization and looking at issues.
Anyone is free to add to the agenda. Anyone is free to reorder, in general we let items that came first go first.
Agenda items can also have a: brainstorm, make-decision, long-term planning, or make criteria for decision marker on them
Recommend we periodically add highlights or wins of the week.

Future meeting to talk about how to improve this meeting:

- [ ] Erik: Some thoughts on the purposes of this meeting:
- CTSM science leads are here to direct priorities of software efforts
- CTSM scientists are here to represent users of the system
- CTSM SE's are here partially to get priority direction from CTSM leads
- CTSM SE's are also here to get technical help on their work for the week (let's make sure this working for everyone and all SE's are getting the input/feedback they need)
- FATES SE's are critically important parts of the team both as CTSM/FATES users and CTSM/FATES SE. So we need your input to make sure the CTSM system works well from a FATES user and SE perspective.
We may want to have a guideline for discussion length that if something isn't resolved reasonably quickly that we setup a different meeting for it (because of the different needs of attendees)
By the way I think python SE development needs a community to collaborate on best practices.

# January 13, 2022

## Agenda:

- [x] Bill: Two testing issues with my recent tag:
  - `SMS_Ld5.f10_f10_mg37.ISSP370Clm50BgcCrop.cheyenne_gnu.clm-ciso_dec2050Start` had unexpected baseline failures in a bunch of fields when I first ran it. I reran it twice and it passed both times. Probably a system glitch, but FYI.
  - `ERS_Ly20_Mmpi-serial.1x1_numaIA.I2000Clm50BgcCropQianRs.cheyenne_intel.clm-cropMonthOutput` exceeded wallclock time (1:40:00) twice. I have increased the wallclock time to 4:00:00, but I consider that an unreasonable amount of time for a test. The third time through, it completed in a little over an hour. Not sure what to do here....
  - Update (2022-01-12) I brought this up in the software standup meeting. No need to revisit it here.
- [ ] Erik: FYI Note: Bill and I are going to be talking with Beatrice Meyer PhD about improving these meetings. I've been talking to her a bit about it, and talked to some of you individually about it as well. After we meet with Beatrice we'll likely talk to the group about what we learn. I have some notes above of some questions I put together in that regard, we'll refine it later. But, I'm still interested in hearing from anyone individually if you have any thoughts about the meeting.
- [ ] Erik: Feb/3rd and after is a GPU tutorial by CISL. Should we change our meeting time? Who should go to those classes from our group?
- [ ] Erik: More questions on command line interface standard. Add --silent? Should --debug just be logging or also a dry-run? Is it OK to bundle single letter arguments together? Also think we should eliminate abbreviations of arguments.

# January 6, 2022=00
## Agenda:

- [x] Erik/Adrianna/Negin: Talk about defaults for subset_data.
- [x] Dave/Mariana: High resolution urban streams and other stream data for ultra high-resolution grids
- [x] Erik: Bill or I should add a testmod and hillslope tests to the hillslope branch. Who should do this? It won't take long. Yifan did spot a restart issue in the branch. I told Sean how to do a simple restart test without this in place. But, we might as well start getting this in place on the branch since several people are using it.
- [x] Erik: We need to spinoff a 2022 version of these notes.
- [x] Erik: A CTSM win. Keith helped a user get reasonable results with CTSM on the forum. Good job Keith! https://bb.cgd.ucar.edu/cesm/threads/the-simulation-result-gpp-and-le-of-clm4-5-single-point-is-much-lower-than-the-observational-data.6941/#post-42865
- [x] Erik: FYI fire-emission changes are more complex than I originally thought, as it turns out it requires several component tags and a CESM tag to be coordinated.
- [x] Erik: One of the things I was going to put in with answer changes, only changes answers for diagnostic fields not normally output. So you can argue that it's a simple-bfb change. But, this makes me think that we should put into place at least one test that turns on all history fields.
    - Bill: see https://github.com/ESCOMP/CTSM/issues/29
- [x] Erik: Go over updated datasets project as well as upcoming tags.

## Options for subset data

We talked about using a "super" flag option and a few different ways that could work. We decided to go away from that as that will require more internal checking.

Negin has a wrapper script that creates the NEON site data, and as such the NEON standard case is taken care, since the wrapper script will choose the correct options for the NEON case.

Jackie brought the view for anything that is "non-standard" (beyond just subsetting the data) the user should make an intentional choice.

Negin points out it's nice to have defaults so that the user can at least run the script out of the gate. So to make it easier for novice users it's good to have defaults to make it easy to run.

## Hillslope branch

Erik will add a test-mod and tests for hillslope. And work with Sean about the restart issue.

## High resolution urban streams and other stream data for ultra high-resolution grids

Mariana: for EarthWorks, she had a problem with the performance of mapping the urban streams data when using 18000 processors: there is an overflowing of a buffer in creating route handles. So it would probably help to have a somewhat higher resolution; suggestion of a 25 km file.

The only thing the urban streams file does is specify something for air conditioning. There is actually the same value for all points within a given urban region. So in principle we could just have 33-ish values that we use the urban region to index into. It's done as a stream right now to allow it to be time varying. But it seems like we could have a stream that has no spatial dimension, but has one dimension of urban region and another of time.

For now, Keith will provide a 25 km dataset; suggestion of using 1/4 degree (same resolution as PFT data)

## More general high resolution issues

Dave raises the point that a lot of our input datasets aren't at high enough resolution to support high resolution runs.

Erik was able to create a 7.5 km surface dataset using our existing tools (though there was a problem with the 1km source grid).

But there's also the science problem of having higher resolution source input data.

## Turning on more (all) history fields in some (most) tests

In the short-term, we can have a couple of tests that turn on all diagnostic fields (see https://github.com/ESCOMP/CTSM/issues/29 ). Once that works, consider transitioning to having our `default` testmod turn on all diagnostic fields (still maintaining some tests that don't use that testmod and so use the out-of-the-box behavior).
