## ItemStack Builder

    /**The ItemStack Builder has four constructors*/
        //This constructor is just defines the material of the ItemStack
        new ItemBuilder(Material.BLACK_SHULKER_BOX);
        //This constructor define a material and amount
        new ItemBuilder(Material.BLACK_SHULKER_BOX, 1);
        //This constructor define a material, amount, and data
        new ItemBuilder(Material.BLACK_SHULKER_BOX, 1, (short) 1);
        //This constructor define a material, amount, and data
        new ItemBuilder(Material.BLACK_SHULKER_BOX, 1, (byte)1);

        //This is some methods to create itemstacks
        ItemStack item = new ItemBuilder(Material.BLACK_SHULKER_BOX).addLore(/*Infinite Parameters*/"B", "A", "D", "C").setName("Name").build();

        //This is how you create an itemstack
        ItemStack skull = new ItemBuilder(Material.SKULL_ITEM).addLore("&aLore").setName("&aName").toSkullBuilder().setOwner("PlayerName").build();