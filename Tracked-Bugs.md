- Item tag feature does not work in the addItemFragment
- Sorting and filtering by tags sometimes crashes
- Some filter options are not rendered properly as they run out of space on the fragment. This functionality was working earlier, so it is a matter of making the fragment scrolable
- If the user tries to open a photo in the photo fragment that's still uploading it won't open, the user must press cancel if they wish to retrieve that image, this is done to support uploading in background so that the user doesn't have to wait for possibly huge images 
to load to db.