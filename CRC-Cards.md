## Item
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Stores a list of items and it's details in Firestore | FirestoreDatabase,<br> Photograph  |
| Retrieve the list of items and the details from Firestore | FirestoreDatabase |
| Fetched the photograph of an item taht is clicked or added by the user | Photograph   |
| Attach photographs to Firestore records | FirestoreDatabase |
| Attach tags to Firestore records | FirestoreDatabase,<br>Tag   |
| Delete an item from Firestore | FirestoreDatabase,<br> ItemList |
| Retrieve serial number from the scanned image or barcode | Scanner |
| Save the serial number for an item to Firestore | FirestoreDatabase |


## ItemList
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|                      |     |


## Photograph
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|                     |                           |


## Tag
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|                        |                           |


## Scanner
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|Fetches data about all the list of items and its details contained in ItemDatabase   | ItemDatabase |
| Identifies the serial number and barcode for an item    | Item |

## UserProfile
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|              |                           |


## Filter
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Fetches data about all the list of items and its details contained in ItemDatabase   | ItemDatabase |
| Allows the user to apply filter on the list of items    | ItemList |


## ItemDatabase
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
| Create a new item with a brief description, with a date of purchase or acquisition, brief description, make,<br> model, serial number, estimated value, and comment in the Firebase Firestore database|                           |
| Read the values of an item in the Firebase Firestore database |  |
| Update the values of an item in the Firebase Firestore database | |
| Delete an item in the Firebase Firestore database |     |