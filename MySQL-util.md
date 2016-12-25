    try {

            /*  */
            MySQL mysql = new MySQL("ip", 3306, "database", "user", "pass");

            mysql.openConnection();

            mysql.closeConnection();

            PreparedStatement statement = mysql.createStatement("SELECT name FROM _plugin WHERE uuid=?");

            ResultSet set = statement.executeQuery("sql");
            set.close();
            
            Connection connection = mysql.getConnection();

        } catch(SQLException e) {

        }