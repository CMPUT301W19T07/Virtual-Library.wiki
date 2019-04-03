_**Provided below are given user stories. They are accompanied by a rationale which is presented through collaboration within our team.**_

***
* **[Books](#books)**
* **[User profile](#userprofile)**
* **[Searching](#searching)**
* **[Requesting](#requesting)**
* **[Accepting](#accepting)**
* **[Borrowing](#borrowing)**
* **[Returning](#returning)**
* **[Location](#location)**
* **[Photographs](#photos)**
* **[Reviews (WOW Factor)](#wow)**
  * [Use Case 1](#ucr1)
  * [Use Case 2](#ucr2)
  * [Use Case 3](#ucr3)
  * [Use Case 4](#ucr4)
  * [Use Case 5](#ucr5)

***

|<a id="books"></a>[Books](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#books)|User Stories and the Rationale|
| --- | --- |
|**US 01.01.01**|As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).|
|_Rationale_|_These are the real world indicators of a book and as such would help the user get accustom to the digital interface in addition to enabling searching_|
|**US 01.02.01**|As an owner, I want the book description by scanning it off the book (at least the ISBN).|
|_Rationale_|_Allows for a word for word transcription of the books description, so the information found in the real world copy is persevered in the digital space_|
|**US 01.03.01**|As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed.|
|_Rationale_|_As the app is based around borrowing books, it is important to give the user feedback so they know if a book is available or wants to be borrowed_|
|**US 01.04.01**|As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.|
|_Rationale_|_Allows the user to track their books without needing to manually look a them and thus saves them time_|
|**US 01.05.01**|As an owner, I want to view a list of all my books, filtered by status.|
|_Rationale_|_Allows the user to quickly and efficiently figure out where each book is_|
|**US 01.06.01**|As an owner, I want to view and edit a book description in my books.|
|_Rationale_|_Grants the user insight into the book's content, in addition to fixing it if error are present or if the description is mislead_|
|**US 01.07.01**|As an owner, I want to delete a book in my books.|
|_Rationale_|_Allows the user to keep a book they want to no longer lend out without worry of getting requests_|

|<a id="userprofile"></a>[User Profile](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#userprofile)|User Stories and the Rationale|
| --- | --- |
|**US 02.01.01**|As an owner or borrower, I want a profile with a unique username and my contact information.|
|_Rationale_|_Allows for easy of identification and communication between individuals by enabling information sharing_|
|**US 02.02.01**|As an owner or borrower, I want to edit the contact information in my profile.|
|_Rationale_|_Allows a user to keep their personal information up to date so that other users can still contact them without issue of miscommunication_|
|**US 02.03.01**|As an owner or borrower, I want to retrieve and show the profile of a presented username.|
|_Rationale_|_Enables the user to quickly grab the information of someone they know or get the information of someone they do not know well, but wish to communicate with_|

|<a id="searching"></a>[Searching](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#searching) |User Stories and the Rationale|
| --- | --- |
|**US 03.01.01**|As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords.|
|_Rationale_|_Enables the user to search based on their tastes for certain literature (genre, type of setting, non fiction vs fiction)_|
|**US 03.02.01**|As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status.|
|_Rationale_|_It is not productive to show books they have or are borrowed as they cannot borrow them, thus we should not show them to the user_|

|<a id="requesting"></a>[Requesting](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#requesting) |User Stories and the Rationale|
| --- | --- |
|**US 04.01.01**|As a borrower, I want to request a book that is not currently accepted or borrowed.|
|_Rationale_|_It is not productive to let them request books they have or are borrowed as they cannot borrow them, thus we should not let the user request them_|
|**US 04.02.01**|As a borrower, I want to view a list of books I have requested, each book with its description, and owner username.|
|_Rationale_|_This enables the user to figure out what books they want and which ones they currently still do not have_|
|**US 04.03.01**|As an owner, I want to be notified of a request.|
|_Rationale_|_Enables ease of use as the user will not have to constantly check their books to see if they have any requests_|
|**US 04.04.01**|As an owner, I want to view all the requests on one of my books.|
|_Rationale_|_This enables the user to select which borrower they want to give the book to rather than just picking one at random_|

|<a id="accepting"></a>[Accepting](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#accepting) |User Stories and the Rationale|
| --- | --- |
|**US 05.01.01**|As an owner, I want to accept a request on one of my books. (Any other requests are declined.)|
|_Rationale_|_For ease of use, this prevents the owner from needing to manually delete each request one by one while also allowing them to lend out the book._|
|**US 05.02.01**|As an owner, I want to decline a request on one of my books.|
|_Rationale_|_If for whatever reason the book is unavailable to lend out, the owner can notify the system that they cannot fulfill the request_|
|**US 05.03.01**|As a borrower, I want to be notified of an accepted request.|
|_Rationale_|_For ease of use, we want to notify the borrower of an accept request so that they do not need to manually check every request to see if they are accepted_|
|**US 05.04.01**|As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.|
|_Rationale_|_For ease of use, we want to show the borrower a list of accept requested so that they do not need to manually check every accepted book to collect their information_|

|<a id="borrowing"></a>[Borrowing](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#borrowing) |User Stories and the Rationale|
| --- | --- |
|**US 06.01.01**|As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.|
|_Rationale_|_Enables the system to collect all the information of the borrowed book without the owner needing to manually input it all, in addition as the ISBN code is unique there is no chance the book is mistaken for another_|
|**US 06.02.01**|As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.|
|_Rationale_|_Enables the system to collect all the information of the borrowed book without the borrower needing to manually look it up, in addition as the ISBN code is unique there is no chance the book is mistaken for another_|
|**US 06.03.01**|As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. |
|_Rationale_|_For ease of use, they list shows the borrower who they need to return the book to as well as what the book is about so that they need not manually look up the information. It also enables the borrower to determine which books are not theirs and thus need returned at some point_|

|<a id="returning"></a>[Returning](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#returning) |User Stories and the Rationale|
| --- | --- |
|**US 07.01.01**|As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.|
|_Rationale_|_As the ISBN code is unique there is no chance the book is mistaken for another, in addition it prevents the borrower from needing to manually enter the information as the system can handle it based off of the ISBN code, thus making returning books easy and quick_|
|**US 07.02.01**|As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.|
|_Rationale_|_As the ISBN code is unique there is no chance the book is mistaken for another, it is also easy for the owner to scan the code rather than manually alter it status thus allowing for a fast and easy update of the book's status_|

|<a id="photos"></a>[Photographs](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#photos) |User Stories and the Rationale|
| --- | --- |
|**US 08.01.01**|As an owner, I want to optionally attach a photograph to a book of mine.|
|_Rationale_|_This enables the owner and borrower to easily identify the book by looking at them_|
|**US 08.02.01**|As an owner, I want to delete any attached photograph for a book of mine.|
|_Rationale_|_Enables the user to remove a misleading image or remove it if it is of bad quality_|
|**US 08.03.01**|As an owner or borrower, I want to view any attached photograph for a book.|
|_Rationale_|_A book's cover often provides insight into its content thus enabling the owner and borrower to gain a better understanding of its contents_|

|<a id="location"></a>[Location](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#location) |User Stories and the Rationale|
| --- | --- |
|**US 09.01.01**|As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.|
|_Rationale_|_This enables the owner to easily signify to the borrower where they should meet up to exchange books without the need for a lengthy conversation._|
|**US 09.02.01**|As a borrower, I want to view the geo location of where to receive a book I will be borrowing.|
|_Rationale_|_This enables the borrower to easily learn where they should meet up to exchange books without the need for a lengthy conversation._|

<a id="wow"></a>[Reviews](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#wow) |User Stories and the Rationale|
| --- | --- |
|**US 10.01.01**|As a borrower, I want to be able to leave a comment and rating on the book I borrowed|
|_Rationale_|_This allows the user to share their opinions about the book they read_|
|**US 10.02.01**|As an owner, I want to be able to see the list of reviews on my book|
|_Rationale_|_This enables the owner to determine if this is a book that people want to borrow and is worth keeping up_|
|**US 10.01.03**|As a borrower, I want to be able to delete a comment and rating I left|
|_Rationale_|_This allows the user to remove their opinion if they now disagree with it_|

### Use Cases for the Reviews

|Type|DESCRIPTION|
| --- | --- |
|ID|<a id="ucr1"></a>[UC 10.1](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#ucr1)|
|Name|Create a review|
|Participating Actors|Borrower|
|Goal|Leave a rating and comment on a book|
|Trigger|The borrower hits the "leave a review" button while viewing a book|
|Precondition|The borrower needs an account|
|Postcondition|A review of the book is created|
|Basic Flow|<ul><li>Borrower enters a rating</li><li>Borrower leaves a comment</li><li>Borrower submits the comment</li></ul>|
|Alternative Flow|Borrower selects cancel and is returned to the books page|

|Type|DESCRIPTION|
| --- | --- |
|ID|<a id="ucr2"></a>[UC 10.2](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#ucr3)|
|Name|View reviews|
|Participating Actors|Borrower or Owner|
|Goal|Look at all reviews on a book|
|Trigger|A book is selected|
|Precondition|The book must exist in the system already and the User has an account|
|Postcondition|The User can see the reviews|
|Basic Flow|<ul><li>User selects a book</li><li>User scrolls down the review list</li><li>User clicks on a review</li>|

|Type|DESCRIPTION|
| --- | --- |
|ID|<a id="ucr3"></a>[UC 10.3](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#ucr3)|
|Name|Scan ISBN to load Information from FireBase|
|Participating Actors|Borrower, Owner|
|Goal|Scan the ISBN of a book already present in the firebase, to get a quick glance at the contents|
|Trigger|Owner/Borrower hits on ISBN scanner button in the toolbar|
|Precondition|Borrower/Owner must have an account|
|Postcondition|A dialog box with the Book title, Author, ISBN, Description is shown|
|Basic Flow|<ul><li>Borrower/Owner clicks on ISBN Scanner</li><li>Scan the bar-code of a desired book</li><li>A dialog box is shown with all the book details</li>|
|Alternative Flow|Borrower/Owner hits back button and the ISBN scanner is closed|

|Type|DESCRIPTION|
| --- | --- |
|ID|<a id="ucr4"></a>[UC 10.4](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#ucr4)|
|Name|Scan ISBN in the Search Activity for quick ISBN search|
|Participating Actors|Borrower, Owner|
|Goal|Scan the ISBN of any book and it takes the ISBN and places it in the search field|
|Trigger|Owner/Borrower hits on ISBN scanner button in the toolbar|
|Precondition|Borrower/Owner must have an account|
|Postcondition|The ISBN is retrieved from the Google Book API and is placed in the search field|
|Basic Flow|<ul><li>Borrower/Owner clicks on ISBN Scanner</li><li>Scan the bar-code of any desired book</li><li>The ISBN is placed on the search field associated with the book</li><li>Click on Search with terms button to perform the search</li>|
|Alternative Flow|Borrower/Owner hits back button and the ISBN scanner is closed|

|Type|DESCRIPTION|
| --- | --- |
|ID|<a id="ucr5"></a>[UC 10.5](https://github.com/CMPUT301W19T07/Virtual-Library/wiki/Requirements-Specifications#ucr5)|
|Name|Scan ISBN Add Book Fragment to load all book details|
|Participating Actors|Owner|
|Goal|Scan the ISBN of any book and it takes the ISBN related to Google Book API and pre-loads all the necessary information to add the book.|
|Trigger|Owner hits on ISBN scanner button in the toolbar|
|Precondition|Owner must have an account|
|Postcondition|The ISBN scanner retrieves Book title, author, ISBN, description and also picture to add a book|
|Basic Flow|<ul><li>Owner clicks on ISBN Scanner</li><li>Scan the bar-code of any desired book</li><li>The book information is pre-loaded in all the fields</li><li>Click on Add Book to add the book to FireBase</li>|
|Alternative Flow|Owner hits back button and the ISBN scanner is closed|

