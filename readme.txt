=== HDWebmobile Media Folder Roles ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: media folders, media library, file manager, folder permissions, user roles
Requires at least: 5.8
Tested up to: 7.2
Stable tag: 1.1.7
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Organize your WordPress Media Library into drag-and-drop hierarchical folders and restrict folder visibility or editing by user role.

== Description ==

HDWebmobile Media Folder Roles allows you to organize your WordPress Media Library into hierarchical folders and restrict access to these folders based on user roles.

Key Features:
* Create and manage hierarchical media folders.
* Assign role-based permissions to each folder.
* Restrict media viewing and editing based on folder permissions.
* Works with role editor plugins: give the `hdwemefo_manage_folders` capability to any role for advanced role management.

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-media-folder-roles/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-media-folder-roles/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== Installation ==

1. Upload the `hdwebmobile-media-folder-roles` folder to the `/wp-content/plugins/` directory.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Go to Media > Folders to start organizing your library.

== Frequently Asked Questions ==

= Does it need WooCommerce? =
No. It works on any WordPress site, with or without WooCommerce.

= Who can create and manage folders? =
Administrators and Editors, by default. Other roles can be given the `hdwemefo_manage_folders` capability with a role editor. Users can only rename or delete folders their own role is allowed to use.

= Does it move or rename my files? =
No. Folders only organise the Media Library. Files stay where they are, and their URLs do not change.

= Will it work with my theme? =
Yes. Everything happens in wp-admin, so your theme makes no difference.

= Does it send data to external services? =
No. It makes no remote requests and includes no tracking. Everything stays on your site.

== How to Use ==

= 1. Create your folders =
Go to **Media > Folders** (Screenshot 3). This is a standard WordPress taxonomy screen — add a folder by name the same way you'd add a category, and optionally assign a **Parent Media Folder** to build a hierarchy (e.g. "Team Photos" under "Marketing").

= 2. Set who can access each folder =
Click into any folder to edit it and you'll see an **Allowed Roles** checklist (Screenshot 2) alongside the normal name/slug/parent/description fields. Tick every role that should be able to view and use media inside that folder — Administrators can always access everything regardless of what's ticked. Leaving every box unticked means only Administrators can see that folder's contents.

= 3. Organize and browse from the Media Library =
Open **Media > Library** and you'll see a **Folders** panel added to the left of the normal grid/list view (Screenshot 1). From here you can:

* Click **New Folder** to create one without leaving the Library.
* Drag and drop media items onto a folder in the sidebar to file them.
* Click a folder to filter the grid down to just its contents; click **All Files** to clear the filter.
* Use **Rename** / **Delete** above the folder tree while a folder is selected.

= 4. What non-admin users see =
Once you save role restrictions on a folder, any logged-in user whose role isn't on that folder's Allowed Roles list will simply not see that folder or its media in their own Media Library — the filtering happens automatically on both the classic list view and the AJAX-driven media grid/uploader, so it applies consistently everywhere media is selected (post editor, featured image, etc.).

= 5. Using a role editor (optional) =
If you use a role editor plugin, you can give the `hdwemefo_manage_folders` capability to more roles. This plugin works on its own without one.

== Screenshots ==

1. The Media Library with the Folders panel: browse, create, and drag-and-drop media between folders.
2. Editing a folder's Allowed Roles — pick exactly which WordPress roles can see this folder's media.
3. The Media > Folders management screen for creating folder hierarchies.

== Changelog ==

= 1.1.7 =
* New Settings > Media Folder Roles page that lists other plugins by the same author. Folder permissions are still set on each folder's edit screen.

= 1.1.6 =
* Security: creating, renaming and deleting folders now requires the folder-management capability, given to administrators and editors by default. The buttons are hidden for other users. Editors can only rename or delete folders their own role is allowed to use, and a folder they create is opened to their own role.
* Security: moving files now checks that the user can edit each file, that the file is not in a folder their role cannot see, and that the destination folder is allowed for their role.
* Security: uploads are only filed into folders the uploader's role is allowed to use.

= 1.1.5 =
* Confirmed compatibility with WordPress 7.1.

= 1.1.4 =
* Confirmed compatibility with WordPress 7.0.

= 1.1.3 =
* Remove PHP session usage and switch selected-folder persistence to user meta.
* Strengthen security by requiring nonce and capability checks for upload and AJAX flows.
* Global rename of namespace, constants, classes, functions, and options to use the `hdwemefo` prefix for unique naming as per WordPress.org requirements.
* Replace generic taxonomy key with unique prefixed taxonomy (`hdwemefo_media_folder`) and include one-time migration from legacy `media_folder`.

= 1.1.2 =
* Update version for WordPress.org upload.
* Add plugin list Donate link and taxonomy-page support notice.

= 1.0.0 =
* Initial release with branding update and hdwemefo_ prefix.

== Upgrade Notice ==

= 1.1.7 =
Adds a small Settings page; no change to folder permissions.

= 1.1.6 =
Security release: folder restrictions are now enforced for every folder action. Update recommended.
