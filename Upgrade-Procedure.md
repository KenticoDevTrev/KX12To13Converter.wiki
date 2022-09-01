Upgrading a Kentico site is best done with "Base" Kentico applications.  The Kentico Installation Manager will not upgrade a site if it's not a WebApp, and having custom code and modules runs the risk of errors during upgrade.

Likewise, after upgrade, it's best to also start with a fresh Kentico 13 installation to avoid issues with post-upgrade processing and such.

## Get a Base Kentico Solution pointing to your site
1. Use the Kentico 12 Installer to install a Kentico Xperience 12 MVC Site with a database (you can use localdb)
1. Hotfix that new site to the hotfix that matches the version your site is on.
1. Replace the Connection string and CMSHashSalt values in the web.config with your site's settings
1. Point your IIS to the fresh kentico site CMS folder
1. Run your site (should run)

## Upgrade
1. Run the Kentico Xperience 13 Installation Manager
1. Register your site (pointing to the Base Kentico Solution)
1. Upgrade the site to Version 13 (back up site and database)

## Re-run SQL Scripts
It may be possible that some of the SQL scripts do not fully run during the upgrade, even if it says 100%.  This happened to one of my instances.  So you can download the [12 to 13 upgrade](https://download.kentico.com/CMSUpgrades/Upgrade/Upgrade_12_0_13_0.exe), run it on your computer, then go to the installed directory and find the Sql script (ex `C:\Program Files (x86)\Kentico\13.0\Upgrade120_130\SQL\upgrade.sql`) and run that on your database.

## Run for first Time with Base Kentico Xperience 13
1. Use the Kentico 13 Installer to install a Kentico Xperience 13 Solution (no database needed this time)
1. Copy your connection string and CMSHashSalt over to this new Base Kentico Xperience 13 Solution
1. Set the SQL COnnection timeout to a very high number (60000) so no sql timeouts during first-run upgrade operations
1. Set the Compliation Debug = true so there are no request timeouts during first-run upgrade operations
1. Point your IIS to the new base solution
1. Run the site (this may take a while)

## Hotfix
1. Register your Kentico 13 Installation Manager to the new Base 13 Solution that you just ran.
1. Run the Hotfix on it and hotfix to either the latest version (if using the HBS KX13 Baseline, may want to hotfix to it's latest hotfix version, then once set up hotfix the entire solution again).  Be sure to backup site and database during this.
1. Rebuild your Web Application
1. Run the admin once more.

## Start Refactoring / Adding your MVC Solution
At this point, you have a base Kentico Xperience 13 Admin WebApp, and you can start slowly adding in your customization, making sure they are compatible as you go.

You should use the base MVC Site, or the Baseline, and start building your site.