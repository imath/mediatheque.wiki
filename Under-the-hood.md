MediaThèque (or MediaBrary) relies on the **WordPress Rest API** and the content endpoints. User Media (MediaThèque items) are very similar to Attachments. They are using a custom post type `user_media` and a specific Rest Controller that extends the Attachment one. User Media are subdivided in two sub types: files & directories. Directories can have multiple children of both sub types and aim to help users tidy their personal Media Library the way they prefer (just like in a regular desktop environment).

## User Media location

All User Media are located in a subdirectory of your WordPress uploads directory. In most configs, it should be in `/wp-content/uploads/mediatheque`. Right under this directory, you will find directories representing the two available statuses of User Media: `publish` & `private`. The `private` is a bit specific as it contains the private User Media and will be protected by an `.htaccess` file in Apache servers and will require an [extra configuration step](https://github.com/imath/mediatheque/wiki/Nginx) for Nginx servers. In both subdirectories there will be folders for each WordPress users (their User ID will be the name of these folders). Finally User Media of both types will be listed their. You must know that User Media directories have a "real" representation on the WordPress filesystem. For instance if a user having an ID of 23 creates a public directory named "My folder" and uploads in it `foo.jpg` and `bar.png`, here's how it would look like in the `mediatheque` directory.
 
```
/wp-content
/wp-content/uploads
/wp-content/uploads/mediatheque
/wp-content/uploads/mediatheque/publish
/wp-content/uploads/mediatheque/publish/23
/wp-content/uploads/mediatheque/publish/23/my-folder
/wp-content/uploads/mediatheque/publish/23/my-folder/foo.jpg
/wp-content/uploads/mediatheque/publish/23/my-folder/bar.png
```