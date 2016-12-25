    
    void onEquip(PlayerEquipArmorEvent event) {
        
        event.getPlayer();
        event.getItemStack();
    }
    
    void onRemove(PlayerUnEquipArmorEvent event) {
        
        event.getPlayer();
        event.getItemStack();
    }