# Agenda and Notes

* **Attending:** [Boris Pelakh](https://github.com/sa-bpelakh), [Dalia Dahleh](https://github.com/daliadahleh), [Dan Carey](https://github.com/DanCarey404), [Jamie Gulden](https://github.com/Jamie-SA), [Michael Uschold](https://github.com/uschold), [Rebecca Younes](https://github.com/rjyounes) , [Steve Steward](https://github.com/stewardont)

* **Review action items from previous meeting**

  * [Boris Pelakh](https://github.com/sa-bpelakh) to create new issue for documentation and assign to himself, [Peter Winstanley](https://github.com/pwin), and [Michael Uschold](https://github.com/uschold). They will create some combination of Michael's spreadsheets and Peter's Kindle book. DONE.
  * _Deferred_ [Peter](https://github.com/pwin) to create issue or add to next meeting's discussion points on developing a gist design pattern primer?
  * _Deferred_ [Dan](https://github.com/DanCarey404) will schedule a meeting to get Ted Hills involved in Geo discussion, potentially targeting v11.0.0.

* **Discussion topics**

  * Are changes to or additions of annotation properties a patch or minor change? Relates to PR [#449: Domain and range includes](https://github.com/semanticarts/gist/pull/479), to which an answer is required before merging.
	  * Michael: Information about intended usage, so should be minor.
	  * Boris: Patch change only fixes things that are already there. Introducing new elements is always a minor change, regardless of the type of things added.
	  * Rebecca: I'm OK with this.
	  * Michael: Separate issue: Schema has these properties but they are `rdf:Property`. We could use the Schema properties if we agree to using `rdf:Property`. Should we use them?
	  * Rebecca: Use if annotation properties, not if they are non-annotations because OWL reasoning doesn't work on `rdf:Property` (is this correct)?
	  * Michael: Protege reasoners treat RDF properties as annotations. 
	  * Jamie: Schema is a mess so we don't want to import it.
	  * Rebecca: We don't have to import it. And we don't have to use all of it.
	  * Dan: But other people might then think we're endorsing Schema across the board.
	  * Conclusion: Define our own properties. Finalize and merge this PR.
	  * TO DO (Rebecca): Add to style guide: Don't use `rdf:Property` and `rdfs:Class` from other ontologies. 
  * Review existing branches to see if any can be deleted. A branch should be manually deleted when a PR is merged.
    * TO DO (Rebecca): There are two branches not associated with open PRs. Figure out whether they can be deleted.
  * Where are we with the magnitudes and units PR?
    * Michael has spent time reviewing it. Needs more time. Will review Dave's proposal to break into 5 independent issues. Will not include in 10.0.0.
  * Comfort level with merge conflicts - do people need a short tutorial?
    * No current need.

* **Review issues**

  * [Open pull requests](https://github.com/semanticarts/gist/pulls)
  * [Issues slated for next release but unassigned](https://github.com/semanticarts/gist/issues?q=is%3Aissue+is%3Aopen+project%3Asemanticarts%2Fgist%2F19+no%3Aassignee)
  * [Issues that are in review and assigned for further investigation](https://github.com/semanticarts/gist/issues?q=is%3Aopen+label%3A%22status%3A+in+review%22+assignee%3A*)
  * [Issues that have been triaged but are still in group review (no assignee)](https://github.com/semanticarts/gist/issues?q=is%3Aopen+label%3A%22status%3A+in+review%22+no%3Aassignee+)
  * [Un-triaged issues in reverse chronological order](https://github.com/semanticarts/gist/issues?q=is%3Aissue+is%3Aopen+-label%3A%22status%3A+in+review%22+-label%3A%22status%3A+implementation+specified%22+-label%3A%22status%3A+deferred%22+-label%3A%22status%3A+deferred+for+major+release%22+sort%3Acreated-asc+)


# Pull Requests Reviewed

* [#477: `MediaType` class and instances](https://github.com/semanticarts/gist/pull/477). To be included in forthcoming release 10.0.0.
* [#479: `domainIncludes` and `rangeIncludes annotations](https://github.com/semanticarts/gist/pull/479). To be included in forthcoming release 10.0.0.
* [#484: Definition of `basisFor`](https://github.com/semanticarts/gist/pull/484). Will be included in forthcoming release 10.0.0.


# Issues Reviewed

* [#485: Change and release management policy regarding deprecation vs deletion on major release](https://github.com/semanticarts/gist/issues/485).
* [#171:  Replace `decimalValue` with `numericValue`](https://github.com/semanticarts/gist/issues/171).

# New Action Items

* Add to style guide: Don't use `rdf:Property` and `rdfs:Class` from other ontologies. (Rebecca) DONE: added as issue [#487[(https://github.com/semanticarts/gist/issues/487).
* There are two branches not associated with open PRs. Figure out whether they can be deleted. (Rebecca)

# Next Meeting

Thursday, June 10, 2021 9:00am MT