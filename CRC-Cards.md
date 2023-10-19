## UserModel
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Acts as the data model for users. ||
|Includes user attributes such as username and password||

## UserDatabase
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Add a User to Firebase Firestore database                | UserModel |
| Retrieve a user's details from the database according to given parameters | UserModel |
| Update the attribute of a user in the Firebase Firestore database | UserModel |
| Delete a user from the database in the Firebase Firestore database | UserModel |

## UserLoginActivity
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Acts as the landing page for the app ||
|Enables the user to fill in Username and Password to log into their account|UserModel|
|Matches user credentials with appropriate documents in the UserDatabase to authenticate the user and navigate them to their homapage|UserDatabase, UserModel|

## ItemModel
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Acts as the data model for items ||
|Includes attributes such as a date of purchase or acquisition, brief description, make, model,<br> serial number, estimated value, comment, photograph, tag, serial number ||
|Includes the identifier of the user who created the item ||

## ItemDatabase
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Add an item to Firebase Firestore database. Items will be added as a subdocument to the user | ItemModel |
| Retrieve item/list of items from the database according to given parameters | ItemModel |
| Update the values of an item in the Firebase Firestore database | ItemModel |
| Delete an item in the Firebase Firestore database | ItemModel |

## ItemListActivity
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Displays a the list of items of the owner. Retrieves the list from ItemDatabase | ItemModel, <br> ItemDatabase |
| Allows the user to sort the list of items on basis of date, description, make, estimated value or tags by ascending or descending order | ItemModel, Tag, <br> ItemDatabse     |
| Allows the user to filter the list of items (maybe on basis of date, description keyword, make or tags) | ItemModel, FilterFragment, Tag, <br> ItemDatabse |     
| Long press on an item will show checkboxes beside each item on the list. Multiple items can be selected. After selection, tags can be added to them or they could be deleted by pressing on the AddTag button or the Delete button respectively ||


## FilterFragment
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Fragment appears when the filter button is pressed on the item list activity
|Allows the user to apply a number of filters to the existing item list. Filters may be done according to item tags or other attributes of the item   
| When filters are applied, only a subset of items (that match the filters) from the item list remain on display     | ItemListActivity |

## SortFragment
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Fragment appears when the sort button is pressed on item list activity. ||
| Gives the user the option to sort according to tags or other details of the items on the item list.||


## EditItemFragment
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| The fragment shows up when an item is clicked on the item list activity
| Fragment shows item picture, description, date, associated tags, and other attributes of the item. These attributes will be editable||
| Fragment will have a camera and a gallery button which will allow the user to attach new or exiting pictures to the item.||
| Fragment will have a scanner button which will allow extraction of item's description from the item's barcode (which likely exists on the item's picture)|ItemListActivity, ItemModel, ItemDatabase, Scanner|
| Fragment will have a search box to search for existing tags. It will also have a button for creation of new tags. Selected or created tags can be assigned to this item  ||

## AddItemFragment
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Fragment appears when the add button is pressed on ItemListActivity. ||
| Fragment has all fields which are available on the EditItemFragments. |ItemListActivity, ItemModel, ItemDatabase, Scanner|
| After filling the required fields, if the user presses confirm, a new item will be created and added to the user's ItemDatabase


## Scanner
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| - This class enables extraction of a barcode from a picture.           |  |
| - This class enables extraction of description from a barcode ||
| - Class will be used to get an items description from its barcode (which will exist on the item's picture) when the user presses the extract button on the AddItemFragment or the EditItemFragment after uploading the item's picture.   | Item, EditItemFragment, AddItemFragment |


#################################################################

## Item
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Stores a list of items and its details (a date of purchase or acquisition, brief description, make, model,<br> serial number, estimated value, comment, photograph, tag, serial number) in Firestore | ItemDatabase,<br> Photograph  |
| Retrieve the list of items and the details from Firestore | ItemDatabase |
| Fetched the photograph of an item that is clicked or added by the user | Photograph   |
| Attach photographs to Firestore records | ItemDatabase |
| Fetches the tag of an item added by the user | Tag |
| Attach tags to Firestore records | ItemDatabase |
| Delete an item from Firestore | ItemDatabase,<br> ItemListActivity |
| Retrieve serial number from the scanned image or barcode | Scanner |
| Save the serial number for an item to Firestore | ItemDatabase |

## Photograph
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Allows the user to capture a photo or upload a photo of the item | Item |
| Save the photographs of the item to the Firestore storage | ItemDatabase |
| Retrieve the photograph of the item from the Firestore storage | ItemDatabase |
| Allows the user to delete the photograph of the item | Item |


## Tag
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Allows the user to define tags that can be used to categorize items | Item |
| Stores the tag of an item entered by user to the Firestore | ItemDatabase |
| Retrieve tags of any item from the Firestore | ItemDatabses |


