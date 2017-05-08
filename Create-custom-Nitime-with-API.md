# Nitime API
Hi! This is a API page of Nitime plugin. First of all, thanks for using Nitime, we'll make more and more than update to give a best API. If you don't know about class of API, you can try  to read [this class](https://github.com/PlayerNguyen/Nitime/blob/master/src/com/playernguyen/NitimeAPI.java).

# Starter

Okay. Let's start with setup. First, to check my plugin it have on server, you can add this code
into onEnable() of your plugin.

    if (Bukkit.getServer().getPluginManager().getPlugin("Nitime") != null) {
            Bukkit.getLogger().severe("Your server isn't install Nitime! Please install at https://www.spigotmc.org/resources/nitime.40611/");
    }

A completely code it

    public void onEnable()
    {
        if (Bukkit.getServer().getPluginManager().getPlugin("Nitime") != null) {
            Bukkit.getLogger().severe("Your server isn't install Nitime! Please install at https://www.spigotmc.org/resources/nitime.40611/");
        }
    }