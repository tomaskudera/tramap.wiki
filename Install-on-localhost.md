# Branch structure
I would stick to branch model based on this article [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/). It make sense.

# Installation

## Database 
For database initialization use `db.sql` script from branch `data-model`. Imported into MySQL database.

## Project

Projects will be mainly Nette based with additions from Phalcon framework. So dependencies for the project are managed by [Composer](https://getcomposer.org). Composer is needed, because framework and other third party libraries are not in the project package. So make sure you have Composer installed. After that clone repository into working directory. You can use [Git from command line][cmdline], or GUI like [Github Desktop][gd] or [Sourcetree App][bb].

When cloned. Use Composer in project directory with command'

    composer install

In your apache set virtual host with your local domain (localhost or whatever) document_root pointing to `www` directory of the project.

Project is setup to handle admin section as subdomain, ie. `admin.tramap.local`. There is admin login screen. Default admin login is `admin` and you need to change password. Add `?forgot` to the end of the url, so the whole url will look similar to this:

    http://admin.tramap.local/auth/?forgot

where you can change your admin password.

**NOTE:** This should be available only in develop branch. Never on master branch.


[cmdline]:https://git-for-windows.github.io/
[gd]:https://desktop.github.com/
[bb]:https://www.sourcetreeapp.com/

