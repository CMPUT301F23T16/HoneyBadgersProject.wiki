## Item
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|                                    |                           |


## ItemList
| Responsibilities                                                                                            | Collaborators     |
|-------------------------------------------------------------------------------------------------------------|-------------------|
|                          |                           |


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