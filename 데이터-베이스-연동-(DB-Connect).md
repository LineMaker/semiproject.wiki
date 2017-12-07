package ssibalbal;
import java.sql.DriverManager;
import java.sql.Connection;
import java.sql.SQLException;
 
public class DBconnection 
{
   public static Connection getCon() throws SQLException{
	 Connection con=null;
	 try {
		 Class.forName("oracle.jdbc.OracleDriver");
		 String url="jdbc:oracle:thin:@localhost:1521:xe";
		 con=DriverManager.getConnection(url,"semo","1234");
		 return con;
		 
	 }catch(ClassNotFoundException ce) {
		 System.out.println(ce.getMessage());
		 return null;
	 }
	   
   } 
}

