## UserModel
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Acts as the data model for users. ||
|Includes user attributes such as username and password||
|-------------------------------------------------------------------------------------------------------------|-------------------|

## UserDatabase
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Add a User to Firebase Firestore database | UserModel |
| Retrieve a user's details from the database according to given parameters | UserModel |
| Update the attribute of a user in the Firebase Firestore database | UserModel |
| Delete a user from the database in the Firebase Firestore database | UserModel |

## ItemModel
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Acts as the data model for items ||
|Includes attributes such as a date of purchase or acquisition, brief description, make, model,<br> serial number, estimated value, comment, photograph, tag, serial number ||

## ItemDatabase
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Add an item to Firebase Firestore database |Item |
| Retrieve item/list of items items from the database according to given parameters | Item |
| Update the values of an item in the Firebase Firestore database | Item |
| Delete an item in the Firebase Firestore database | Item |


## Item
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Stores a list of items and its details (a date of purchase or acquisition, brief description, make, model,<br> serial number, estimated value, comment, photograph, tag, serial number) in Firestore | ItemDatabase,<br> Photograph  |
| Retrieve the list of items and the details from Firestore | ItemDatabase |
| Fetched the photograph of an item that is clicked or added by the user | Photograph   |
| Attach photographs to Firestore records | ItemDatabase |
| Fetches the tag of an item added by the user | Tag |
| Attach tags to Firestore records | ItemDatabase |
| Delete an item from Firestore | ItemDatabase,<br> ItemList |
| Retrieve serial number from the scanned image or barcode | Scanner |
| Save the serial number for an item to Firestore | ItemDatabase |


## ItemList
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Fetched the list of items and its details from Firestore | ItemDatabase |
| Allows the user to display a list of items from the Firestore | Item     |
| Allows the user to delete a list of selected items in Firestore | Item |
| Allows the user to sort the list of items on basis of date, description, make, estimated value or tags by <br> ascending or descending order | Item, Tag, <br> ItemDatabse     |
| Allows the user to filter the list of item on basis of date, description keyword, make or tags | Item, Filter, Tag, <br> ItemDatabse     |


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

## UserProfile
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Allows the user to make a profile and stores the information in Firestore | ItemDatabase |
| Stores the list of items and its details for a user in Firestore | Item, ItemList |
| Retrieve the user profile and the items and its details associated with the user | Item, ItemList, <br> ItemDatabase |


## FilterFragment
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Allows the user to apply a number of filters to the existing item list. Filters may be done according to item tags or details   ||
| When filters are applied, only a subset of items (that match the filters) from the item list remain on display     | ItemList |
