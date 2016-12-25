    
        /* Access Through BrutalCore class */
        //Player, Title, Subtitle, Fadein, stay, fadeout
        BrutalCore.get().getPacketTitle().sendTitle(player, "title", "subtitle", 20, 20, 20);

        BrutalCore.get().getPacketActionbar().sendActionBar(player, "Message &aIn Color");

        BrutalCore.get().getPacketTabList().sendTabTitle(player, "Header", "Footer");

        /* Access through the util class */

        BrutalUtils.sendTitle(player, "title", "subtitle", 20, 100, 20);

        BrutalUtils.sendActionbar(player, "Actionbar");

        BrutalUtils.sendTabList(player, "header", "footer");