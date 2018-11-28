# Example .NET Data Provider Call of Database Procedure with Two Parameters

This simple example shows how to pass parameters to an Ingres database procedure using the IngresCommand and IngresParameter classes of the Ingres .NET Data Provider. The code fragment creates an IngresCommand with a call of the procedure using the escape syntax, adds an Input parameter, an InputOutput parameter, sets the values, and executes the command.

## The Example of .NET Source Code

You can cut and paste this into your favorite editor:

      Console.WriteLine("StoredProcedure with 2 named parms");

      cmd = new IngresCommand(
         "{call procinout(?, ?)}", conn, txn);

      cmd.CommandType = CommandType.Text;

      cmd.Parameters.Add(
         new Ingres.Client.IngresParameter(
               "msgin", Ingres.Client.IngresType.NVarChar, 100)); // Parameter input

      cmd.Parameters.Add(
         new Ingres.Client.IngresParameter(
               "msgout", Ingres.Client.IngresType.NVarChar, 100,  // Parameter in/out
               ParameterDirection.InputOutput, false,             // ParameterDirection.Output would work too
               (byte)(0),(byte)(0),"msgout",
               System.Data.DataRowVersion.Current, ""));

      // Init Parameter input
      cmd.Parameters["msgin" ].Value=" World";
      cmd.Parameters["msgout"].Value="";

      cmd.ExecuteNonQuery();

      // cmd.Parameters["msgout"].Value should now have a value of "Hello World"

## Sample Database Procedure Code Fragment Calls

      drop procedure procinout \p\g

      create procedure procinout(
            msgin varchar(256) not null, msgout varchar(256) not null)
         as declare return_value integer not null;
         begin
            msgout = 'Hello' + :msgin;
            message 'procinout was called';
            return 1;
         end;
      \p\g
