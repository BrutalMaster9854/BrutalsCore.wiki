## ItemStack Builder

    new ItemBuilder(Material.BLACK_SHULKER_BOX);
        new ItemBuilder(Material.BLACK_SHULKER_BOX, 1);
        new ItemBuilder(Material.BLACK_SHULKER_BOX, 1, (short) 1);
        new ItemBuilder(Material.BLACK_SHULKER_BOX, 1, (byte)1);

        ItemStack item = new ItemBuilder(Material.BLACK_SHULKER_BOX).addLore(/*Infinite Parameters*/"B", "A", "D","C").setName("Name").build();

        ItemStack skull = new ItemBuilder(Material.SKULL_ITEM).addLore("&aLore").setName("&aName").toSkullBuilder().setOwner("PlayerName").build();