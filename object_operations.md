# Object Operation Analysis

## Object list

- BOOKMARK
- USER
- TAG
- FOLDER
- ARTICLE
- SCREENSHOT

## BOOKMARK

### Attributes

- url
- domain
- owner
- title
- add_time
- update_time
- screenshots: list of SCREENSHOT
- latest_screenshot
- articles: list of ARTICLE
- latest_article
- tags: list of TAG
- folder: relate to a FOLDER

### Operations

- add
- delete
- edit
- update_screenshot
- update_article
- export
- import
- share
- move_to_category
- add_tag
- remove_tag

## USER

### Attributes

- email: unique
- phone: unique
- password
- username: unique
- avatar

### Operations

- signup
- login
- reset_password
- change_username
- change_avatar

## TAG

### Attributes

- title: unique
- bookmarks: list of BOOKMARK
- color

### Operations

- add
- delete
- change_title
- change_color

## FOLDER

### Attributes

- title
- parent: relate to a FOLDER
- bookmarks: list of BOOKMARK
- subfolders: list of FOLDER

### Operations

- add
- delete
- move: move a folder into another folder.
- change_title
- add_subfolder

## ARTICLE

### Attributes

- title
- author
- add_date
- bookmark: relate to a BOOKMARK
- content
- digest
- language

### Operations

- save

## SCREENSHOT

### Attributes

- file
- thumbnail
- bookmark: relate to a BOOKMARK

### Operations

- save