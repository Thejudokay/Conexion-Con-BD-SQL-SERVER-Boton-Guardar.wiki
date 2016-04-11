Welcome to the Conexion-Con-BD-SQL-SERVER-Boton-Guardar wiki!
//Codigo Para La Conexion Con La Base De Datos 
//        String url="jdbc:sqlserver://DIOSTEBENDIGA:1433;databaseName=Fundecar";
//        try {
//            Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");
//        } catch (Exception e) {
//            JOptionPane.showMessageDialog(null, "Error de conexion"+e.getMessage(),"Error De Conexion Con La Base De Datos General",JOptionPane.ERROR_MESSAGE);
//        }
//        try {
//            cn=DriverManager.getConnection(url,"sa","123456");
//            JOptionPane.showMessageDialog(null, "Conexion Con La Base De Datos Exitosa");
//            
//        } catch (Exception e) {
//            JOptionPane.showMessageDialog(null, "error de conexion"+e.getMessage(),"error de conexion",JOptionPane.ERROR_MESSAGE);
//        
        
        //Fin De Conexion Con La Base De Datos



// ESTE SERIA EL BOTON GUARDAR
public void guardar(){
String nom=this.JTIANombre.getText();
        String apel=this.JTIAApellidos.getText();
        String cod=this.JTIACodigo.getText();
        String TipoId= this.JCBIAIdentificacion.getSelectedItem().toString();
        String iden=this.JTIATipoDeIdentificacion.getText();
        String Dir=this.JTIADireccion.getText();
        String FecI=this.JDCIAFechaDeIngreso.getDate().toString();
        String Oins= this.JCIAOtraInstitucion.getSelectedItem().toString();
        String NomP=this.JRIANombreDelPlantel.getText();
        String UltC=this.JRIAUltimoCurso.getText();
        String CurA=this.JRIACursoAIniciar.getText();
        try {
            cts=cn.prepareCall("{call IngresarAlumnos(?,?,?,?,?,?,?,?,?,?,?)}");
            cts.setString(1, nom);
            cts.setString(2, apel);
            cts.setString(3, cod);
            cts.setString(4, TipoId);
            cts.setString(5, iden);
            cts.setString(6, Dir);
            cts.setString(7, FecI);
            cts.setString(8, Oins);
            cts.setString(9, NomP);
            cts.setString(10, UltC);
            cts.setString(11, CurA);
            
            int rpta=cts.executeUpdate();
            if (rpta==1)
            {
                JOptionPane.showMessageDialog(null, "Datos Ingresados Correctamente");
            }
        } catch (Exception e) {
            
            JOptionPane.showMessageDialog(null, "No se guardo correctamente");
        }
    }
    
    
