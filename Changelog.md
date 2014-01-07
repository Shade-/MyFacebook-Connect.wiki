## 2.0

* First major update
* Rewritten the entire code with an Object Oriented approach, less space, more speed
* Optimized many parts of both login and registration processes
* Enhanced the email matching functionality
* Many queries have been eliminated, using already available data where possible
* Facebook API updated to the latest version (3.2.2)
* Addressed an issue ob_flush()ing before starting the session in Facebook API as content might be outputted before, leading to annoying PHP warnings (thanks Amplified)
* Joining or leaving a usergroup has become simpler, more secure and more complete than before, with additional usergroups support: the engine will check for the existing usergroup and additional groups to know how and if joining/leaving the specified usergroup is safe or not, also recovering eventually corrupted/malformed strings in such fields
* Introduced a posting functionality fired both when an user registers and/or links his account to Facebook
* Dropped "request posting permissions" option due to the new feature explained above (btw, permissions are asked if that option is set to on)
* Added a simple Admin CP module with a basic file check (to know if files are uploaded correctly, mostly used to debug and help if something's wrong)
* Kicked in full sex syncing support with localizable language strings
* Settings regarding Usergroup and Custom Profile Fields can now be changed without manually checking for their IDs. Selectboxes replace the previous textfields
* Settings language strings have been changed and are now displayed live as you modify them, exploiting MyBB's core behavior. Before you had to manually update the setting to change their description, now you need just to edit the language strings
* Other improvements in the code

## 1.1.1

* When an already registered user wants to link his Facebook account to his MyBB one, he's inserted in the usergroup chosen in the ACP, if any is provided
* Fixed a rare SQL error thrown when there weren't any sync option enabled in the ACP (thanks CptChaosNL)
* Cached a template I've forgot to cache in 1.1
* Minor improvements in the code

## 1.1

* Added an option to the ACP to have control over avatar and cover syncing
* Definitely fixed the error handling system that displayed the entire FacebookAPIException to every user when declining permissions, including the App secret and key leading to a small lack of security
* Added the ability to unlink your account from your Facebook's one clicking a button in your UCP
* Fixed the "session already started" PHP warning that caused the generation of a warning in your error.log file whenever an user logged in or registered
* Fixed a bug when linking the account from the UCP if verified only option was set to on
* Dropped Italian language in the core, English becomes the only officially supported language
* Fixed other minor bugs
* Minor code improvements

## 1.0.3

* Added a new setting and feature: you're now able to choose whether to allow only verified Facebook users to register to prevent bots and spam or not.
* New error handling system with exceptions printed on screen instead of being hidden.
* Fixed some minor issues with language files and with errors.

## 1.0.2.1

* Fixed a low risk SQL Injection vulnerability which would throw a SQL error in certain circumstances.
* Removed the online presence check as it wasn't working properly. Users can now logout from Facebook and if they want to log in your board they must revalidate their access token logging in to Facebook again.
* Added compatibility with certain third party plugins.

## 1.0.2

* Fixed a critical bug with certain servers without SSL support.
* Fixed a bug which didn't let global.php evaluate certain templates when watching the Registration page, causing third party plugins to mess up your templates.
* Added a small image displayed in the User Control Panel menu before Facebook integration link.
* Fixed a bug which didn't displayed the correct error while registering without an active access token from Facebook.
* Dramatically improved performances of the login process if you already have an active and valid token. The login process won't pass through Facebook (sending headers 2 times) if so, saving at least 1 second and an half.
* Fixed a critical bug when registering and synchronizing with Facebook, causing a SQL error to be thrown.
* Added Who's Online List support.

## 1.0.1

* Fixed a typo in a setting check which wouldn't let you login in certain situations.
* Introduced an user friendly error management system which lets you know why registration might fail in certain situations. If you don't know why any error would appear, don't hesitate to report it here or on GitHub.
* Registering with an already-taken username now prompts the registration page with the corresponding inline error both if you use either One-click registration or 2Step registration.
* Fixed a bug which caused the synchronization to fail at registration in 2Step registration mode.
* Eventual required Custom Profile Fields at registration are now ignored and bypassed when registering through Facebook, in both modes.
* New upgrading system with one-click upgrade from any version to any version of the plugin. No data losses and on-the-fly updates.

## 1.0

* First stable release