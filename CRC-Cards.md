## UserModel
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Acts as the data model for users. ||
|Includes user attributes such as username and password||

## UserDatabase
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Add a User to Firebase Firestore database | UserModel |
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

## FilterFragment
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Allows the user to apply a number of filters to the existing item list. Filters may be done according to item tags or details   ||
| When filters are applied, only a subset of items (that match the filters) from the item list remain on display     | ItemListActivity |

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


## Scanner
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Fetches data about all the list of items and its details contained in ItemDatabase   | ItemDatabase |
| Identifies the serial number and barcode for an item    | Item |
