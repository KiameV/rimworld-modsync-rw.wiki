**Direct** means this mod will point directly to the hosted `About.xml`, `ModSync.xml`, and `Mod (zip)`. The mod might be hosted in a a repo or in at a file-sharing location.

## Creating a `ModSync.xml` file
1. Make sure **Developer Mode** is enabled in the **Options**
1. Navigate to **Mods**
1. Select the mod to add ModSync to
1. On the right side there will be a new button **Create ModSync File**
Note: Once the ModSync file is create the button will say **Update ModSync File** which can be used to update the ModSync version number.

## ModSync Required Fields

### Example Github repo
**Note**: _Direct_ can be used for all sorts of repo / file sharing. Github will be used in this example.
`https://github.com/KiameV/rimworld-modsync-rw/`

### About Uri
The uri for the raw-text version of the `About.xml` is located at:
https://raw.githubusercontent.com/KiameV/rimworld-modsync-rw/master/About/About.xml

To get there via the web browser, go to the main page:
https://raw.githubusercontent.com/KiameV/rimworld-modsync-rw

Navigate to **About** -> **About.xml** -> **Raw** (top-right part of the text portion) and copy the uri from the web browser.

### Download Uri
The uri of the page from which the mod can be downloaded.

**Do Not** link to the zip/rar file directly as ModSync RW will reject the creation of the ModSync file.

This is to allow the user to know what they're downloading and from where.

## Important Last Step
Once the `ModSync.xml` file has been created in the *About* directory, make sure to upload the `ModSync.xml` file to reside in the same location as the *About.xml* that was used in the *About Uri* step above.