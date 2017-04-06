## Optional:

[x] Reduce the size of the initial download of state, possibly using LZW compression

[x] Save state in local storage with versioning to see if it changed.

[x] Update home page when a new link is added. Maybe use local storage rather than polling.

[x] Async saves

## Enhancements:

[x] Store bookmarks in Redis

[x] Have children be a list of bookmark ids

[x] Store links under their own key, like folders.

[x] Use local storage to cache the bookmarks.

[x] Only return bookmarks that have changed when initializing.

[x] Show path on search page.

## Required:

[x] Secure Login (OAuth2 and JWT

[x] Create a settings page

[x] Links have Visits

[x] Links have Last Visited

[x] Select field(s) to sort on

[x] Select field(s) to show

[x] Deleting a folder also deletes all of its children.

[x] Empty trash folder

[x] Move links and folders

[x] Add/Edit page

[x] Select folder page

[x] Search page

[x] Mobile layout

[x] Trash Folder

[x] Clean-up Datomic history

[x] Links have Rating

[x] Links have Created

[x] Links have selectable icon

[x] Links have selectable icon color

[x] Folders have item count badge

[x] Folder breadcrumbs

[x] New and Visited labels

## MVP:

[x] Bootstrap theme

[x] Convert old bookmarks (one-time)

[x] Folder tree menu

[x] Links have Title and URL

[x] Add Bookmark pop-up

[x] Edit link/folder (using icon)