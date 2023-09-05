### Is this just "another" ticket plugin?
Not quite really. Although we call the thingy that a player opens a "ticket", it's actually more accurate if we call that thingy a "real-time help request". In fact, Admin360 is more like an extended version of /helpop because it only handles active requests from players who are online. So, technically speaking, it's a real-time request management system designed for a busy server that requires administering a whole lot of in-game requests. Admin360 also includes a feedback and statistics system so that you can always keep track of how your staff team performs, as well as to keep your staff motivated at work. Overall, it's a pretty simple yet fully functional service experience add-on for your server!

<hr>

### My config.yml keeps regenerating! 
Opps! It seems that you have messed up with YAML formatting! Try to use an advanced text editor like [Sublime Text](https://www.sublimetext.com/) or Notepad++ that comes with an error detection feature to edit your .yml files. Additionally, you may have a look at your console to see if there are any hints about the line number where the formatting error is located.

<hr>

### Does this plugin support MySQL and BungeeCord?
Yes and No. This plugin does support MySQL but it doesn't support BungeeCord. In other words, this plugin cannot be run directly on BungeeCord. If you own a network of servers and want the stats to be synchronised, you may install an instance of this plugin on each of your sub-servers while connecting all the instances to the same MySQL database.

<hr>

### How to edit the database file?
Everything is stored in the database, either with SQLite or MySQL. For SQLite, if you want to reset the database, simply delete the .db file and restart the server. If you want to do some manipulations, like you want to execute some SQL commands or queries, then you may give [DB Browser for SQLite](https://sqlitebrowser.org/) a try.

<hr>

### Does this plugin support UUID?
No, this plugin stores records based on case-sensitive names of players. If someone changes their name and wants their stats back, you will have to do the transfer manually using tools like [DB Browser for SQLite](https://sqlitebrowser.org/). (Tips: Use the UPDATE SQL command).

However, we do look forward to implementing UUID support in future updates.

<hr>

### How to set up a custom command alias?
Let's say you don't want `/ticket` to be the primary command. You want `/request` instead. How to do that? Well, it's something quite simple to do.

**Step 1**: Find a file named `commands.yml` in your server repository. Open it with a text editor.

**Step 2**: Edit it according to the example below and save it.<br>
$1 here means parsing all latter arguments from the old command to the new command so that under all conditions `/request xxx` is the same as `/ticket xxx`. 

![](https://i.imgur.com/wGwtdJ1.png)

**Step 3**: Restart your server.

<hr>

### I got garbled messages â–²!
If you are having issues with garbled characters in the config.yml because maybe you have typed in some special Unicode symbols or some Chinese texts (e.g., â–² = ▲), then try adding the `-Dfile.encoding=UTF-8` java flag to the startup script of your server, just like this: `java -Dfile.encoding=UTF-8 -jar server.jar`

This issue often happens if you run your server on Mircosoft Windows.

<hr>

### I got the "Plugin Admin360-Reloaded does not specify an api-version." error in the console.
Just ignore that silly warning because the plugin will still work without any problems. That warning actually tells you that Spigot will run Admin360 on the legacy layer instead of the new API since Admin360 is a legacy plugin built against the legacy version. I know it's very easy from my side to specify a particular api-version. But if I ever do so, I will have to release a separate.jar for each of the versions, which is not something very ideal.

This issue has been addressed in 9.1.0.

<hr>

### How to use HEX colour codes in config.yml?
You can use HEX codes in any plugins that support legacy '&' colouring. Let's say you want to give a light blue colour for a message, something like #96c3eb. You just have to put &x&9&6&c&3&e&b in front of that message and it will work!

Conversion: `#96c3eb → &x&9&6&c&3&e&b` Example: `'&x&9&6&c&3&e&bPermission Denied!'`

HEX colour support for 1.16+ servers has been added in 9.1.0.

Example: `"#e69296This is a #c8a2c8test #e69296message."`

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).