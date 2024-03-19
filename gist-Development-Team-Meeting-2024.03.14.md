

## Agenda and Notes   
    
* **Review action items from previous meeting**    
  * Rebecca: add issues to [gist `13.0.0` project](https://github.com/orgs/semanticarts/projects/27) and assign to Phil. DONE

*  **Discussion topics** 
	* Released `12.1.0` on Feb 28
	* Next gist release will be `13.0.0`. To include:
		* New units and magnitudes model
			* GitHub issues have been added and Phil is implementing.
		* New address model (see below)
		* Other major changes in triage (see below) as time permits
		* Target date - end of April
		* Release manager volunteer - Dylan, with Peter and Katie as backup
	* New working group for infrastructure tasks? Volunteers? See [project board](https://github.com/orgs/semanticarts/projects/35). Tentative:
		* Colton (lead)
		* Boris?
		* Jamie (provide guidance, may not do any implementation)
	
	
*  **Working group status updates**    

    * **Addresses and Locations** (Rebecca, Michael, Dan, Dylan, Peter)
      * Working group has come to consensus on a model.
      * Dan sent out a draft documentation to the working group but so has received no response. Dan will set up a meeting.
      * Rebecca will submit a PR based on Dan's documentation.

 * **Other work in progress** 
	 * [Infrastructure](https://github.com/orgs/semanticarts/projects/35)
	   * [Submodule to replace contents of `tools` directory](https://github.com/semanticarts/gist/pull/1059) (Boris)
	   * [Subclass inferencing included in submodule and included in build](https://github.com/semanticarts/gist/pull/1052) (Boris)
	   * [Include check for undefined concepts in build validation](https://github.com/semanticarts/gist/issues/1049) (Boris)
	 * [Implement versioning ontology](https://github.com/semanticarts/gist/pull/982) (Boris)
	
* **Triage issues for 13.0.0**
  * [`13.0.0` project board](https://github.com/orgs/semanticarts/projects/27). Focus on issues related to the new units and measures model, and major changes currently in triage:
  * Unit and magnitude-related issues:
    * [Issue #1065: Expressing broader relationship](https://github.com/semanticarts/gist/issues/1065) - relates to aspect hierarchies which are closely tied to the new units and magnitudes model
    * [Issue #1066: hasStandardUnit](https://github.com/semanticarts/gist/issues/1066)
    * [Issue #1067: Reference data for common units](https://github.com/semanticarts/gist/issues/1067)
  * Other major changes
    * [Issue #1063: Domain and range of `gist:allows`](https://github.com/semanticarts/gist/issues/1063)
    * [Issue #963: Remove domain from `numericValue`](https://github.com/semanticarts/gist/issues/963)
    * [Issue #899: Remove domain and range from `isGovernedBy`](https://github.com/semanticarts/gist/issues/899)
    * Move IoT and sensor-related terms out of gistCore and possibly into new ontology: [issues #729](https://github.com/semanticarts/gist/issues/729) and [#462](https://github.com/semanticarts/gist/issues/462): 
    * [Issue #944: Axioms on `hasFirstMember` and `OrderedMember`](https://github.com/semanticarts/gist/issues/944)
    * [Issue #385: Delete `gist:Artifact`](https://github.com/semanticarts/gist/issues/385)
    * [Issue #1026: Rewrite all restrictions based on newly defined best practices](https://github.com/semanticarts/gist/issues/1026). See [internal Confluence page](https://semarts.atlassian.net/wiki/spaces/TRR/pages/2458615809/OWL+Restrictions+Best+Practices+and+Design+Patterns). In particular, remove `allValuesFrom`  and exact cardinalities from class equivalences and replace with `someValuesFrom`. Can also add subclass restrictions with the more precise restrictions.
	  
## Issues Discussed
* [Issue #1065: Expressing broader relationship](https://github.com/semanticarts/gist/issues/1065) 

## Next Meeting   
    
**Thursday, March 28, 2024, 9:00am MT**    
