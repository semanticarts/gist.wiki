# Agenda and Notes

* **Attending:** [Rebecca Younes](https://github.com/rjyounes), [Boris Pelakh](https://github.com/sa-bpelakh), [Dalia Dahleh](https://github.com/daliadahleh), [Dan Carey](https://github.com/DanCarey404), [Dave McComb](https://github.com/mkumba), [Michael Uschold](https://github.com/uschold), [Peter Winstanley](https://github.com/pwin)


* **Review action items from previous meeting**
  * Boris will update and create a shared version of spreadsheet attached to [#188](https://github.com/semanticarts/gist/issues/188). Then everyone can review/amend, issues to be resolved at next meeting.
	  * Postponing this discussion, since 10.0.0 is now postponed till May.
      * Note: The implementation has already been specified in #188. It was waiting for implementation until the next major release, which will now be 10.0.0. Rebecca has been assigned to the implementation. What is the remaining issue?

* **Discussion topics**

  * [Issue #424: ComplexRelationship class](https://github.com/semanticarts/gist/issues/424)
	  * Dan agrees that this is a design pattern rather than a class. He has a stack of design patterns that this can be included in. He proposes closing the issue. Michael agrees.
	  * Boris: why was this proposed at all, rather than using `rdf:Statement`?
		  * Dan: Dan, Michael, and MarkW conceived of the idea. Was never supposed to be instantiated directly. 
		  * Rebecca: Semantically weird to put times and other properties on `rdf:Statement`.
		  * Peter: Helpful to have a primer on design patterns. 
  * Schedule review of issue [#451: Simplify Magnitude and Unit of Measure](https://github.com/semanticarts/gist/issues/451). 
	  * Dave: we should resolve this before we push 10.0.0
	  * Upshot of proposal: remove original version of units of measure and only use coherent units
	  * Dan: without addressing merits of proposal itself, I recall that one client commented that it was too bulky. Would be a plus to shrink it down.
	  * Michael: we have a lot of unit definitions in a client ontology, would like to figure out what to do with them. 
	  * Rebecca: we should schedule a discussion with Phil
	  * Dan: we should also schedule a discussion with Ted on his geo proposal?
	  * Is the geo proposal a major change?
	  * Dan and Ted will refine the deck and send to team
	  * DECISION: Push 10.0.0 out to end of May. Next release will be 9.7.0 at end of April.
  * Bring up [consistent class/property local names](https://github.com/semanticarts/gist/issues/188) at the next gist council. [Dan](https://github.com/DanCarey404) will look up previous discussions to include.
    * Note: The implementation has already been specified in [#188](https://github.com/semanticarts/gist/issues/188). It was waiting for implementation until the next major release, which will now be 10.0.0. Rebecca has been assigned to the implementation. What is the remaining issue?
    * Deferring this discussion since not relevant to next release
   * Development of a primer for design patterns - discussion for next meeting.
	   * Rebecca: do we want to publish our design patterns? - this is our secret sauce.
	   * Peter: this just means we don't publish the primer, but use it as an internal document.
	


* **Review issues**
  * [Issue #112: Ordered and Ordinal Collections](https://github.com/semanticarts/gist/issues/112)
  * [Open pull requests](https://github.com/semanticarts/gist/pulls)
  * [Issues with implementation specified but unassigned](https://github.com/semanticarts/gist/issues?q=is%3Aissue+is%3Aopen+label%3A%22status%3A+implementation+specified%22+no%3Aassignee)
  * [Issues that are in review and assigned for further investigation](https://github.com/semanticarts/gist/issues?q=is%3Aopen+label%3A%22status%3A+in+review%22+assignee%3A*)
  * [Issues that have been triaged but still in group review (no assignee)](https://github.com/semanticarts/gist/issues?q=is%3Aopen+label%3A%22status%3A+in+review%22+no%3Aassignee+)
  * [Un-triaged issues in reverse chronological order](https://github.com/semanticarts/gist/issues?q=is%3Aissue+is%3Aopen+-label%3A%22status%3A+in+review%22+-label%3A%22status%3A+implementation+specified%22+-label%3A%22status%3A+deferred%22+-label%3A%22status%3A+deferred+for+major+release%22+sort%3Acreated-asc+)

# Pull Requests and Issues Discussed

## Pull Requests
None discussed.
## Issues
* [Issue #112: Ordered and Ordinal Collections](https://github.com/semanticarts/gist/issues/112). Major change - will implement for 10.0.0.
* [Issue #424: ComplexRelationship class](https://github.com/semanticarts/gist/issues/424). Consensus is to close and make a design pattern rather than a class.

# New Action Items
* [Rebecca](https://github.com/rjyounes) Schedule discussion of issue [#451: Simplify Magnitude and Unit of Measure](https://github.com/semanticarts/gist/issues/451) with Phil Blackwood.
* [Michael](https://github.com/uschold) to create issue for adding additional units to gist or elsewhere in the repository?
* [Peter](https://github.com/pwin) to create issue or add to next meeting's discussion points on developing a gist design pattern primer?

# Next Meeting
Thursday, April 22, 2021 9:00am MT 