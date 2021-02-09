Documentation for AntiHaxerman API.

# Flag Event
AntiHaxerman has a flag event which is called when a violation has been added to a player. Using this event you can gain access to information about the flag.

You can utilize it as shown below.

`@EventHandler
    public void onFlag(final AHMFlagEvent event) {
        Bukkit.broadcastMessage("Cheater detect bro! " + event.getPlayer().getName() + " failed " + event.getCheck());
    }`