To setup the command class -
    
    
    @CommandData(getName="", getDescription="", useTabExecutor=false)
    public class Example extends BrutalCommand {

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        return true;
    }

    @Override
    public List<String> onTabComplete(CommandSender commandSender, Command command, String s, String[] strings) {
        return null;
    }
}

to register the command -
 
    BrutalCore.get().registerCommands(/** JavaPlugin instance */BrutalCore.get(), /** CommandExecutor instance */this);