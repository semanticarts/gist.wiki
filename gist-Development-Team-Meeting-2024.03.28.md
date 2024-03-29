

## Agenda and Notes   

	
* **Review action items from previous meeting**    
None.

* **Discussion topics**    
None.


	
*  **Working group status updates**  
    * **Units and Magnitudes** 
      * Phil finalizing implementation, will present when completed.  
    * **Addresses and Locations** (Rebecca, Michael, Dan, Dylan, Peter)
      * Dan demoed his documentation and implementation and the group approved it. Dan is making small updates.
    * **Infrastructure** (Colton leading)
      * Boris has agreed to join, Colton will lead


* **Triage issues for 13.0.0**
  * [`13.0.0` project board](https://github.com/orgs/semanticarts/projects/27). Focus on issues related to the new units and measures model, and major changes currently in triage:
  * Unit and magnitude-related issues:
    * [Issue #1066: hasStandardUnit](https://github.com/semanticarts/gist/issues/1066)
    * [Issue #1067: Reference data for common units](https://github.com/semanticarts/gist/issues/1067)
  * Other major changes
    * [Issue #1063: Domain and range of `gist:allows`](https://github.com/semanticarts/gist/issues/1063)
    * [Issue #963: Remove domain from `numericValue`](https://github.com/semanticarts/gist/issues/963)
    * [Issue #899: Remove domain and range from `isGovernedBy`](https://github.com/semanticarts/gist/issues/899)
    * Move IoT and sensor-related terms out of gistCore and possibly into new ontology: [issues #729](https://github.com/semanticarts/gist/issues/729) and [#462](https://github.com/semanticarts/gist/issues/462)
    * [Issue #944: Axioms on `hasFirstMember` and `OrderedMember`](https://github.com/semanticarts/gist/issues/944)
    * [Issue #385: Delete `gist:Artifact`](https://github.com/semanticarts/gist/issues/385)
    * [Issue #1026: Rewrite all restrictions based on newly defined best practices](https://github.com/semanticarts/gist/issues/1026). See [internal Confluence page](https://semarts.atlassian.net/wiki/spaces/TRR/pages/2458615809/OWL+Restrictions+Best+Practices+and+Design+Patterns). In particular, remove `allValuesFrom`  and exact cardinalities from class equivalences and replace with `someValuesFrom`. Can also add subclass restrictions with the more precise restrictions.
	  
## Issues Discussed
   * [Issue #1063: Domain and range of `gist:allows`](https://github.com/semanticarts/gist/issues/1063)
   * [Issue #963: Remove domain from `numericValue`](https://github.com/semanticarts/gist/issues/963)
   * [Issue #899: Remove domain and range from `isGovernedBy`](https://github.com/semanticarts/gist/issues/899)
   * Move IoT and sensor-related terms out of gistCore and possibly into new ontology: [issues #729](https://github.com/semanticarts/gist/issues/729) and [#462](https://github.com/semanticarts/gist/issues/462)
   * [Issue #944: Axioms on `hasFirstMember` and `OrderedMember`](https://github.com/semanticarts/gist/issues/944)      
   * [Issue #385: Delete `gist:Artifact`](https://github.com/semanticarts/gist/issues/385)
    
## Next Meeting   
    
**Thursday, April 11, 2024, 9:00am MT**    
