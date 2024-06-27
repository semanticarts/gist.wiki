


## Agenda and Notes   
    
* **Review action items from previous meeting**  
None.

*  **Discussion topics** 
    * Open issues for release:
      * [#1112: `TimeInterval` restrictions](https://github.com/semanticarts/gist/pull/1112). 
      * Model documentation (addresses and uoms/magnitudes):
	      * Where to put it? `gist` vs `gist-doc` - what are their respective functions?
			      * `gist-doc` should be used for large files such as the eBook, which users may not want to get when they clone gist.
			      * The `gist` repo should include Markdown documents that explain models and their usage. These should be readily available to all users, and do not create bloat in the repo.
		  * We will create a new folder in the `gist` repo, `/docs/model_documentation`, for documents that explain models in general and are not specifically migration-related.
		  * Phil's document (currently in `migration` and the address doc currently in `gist-doc` will move there.
		   * Rebecca will add a short document to `migration` to outline specific steps needed to manually migrate addresses, and point to the more general model documentation in `/docs/model_documentation`.

	* Release schedule
		* July 1: All issues merged to `develop`
		* July 3: Release
		* July 12: Release and finalize eBook 
	* Review [project board](https://github.com/orgs/semanticarts/projects/27). 


## Next Meeting

**Thursday, July 11, 2024, 9:00am MT**    