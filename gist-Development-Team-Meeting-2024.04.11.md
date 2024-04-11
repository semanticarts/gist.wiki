# gist Dev Team Meeting 2024-04-11

## Agenda and Notes   
    
* **Review action items from previous meeting**    
None.

*  **Discussion topics** 
	* Contents of release 13.0.0 - early May
		* Units and magnitudes
		* Addresses
		* Issues already completed
		* Issues now in To Do or In Progress
		* Subclass inferencing integrated into release - [PR #1052](https://github.com/semanticarts/gist/pull/1052)
		* Anything that moves into To Do today

	
*  **Working group status updates**    
    * **Units and Magnitudes** 
      * Phil has submitted PRs for all aspects of the model. 
      * An internal review of gistCore changes is scheduled for tomorrow. Will have subsequent reviews for other PRs (migration scripts, etc.).
      * What do we do about governance of the reference data? (separate repo) 
	      * Probably start with Phil, anyone else interested can join in

    * **Addresses and Locations** (Rebecca, Michael, Dan, Dylan, Peter)
      * Waiting for final documentation from Dan. (Rebecca volunteers to remind him.)
      
    * **Infrastructure** (Colton leading, Boris, Jamie)
      * No update.

* **Triage issues for 13.0.0**
  * [`13.0.0` project board](https://github.com/orgs/semanticarts/projects/27). Focus on issues related to the new units and measures model, and major changes currently in triage:
  * Unit and magnitude-related issues:
    * [Issue #1066: hasStandardUnit](https://github.com/semanticarts/gist/issues/1066)
    * [Issue #1067: Reference data for common units](https://github.com/semanticarts/gist/issues/1067)
  * Other major changes
    * [Issue #963: Remove domain from `numericValue`](https://github.com/semanticarts/gist/issues/963) - revisit
    * [Issue #1070 Change some inverses](https://github.com/semanticarts/gist/issues/1070) (could be major or minor depending on deletion vs deprecation)
   * Non-major changes
	   * [Issue #831: `HypotheticalEvent` or `EventSpecification`](https://github.com/semanticarts/gist/issues/831)
	   * [Issue #317: Proposed new subclass of `Event`: `Determination`](https://github.com/semanticarts/gist/issues/317)
	   * [Issue #528: `isOfferOf`](https://github.com/semanticarts/gist/issues/528)
	   * [Issue #374: Reference to `skos:Concept` in `gist:Category`](https://github.com/semanticarts/gist/issues/374)

	  
## Issues Discussed
   * [Issue #1066: hasStandardUnit](https://github.com/semanticarts/gist/issues/1066)
   * [Issue #1067: Reference data for common units](https://github.com/semanticarts/gist/issues/1067)
   * [Issue #963: Remove domain from `numericValue`](https://github.com/semanticarts/gist/issues/963)
   * [Issue #1070 Change some inverses](https://github.com/semanticarts/gist/issues/1070) 
   * [Issue #831: `HypotheticalEvent` or `EventSpecification`](https://github.com/semanticarts/gist/issues/831)
   * [Issue #317: Proposed new subclass of `Event`: `Determination`](https://github.com/semanticarts/gist/issues/317)

## Action Items
* Rebecca to nudge Dan to finalize documentation of new address model.
* Rebecca to move all issues still In Triage at the end of this meeting to the [`gist 13.1.0` project](https://github.com/orgs/semanticarts/projects/51).
    
## Next Meeting   
    
**Thursday, April 25, 2024, 9:00am MT**    
