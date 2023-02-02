## Expectations for CTSM-CLM Pull Requests:
We don't expect that all contributors will be able to meet all of these requirements, but in general these are broad expectations for merging pull requests to the main development branch of the CTSM repository.  Developers need to document that their code modifications.

  1a. **Make measurable improvements to the model (correct biases, limitations)**
###### _or_
  1b. **Introduce new scientific capabilities to the code**
###### _or_
  1c. **Complete code refactoring, clean-up, bug fixes or performance improvement**
######
######

  2a. Not break other functional parts of the model (i.e., do no harm)
###### _or_
  2b. Only be used for for defined configurations or applications
######
3. Meets CTSM-CLM [coding guidelines and recommendations](https://github.com/ESCOMP/CTSM/wiki) 
4. Pass the CTSM [test suite](https://github.com/ESCOMP/CTSM/wiki/CTSM-Testing-and-PR-high-level-workflow) and add new tests for the code (in collaboration with CTSM SE team)
5. For PR's that introduce new science capabilities or improvements, include a publication (preferred), or presentations at LMWG workshop or CLM science meeting; &
6. Include updates to [documentation for the CTSM technote](https://github.com/ESCOMP/CTSM/wiki/Directions-for-editing-CLM-documentation-on-github-and-sphinx).

Decisions about the suitability of PRs to be integrated into the code will ultimately be made by the LMWG co-chairs, in consultation with the LMWG.  

#### *Contributors to new science PRs will be included as co-authors on overview / documentation papers of new CTSM model releases.*