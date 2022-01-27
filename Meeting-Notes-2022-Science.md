# 2022 CTSM science meeting notes
-----
# Jan 26
## Updates and Announcements
  - Wins & successes: 
    - Lots of FATES discussions following our last meeting that we'll continue today!
  - SE updates?
    - Negin and Adrianna are closing in on a workflow for creating single point cases... stay tuned!
  - LWMG [agenda](https://www.cesm.ucar.edu/events/wg-meetings/2022/files/2022-Agenda-Land-BGC.pdf), [moderators](https://docs.google.com/document/d/1Ffg8OK1M5b_UnmPgMQ7EVgt_8544nffBA3Rlx0zYcqY/edit?usp=sharing), etc.

## CTSM-FATES
_Let's remember what's ongoing in TSS_
  - Regional applications, Jackie
  - Point simulations with NEON, Adrianna 
  - Hillslope - FATES integration, Jackie, Sean, Adrianna?
  - Land use data sets for transient simulations, Peter.
  - FATES wannabes, Katya, Will & others

_New in 2022_
  - **Global FATES** 
    - Marysa ran CAM6-CLM5%FATES-SP case
    - Keith found FATES only 5% slower (* Abby noted caveat here)
      - _Do we need to better understand (or improve) cost estimates with different configurations?_
    - Dave ran a land only FATES SP and noComp cases
      - [ILAMB results](https://webext.cgd.ucar.edu/I2000/FATES_SP_4x5test/lnd/_build_FATESSP_FATESnocomp/)
      - Dave noted "this shows that we can run ILAMB on FATES, but nocomp run started from cold start and ran 3 years, so it isn't at all meaningful"
      - Ryan, Adrianna noted that FATES GPP is only for natural veg land units. 
      - Charlie noted there are additional complexes to consider re. FATES output to HLM.
      - _Are there other considerations for integrating results into ILAMB or Diagnostics?_
    - Keith ran a historical case without LULCC for CTSM5.1_SP vs. CTSM_FATES_SP
      - **Noted big difference in albedo**, among other changes...
      - [Diagnostics](https://webext.cgd.ucar.edu/I20TR/ctsm51fatessp_ctsm51d072_2deg_GSWP3V1_hist/lnd/ctsm51fatessp_ctsm51d072_2deg_GSWP3V1_hist.1995_2014-ctsm51sp_ctsm51d072_2deg_GSWP3V1_hist.1995_2014/setsIndex.html)
      - [ILAMB](https://webext.cgd.ucar.edu/I20TR/ctsm51fatessp_ctsm51d072_2deg_GSWP3V1_hist/lnd/_build_CTSM51FATESSP_CTSM51SP/)  

  - Next steps


# Jan 13
## Updates and Announcements
  - Welcome Zhonghua, Danielle
  - Wins & successes?
  - SE updates?

## Breakout rooms & discussion

## LMWG Jan 31-Feb 4
 - 50 talk requests, > 115 registered!  (2021 meeting = 35 talks in 3 days).
 - Are we offering the Slater Award (Dave)?
 - Suggestions for how to increase 2-way communication?
     - networking opportunities (coffee or lunch breaks), 
     - talk guidelines & 
     - discussions or breakout sessions
  - Volunteers for chairs, moderators
[Rosie (PM), Abby, Adrianna, Pete, Ryan, Jackie, Charlie, Polly, Negin]

## CLM / LWMG priorities
  - We've been talking about FATES and Hillslope being the future of CTSM for YEARS, but it's been slow going.  
  - **How do we accelerate the use of these tools & better support the community?**
    - Identify gaps, pinch points
    - Run global coupled SP case
    - Scientifically supported global SP compset
    - Workflow distinct for global, regional & point cases.
    - Analysis scripts needed with examples of how to get back big-leaf variables from FATES output.
    - Afraid, ask Rosie, or at least [see her notes](https://github.com/rosiealice/fates/wiki/Rosie's-developer-instructions)

