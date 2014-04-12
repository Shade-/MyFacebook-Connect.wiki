## Requirements

* MyBB, of course. MyFacebook Connect works only with 1.6.x MyBB installations.
* [PluginLibrary][3], a set of useful functions for MyBB which lets MyFacebook Connect install on your board
* [cURL](http://en.wikipedia.org/wiki/CURL) operating on your server. [Https protocol](http://unitstep.net/blog/2009/05/05/using-curl-in-php-to-access-https-ssltls-protected-sites/) support **must** be included in your cURL version, but usually it is (only very old cURL versions don't have this)
* 10 minutes of your time

## 1. Set up the Facebook Application

First of all you need to create a Facebook application with some basic configuration options filled in.

### 1. Create the app

Open [this link][1] and click on the **Apps** dropdown. 

![](http://i.share.pho.to/17c3b152_o.png)

Choose **Create a New App**: a popup will kick in asking you for a bunch of initial options.

![](http://i.share.pho.to/fd25e26d_o.png)

The name will be available to the public when authenticating, while the namespace is just a unique identifier used by Facebook. Fill them with whatever you want, select the category of your board, and continue.

You will be asked to fill in a security check.

![](http://i.share.pho.to/12af5dcc_o.png)

Your Application should look like this in the upcoming screenview:

![](http://i.share.pho.to/de3f563b_o.png)

As you can see, that green dot is empty (which means your app isn't ready to work).

### 2. Activate the Login with Facebook platform

Now it's time to edit some funny stuff. CLick on **Settings** in the left menu and click on **Add platform** and select **Website** in the upcoming popup.

![](http://i.share.pho.to/b37a013c_o.png)
![](http://i.share.pho.to/b717f488_o.png)

Fill in just the **Site URL** with your board's URL **without** the final index.php. A trailing slash can be placed but is not necessary. Leave blank the **Mobile Site URL** field. Press **Save changes**.

### 3. Adjust settings

Click on **Settings** in the left menu and in the **Basic** panel fill the fields as follows:

> **Display name:** what you want  
> **Namespace:** what you want  
> **Contact Email:** what you want  
> **App Domains:** your fully qualified website domain (eg.: www.example.com). http:// **is not** necessary

Once you have saved the changes with the button **Save changes**, as usual, click on the **Advanced** panel and scroll down until you find the OAuth area. Set up the On/Off inputs as shown in the picture below:

![](http://i.share.pho.to/0c66d169_o.png)

The redirect URIs field is not required but should be filled with your fully qualified domain name (as you have entered in a couple of steps above). This adds an extra layer of security for your application when authenticating and exchanging data. Other options might be adjusted as you may like. Remember to **save**.

### 4. Enable the Application

*Last but not least*, open the **Status & Review** panel from the left menu and enable the application by switching the On/Off button at the top ("Do you want to make this app and all its live features available to the general public?" Holy jesus YES!).

![](http://i.share.pho.to/3e9da35c_o.png)

## 2. Upload files

Download all the files provided either on GitHub or on the official Mods Site package and **upload them to your MyBB root**, which is likely where you have put all the MyBB files (easier to say, the folder where the file **global.php** is in). All of them are required for MyFacebook Connect to work flawlessy, so be sure to upload them keeping the same structure they are ordered in the package (if one file is in /inc/plugins/, that file must be put in that folder. Use a FTP client and drag&drop all the downloaded files in your MyBB's root, so you will stop begging for help because you haven't put all the files in the correct folders). Needless to say at this point, but I will remind it (some people are really dumb or can't understand english properly): **every file must be placed inside the correct folder for the plugin in order to work**.

## 3. Install the plugin

Open your Admin Control Panel and, within the Plugins section, **Install & Activate** MyFacebook Connect. An attempt to edit header_welcomeblock_guest template will be made in order to add the login button. Modified themes **may not be modified** by the search and replace routines. In this case, read the [extended documentation][2] to know how to manually add the login button.

## 4. Configure the plugin

As you may now notice, if you try to login clicking the button in your Forum's header you will be presented the following message:

![](http://f.cl.ly/items/0p0A1X1D0f3K2i2s071L/Schermata%2004-2456400%20alle%2018.33.01.png)

This means you haven't configured the ID and the Secret of your Facebook application. They are both long alphanumeric strings which are required for the plugin to exchange data between your board and your Facebook Application.

Open [Facebook Developers][1] and copy your application ID and Secret. You will need to paste them into MyFacebook Connect settings placed into your Admin Control Panel settings pane.

![](http://f.cl.ly/items/392p3X3X2L2y2y043G2H/Schermata%2004-2456400%20alle%2018.42.30%20copia.png)

And you're done. Now you can use MyFacebook Connect to login and register through Facebook!

You can now continue reading the [extended documentation][2] to enrich your experience with MyFacebook Connect.

[1]: https://developers.facebook.com/apps
[2]: https://github.com/Shade-/MyFacebook-Connect/wiki/Extended-documentation
[3]: https://github.com/frostschutz/PluginLibrary