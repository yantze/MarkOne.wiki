# Object Operation Analysis

[[_TOC_]]

## Object list

- BOOKMARK
- USER
- TAG
- FOLDER
- ARTICLE
- SCREENSHOT
- COMMENT

## BOOKMARK

### Attributes

- url: unique
- domain
- users: list of USER
- title
- alia
- add_time
- update_time
- screenshots: list of SCREENSHOT
- latest_screenshot
- articles: list of ARTICLE
- latest_article
- tags: list of TAG
- folder: relate to a FOLDER
- comments: list of COMMENT

### Operations

- add
- delete
- edit_alia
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

- join_time
- email: unique
- phone: unique
- password
- username: unique
- avatar
- bookmarks: list of BOOKMAKR
- folders: list of FOLDER
- tags: list of TAG

### Operations

- signup
- login
- reset_password
- edit_username
- edit_avatar

## TAG

### Attributes

- title: unique
- bookmarks: list of BOOKMARK
- color

### Operations

- add
- delete
- edit_title
- edit_color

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
- edit_title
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

## COMMENT

### Attributes

- user: relate to a USER
- create_time
- content
- bookmark: relate to a BOOKMARK

### Operations

- add
- edit
- delete