## Example .NET Data Provider Call of Database Procedure with Two Parameters and Return Value

This simple example shows how to pass parameters to an Ingres database procedure using the IngresCommand and IngresParameter classes of the Ingres .NET Data Provider. The code fragment creates an IngresCommand with a call of the procedure using the escape syntax, adds a ReturnValue parameter, an Input parameter, an InputOutput parameter, sets the values, and executes the command.

## The Example of .NET Source Code

You can cut and paste this into your favorite editor:

    Console.WriteLine("StoredProcedure with 2 parms and ReturnValue");
    cmd = new IngresCommand(
        "{? = call procinout(?, ?)}", conn, txn);
    cmd.CommandType = CommandType.Text;

    cmd.Parameters.Add(
        new Ingres.Client.IngresParameter(
        "return_value", Ingres.Client.IngresType.Int, 4,    // Parameter ReturnValue
        ParameterDirection.ReturnValue, false,
        (byte)(0),(byte)(0),"return_value",
        System.Data.DataRowVersion.Current, ""));
    cmd.Parameters.Add(
        new Ingres.Client.IngresParameter(
        "msg_in", Ingres.Client.IngresType.NVarChar, 100)); // Parameter Input
    cmd.Parameters.Add(
        new Ingres.Client.IngresParameter(
        "msg_out", Ingres.Client.IngresType.NVarChar, 100,  // Parameter InOut
        ParameterDirection.InputOutput, false,
        (byte)(0),(byte)(0),"msg_out",
        System.Data.DataRowVersion.Current, ""));

    // Init Parameter input
    cmd.Parameters["msg_in" ].Value=" World";
    cmd.Parameters["msg_out"].Value="";

    cmd.ExecuteNonQuery();

    // cmd.Parameters["return_value"].Value.ToString() should equal "1"
    // cmd.Parameters["msg_out"].Value should equal "Hello World"

## Sample Database Procedure That Code Fragment Calls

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
