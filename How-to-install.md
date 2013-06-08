## Requirements

* MyBB, of course. MyFacebook Connect works only with 1.6.x MyBB installations.
* [PluginLibrary][3], a set of useful functions for MyBB which lets MyFacebook Connect install on your board
* [cURL](http://en.wikipedia.org/wiki/CURL) operating on your server. HTTPS protocol support **must** be enabled
* 10 minutes of your time

## 1. Create a Facebook application

First of all you have to create a Facebook application with some basic configuration options filled in.

Open [this link][1] and click on **Create app**. Fill it with the name and namespace you want, usually your board or project's name.

Then it's time to insert some funny stuff. Fill the form as follows:

> **Display name:** what you want  
> **Namespace:** what you want  
> **Contact Email:** what you want  
> **App Domains:** yourdomain.com  
> **Sandbox mode:** Disabled  

Enable **Website with Facebook login** under **Select how your app integrates with Facebook** and fill it with:

> **Site URL:** your board's URL (example: http://projectxmybb.altervista.org/forum/)

Pay attention to this URL. The syntax which **works** and is **tested** is your board's URL **without** final index.php and **with** the final trailing slash.

Save, and you're ready to read on.

## 2. Upload files

Download all the files provided either on GitHub or on the official Mods Site package and **upload them to your MyBB folder**. All of them are required for the plugin to work.

## 3. Install the plugin

Open your Admin Control Panel and, within the Plugins section, **Install & Activate** MyFacebook Connect.

## 4. Configure the plugin

As you may now notice, if you try to login clicking the button in your Forum's header you will be prompted with the following message:

![Configuration missing](http://f.cl.ly/items/0p0A1X1D0f3K2i2s071L/Schermata%2004-2456400%20alle%2018.33.01.png)

It means you haven't configured the ID and the Secret of your Facebook application. They are both long alphanumeric strings which are required for the plugin to exchange data between your board and your Facebook Application.

Open [Facebook Developers][1] and copy your application ID and Secret. You will need to paste them into MyFacebook Connect settings placed into your Admin Control Panel.

![App keys](http://f.cl.ly/items/1U403v0I2K3a1M0m0i0M/Schermata%2004-2456400%20alle%2018.37.04%20copia.png)

Copy them into your ACP.

![ACP fill-in](http://f.cl.ly/items/392p3X3X2L2y2y043G2H/Schermata%2004-2456400%20alle%2018.42.30%20copia.png)

And you're done. Now you can use MyFacebook Connect to login and register through Facebook!

At this point you can read the [extended documentation][2] to enrich your experience with MyFacebook Connect.

[1]: https://developers.facebook.com/apps
[2]: https://github.com/Shade-/MyFacebook-Connect/wiki/Extended-documentation
[3]: https://github.com/frostschutz/PluginLibrary