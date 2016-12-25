    /* Connect the player "player" to the server "hub" */
        BrutalCore.get().getServerConnector().connect(Bukkit.getPlayer("player"), "hub");
        
        /* Same Method */
        BrutalUtils.connectPlayer(Bukkit.getPlayer("player"), "hub");