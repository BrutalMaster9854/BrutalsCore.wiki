    /** The Inventory builder has 2 connstructors*/

        //Create an inventory with 9 slots
        new InventoryBuilder(9);

        new InventoryBuilder(9, "Title");

        Inventory inventory = new InventoryBuilder(9).addItem(item, skull).setItem(skull, 6).build();