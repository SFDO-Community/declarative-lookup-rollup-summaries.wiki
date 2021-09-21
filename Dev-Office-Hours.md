Notes and actions from the fortnightly dev office hours call:

**(2) 30th SEPTEMBER**

**Agenda Items:**

* Architecture walk through

* Review of previous actions

* Discuss DoR, DoD

* Start to construct backlog


**(1) 16th SEPTEMBER**
**Attendees:** SK, DR, AF, P, RB, RD, AB

**Points discussed:**

* SK asked about the feasibility of code reformatting with regard to establishing standards for ongoing work, and if there were any objections to doing so, with regard to items such as potential confusion as to the identity of the original developer if that produces a large commit with SK’s name against it. There were no objections to this taking place in the immediate future.

* SK referred to the number of open issues and the process for triage, replication and therefore categorisation. AF highlighted the issue reporting template which is structured to guide users toward the community if further investigation is required, and this should continue. DR suggested that some members of the team from non-dev roles could be appointed as support managers to triage issues to ensure that only genuine bugs reach devs/the actual backlog. It was felt that there was no precedent for subscriber access in such projects, and doubts as to whether it would be a reasonable avenue to pursue.

* AB asked about the need for increased unit testing. AF described the current test landscape; whereas there are certainly tweaks that could be done to unit testing, the higher priority area is system & regression testing. DR described the regression org architecture used by NPSP. It was decided that a suite of Robot tests would be beneficial to the project. This would require some initial engineering setup, but the creation of scripts/sentences could be a team-wide activity.

* The description of the unit test architecture led to a question from SK about the possibility of providing migration of SObject-based DLRS config to custom metadata format. AF recommended that this be added to the backlog, and mentioned that others active in the open source ecosystem were also looking at this.

* DR suggested whether a Metecho introduction would be useful for the team, and it was felt that it would. SK also suggested addition of Metecho documentation.

* Other ideas raised in the same conversation were a meta deploy installer, and the additional functionality into the health checker, although nothing was formally suggested for the backlog at this moment.

* AB and SK asked about the process for currently open PRs, given that a number of the team are still getting to grips with the code base. AF took an action to have a pass through the PRs to provide direction and commentary for the team. There are some older PRs, and a number of them around multi currency adoption, of which it was felt some would need archiving. AF and DR agreed to clean up the repo with regard to these older PRs and appropriate archiving activities.

* AF suggested whether an architecture overview would be useful for the team, and it was felt that it would. It was decided that this would be done in the September 30th session, with a proposed structure of a ~20 minute walk through followed by Q&A.

* TD raised a question about organisation/prioritisation of the backlog, and how work would be allocated going forwards. It was discussed that this was not yet formalised, and that we would consult Jim Bartek for ideas and proposals.

**Actions:**

* SK to implement consistent code formatting in the repo and to provide tooling to ensure this standard is maintained

* AF to review open PRs to provide guidance and commentary for the team

* AF to prepare architecture walk through for the next session (September 30th)