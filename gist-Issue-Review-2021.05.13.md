# Agenda and Notes

* **Attending:** [Rebecca Younes](https://github.com/rjyounes), [Boris Pelakh](https://github.com/sa-bpelakh), [Michael Uschold](https://github.com/uschold), [Mark Wallace](https://github.com/marksem), [Dalia Dahleh](https://github.com/daliadahleh), [Jamie Gulden](https://github.com/Jamie-SA), [Peter Winstanley](https://github.com/pwin), [Meika Ungricht](https://github.com/ungricht)

* **Review action items from previous meeting**

  * _Deferred_ [Peter](https://github.com/pwin) to create issue or add to next meeting's discussion points on developing a gist design pattern primer?
  * [Boris](https://github.com/sa-bpelakh) will send naming spreadsheet to Rebecca. **DONE**
  * _Deferred_ [Dan](https://github.com/DanCarey404) will schedule a meeting to get Ted Hills involved in Geo discussion, potentially targeting v11.0.0.

* **Discussion topics**

  * Release 10.0.0 planning, including issue [#451: Simplify Magnitude and Unit of Measure](https://github.com/semanticarts/gist/issues/451). Can we do a 10.0.0 release without it?
    * Could pull units and measures out into a separate module first, then look into the restructuring later. 
      * Can we make a clean break? 
      * Would allow people to use QUDT with gist core.
      * Is this a major change? Only requires users to make an additional import.
      * Michael: doesn't make sense to do as a preliminary step, since after remodeling we might want to put It back into gist core.
    * Conclusion: go ahead with 10.0.0 as next release. Save units of measure and magnitudes for a subsequent release.
      * Postpone to end of June. Issues other than [#188](https://github.com/semanticarts/gist/issues/188) should be complete by end of May.

* **Review issues**

  * Phil Blackwood's issue [#451: Simplify Magnitude and Unit of Measure](https://github.com/semanticarts/gist/issues/451). [Michael](https://github.com/uschold) are we ready for this?
  * Issue [#463: Add predefined MimeType instances](https://github.com/semanticarts/gist/issues/463) 
  * [Open pull requests](https://github.com/semanticarts/gist/pulls)
  * [Issues slated for next release but unassigned](https://github.com/semanticarts/gist/issues?q=is%3Aissue+is%3Aopen+project%3Asemanticarts%2Fgist%2F19+no%3Aassignee)
  * [Issues that are in review and assigned for further investigation](https://github.com/semanticarts/gist/issues?q=is%3Aopen+label%3A%22status%3A+in+review%22+assignee%3A*)
  * [Issues that have been triaged but are still in group review (no assignee)](https://github.com/semanticarts/gist/issues?q=is%3Aopen+label%3A%22status%3A+in+review%22+no%3Aassignee+)
  * [Un-triaged issues in reverse chronological order](https://github.com/semanticarts/gist/issues?q=is%3Aissue+is%3Aopen+-label%3A%22status%3A+in+review%22+-label%3A%22status%3A+implementation+specified%22+-label%3A%22status%3A+deferred%22+-label%3A%22status%3A+deferred+for+major+release%22+sort%3Acreated-asc+)

# Pull Requests and Issues Discussed

## Pull Requests
None.
## Issues

* [Issue #473: Change filenames of gist visualizations in release package](https://github.com/semanticarts/gist/issues/473). Closed and morphed into a task for broader documentation changes (see New Action Items) for next release.
* [Issue #389:# Add annotation properties to indicate intended usage of properties](https://github.com/semanticarts/gist/issues/389). Duplicated in [#472](https://github.com/semanticarts/gist/issues/472). Will implement for next release.
* [Issue #463: Add predefined MimeType instances for the most common types](https://github.com/semanticarts/gist/issues/463). Will implement for next release.

# New Action Items
* [Boris Pelakh](https://github.com/sa-bpelakh) to create new issue for documentation and assign to himself, [Peter Winstanley](https://github.com/pwin), and [Michael Uschold](https://github.com/uschold). They will create some combination of Michael's spreadsheets and Peter's Kindle book.


# Next Meeting

Thursday, May 27, 2021 9:00am MT
