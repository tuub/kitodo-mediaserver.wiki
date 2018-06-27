Kitodo.Mediaserver UI is an optional Web administration tool.

## Prerequisites

* A modern web browser (as of the release date of your Mediaserver version)
* Javascript enabled

## Login

Open the URL of you UI installation in a web browser. UI is installed with a default user **admin** with password **admin**. You should change the password immediately after your first login.

## Works management

After login you get redirected to the works overview. There you'll find all imported works.

![Image of Yaktocat](https://i.imgur.com/9nfyo5O.png)

### (1) Search field

Search for works in different fields. Hover the mouse cursor over the field to see which fields are searchable explicitly. Without a specific field like `id:UAB` search is performed on every field.

### (2) Perform action

The Action dropdown button allows to perform any available action on the selected (3) works like clearing their derivatives files cache. Not all actions are available for multiple works.

### (3) Works overview

The works overview shows the works found. Only successfully imported works are shown here. The first line of an work item shows the work title. The second line is the work ID.

### (4) Works selection

Select one or more works to perform actions on them.

### (5) Single work actions

Some actions are available for single works by one click. The lock button shows the lock state of a work. An open green lock indicates an unlocked work and an closed grey lock indicates a locked work. Here you can lock a work and set a reason comment.

## User management

The user management allows to add, edit and remove users. You may change any users password here too. Every user has full access to the UI. There are no granular access rights. And these users are not used by the core Mediaserver.