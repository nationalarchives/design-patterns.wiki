- *Component name:* Recommended links
- *Component family:* Search ui
- *Date updated:* 2019-02-18
- Screenshot: 
  - Desktop:  
![Recommended links on desktop](https://raw.githubusercontent.com/nationalarchives/design-patterns/master/wiki-images/recommended-links-discovery-desktop.png)
  - Mobile  
![Recommended links on mobile](https://raw.githubusercontent.com/nationalarchives/design-patterns/master/wiki-images/recommended-links-discovery-mobile.png)

Where it lives: #search-results-page 

Functionality requirements/business rules:
 - Links must open OVER page content.
 - Only appears on the ‘records’ view, and not ‘record creators’ view.
 - Must appear above the sort bar and sort bar message (yellow box)
 - Only display on page 1 of results (ie the default land page)
 - Must work if terms are searched from all search boxes (homepage, advanced search, search results page, top corner search) and as part of more complex searches using boolean
 - Needs to be accessible and work on mobile.
 - Should appear when the following terms are entered into a Discovery search bar, even if part of a number of different 

## Implementations
### Births, marriages, deaths
 - Must link to https://www.gov.uk/general-register-office and http://www.nationalarchives.gov.uk/help-with-your-research/research-guides/birth-marriage-death-england-and-wales/
 - search terms:
   - 'birth', 'births',
   - 'birth certificate', 'birth certificates',
   - 'birth record', 'birth records',
   - 'marriage', 'marriages',
   - 'marriage certificate', 'marriage certificates',
   - 'marriage record', 'marriage records',
   - 'death', 'deaths',
   - 'death certificate', 'death certificates',
   - 'death record', 'death records'