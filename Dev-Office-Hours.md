Notes and actions from the fortnightly dev office hours call:

**(3) 14th OCTOBER**
** Attendees:** SF, AF, SD, BF, P, AB

**Points discussed:**

* Outstanding PRs have been reviewed by AF, two are good to progress, but will need to be brought into the new format, conflicts resolved etc. before merge. Those items have been added to the project backlog.

* Definitions of Done and Ready were discussed, but it was felt that populating the backlog was more important for now. Once this is done, we can create a draft DoD detailing what the tooling already enforces and collaborate as a team upon that, and the DoR. Any DoR though might impact the existing issues log and invalidate them, so some leeway may need to be given where the issues already existed.

* The issues marked with Performance were reviewed, and selected items were brought formally into the dev project board.

**Actions:**

Team to pick up items and start working on them!

**(2) 30th SEPTEMBER**
** Attendees:** SF, DR, AF, RS, SC, P, AB

**Points discussed:**

* The outstanding PRs were discussed, as they need to be merged as a pre-requisite to any upcoming development work; either if a task is to be worked on from the dev project (so that it can be worked on with the standardised formatting) or if Winter 22 testing reveals an issue which needs fixing.

* Once the two PRs are merged, beta package generation will then be done for testing purposes.

* The dev backlog, or its absence at the moment, was discussed. There were questions as to how the items will flow from being on the issues board, perhaps with a dev team tag, to being in the dev project's Kanban board.

* A further query was asked about the strategy for the content/theme of a release is decided. It was fully understood that any Winter 22 errors would need a dedicated 2.15 release for fixes, but that the next release after that is earmarked currently to be for performance, and what had driven that decision, and if that should affect what the team prioritise off the backlog when it emerges.

* The discussion around performance led to a further query about how any potential performance improvements in the Performance release could be measured i.e. benchmarking and analysing current performance in order to be able to a) discover bottlenecks and b) be confident that subsequent changes have improved things.

* AF presented an architectural walk through of DLRS, covering the major UI features and how the various available options change the flow through the code, which was well received by all.

**Actions:**

* DR to facilitate the merging of the two outstanding PRs from SK - this is now done

* SK to create beta package for Winter 22 testing - this is now done

* AB to confirm with JB about the intended flow of items from the issues board to the dev team backlog, and then prioritisation with regard to release theme

* DR to investigate with CO'B about the feasibility/precedents for LDV orgs in these projects in order to aid performance testing

* AF to action the outstanding multicurrency PR so that the PR is closed but the branch is retained.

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