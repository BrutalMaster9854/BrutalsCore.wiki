        
    
        /* Setting an Entities MetaData */
        BrutalCore.get().getMetaDataManager().setData(null, "data");
        
        /* return true/false */
        BrutalCore.get().getMetaDataManager().hasData(null, "data");
        
        BrutalCore.get().getMetaDataManager().removeData(null, "data");
        
        /* same methods in the utils class */
        BrutalUtils.setMetaData(null, "data");
        
        BrutalUtils.hasMetaData(null, "data");
        
        BrutalUtils.removeMetaData(null, "data");