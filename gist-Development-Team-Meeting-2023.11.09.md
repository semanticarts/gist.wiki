


## Agenda and Notes   
    

*  **Review action items from previous meetings**    
    * Michael to review issues on 12.1.0 project board and add fast-track tags and move to to-do column where appropriate. Anyone can assign themselves to one of these issues and submit a PR.
    
*  **Discussion topics**    
    * Next release 

    
*  **Working group status updates**    
   * **Units and magnitudes:**  (Michael, Phil, Jamie, Dave)  
     * Boris and Michael spent a lot of time discussing this. Mostly in line with Rebecca's comments.
	 * Jamie: doesn't like this process. Not the way sub-groups should work. 
	 *	JT: Dave says we will roll out Phil's proposal internally. 
	 * Rebecca: What does this mean?
	 * Jamie: Phil has updated an instance of the Spark database and implemented his proposal there in order to test how it works. Third option proposed at OKE: Boris mentioned including the unit of measure in the datatype.
	 * Boris: Makes triples more compact but doesn't work well for magnitude comparisons.
	 * Rebecca: Keep magnitude object as numeric value + uom. Then have a higher level value that adds in the aspect.
	 * Jamie: Initially thought this, but now not sure. To what degree is an object numeric value + uom resusable? Depends on context.
	 * Boris: Agree, depends on use case. But likes numeric value + uom as an independent object for reusability, then aspect at a higher level of composition. (Agrees with Michael and Rebecca.)
	 * Jamie: This is a small issue. The bigger difference is whether units are classes are not. 
	 * Rebecca: UnitGroup vs StandardUnit - functionally the same. 

* **Issues and PRs to review**  

  * [Issue #900: Add to `gistMediaTypes`](https://github.com/semanticarts/gist/issues/900)
  * [Issue #771: Date predicates that are neither start nor end](https://github.com/semanticarts/gist/issues/771)  
  * IoT issues: [#729: Create separate IOT ontology](https://github.com/semanticarts/gist/issues/729) and [#462: Remove sensor-related terms](https://github.com/semanticarts/gist/issues/462)
  * [#Issue 385: Drop `gist:Artifact`](https://github.com/semanticarts/gist/issues/385)


## Pull Requests Reviewed   
None.

## Issues Reviewed   
  * [Issue #900: Add to `gistMediaTypes`](https://github.com/semanticarts/gist/issues/900)
  * [Issue #771: Date predicates that are neither start nor end](https://github.com/semanticarts/gist/issues/771)  
  * [Issue #904: Put ontologies in an ontologies folder]((https://github.com/semanticarts/gist/issues/904)  
  * [Issue #898: Remove default prefix](https://github.com/semanticarts/gist/issues/898)

## New Action Items   
None.
 
## Next Meeting   
    

**Thursday, December 14, 2023, 9:00am MT**    
    
