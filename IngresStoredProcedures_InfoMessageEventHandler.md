# IngresStoredProcedures - InfoMessageEventHandler

## Contents

1. Example .NET Data Provider Access to Database Procedure MESSAGE Data
2. Setup
3. The Example of .NET Source Code
4. Compile the Sample Program
5. Execute the Sample Program
6. Expected Output

## Example .NET Data Provider Access to Database Procedure MESSAGE Data

This simple example shows how to access the MESSAGE data returned from an Ingres database procedure using the IngresInfoMessageEventHandler event handler of the Ingres .NET Data Provider. The Ingres .NET data provider uses an event handler model to allow the application to access the MESSAGE codes and strings raised by an Ingres database procedure. The Ingres .NET Data Provider implements the InfoMessageEventHandler and its arguments. When a database procedure is invoked through ExecuteNonQuery(), the event handler in the application is called with the procedure’s MESSAGE information just before control is returned to the application code that invoked the ExecuteNonQuery(). The event handler is passed an IngresErrorCollection of IngresError objects with the data.

## Setup

Add the following sample database procedure to your database (e.g. ```demodb```):

      drop   procedure   messagetest \p\g

      create procedure   messagetest
         as
         declare rows = integer not null;
         begin
            message     'MESSAGE without a message number' ;
            message 100 'MESSAGE with message number 100 ' ;
            message 200  ;
         end
       \p\g

## The Example of .NET Source Code

Create a source code file such as DBProcInfoMessage.cs and copy the following code into it:

    #region using Namespaces

    using System;
    using System.Data;

    using Ingres.Client;

    #endregion


    namespace SampleProgram
    {
        /// <summary>
        /// Sample program to demonstate calling a data base procedure
        /// and receiving MESSAGEs returned by the procedure using the
        /// IngresInfoMessage event handler.
        /// </summary>
        public class MyProgram
        {

            static void Main(string[] args)
            {
                string connstring;

                connstring = "database=mydatabase";

                using (IngresConnection conn = new IngresConnection(connstring))
                {
                    IngresCommand cmd;

                    conn.InfoMessage +=  // hook in the event handler
                        new IngresInfoMessageEventHandler(OnInfoMessage);

                    conn.Open();         // open the connection

                    Console.WriteLine("\nCalling DB Procedure messagetest...\n");

                    cmd = conn.CreateCommand();
                    cmd = new IngresCommand("messagetest", conn);
                    cmd.CommandType = CommandType.StoredProcedure;

                    // call procedure using ExecuteNonQuery().
                    // OnInfoMessage event handler will receive control
                    // just before ExecuteNonQuery returns.
                    Console.WriteLine("ExecuteNonQuery() begins...\n");

                    cmd.ExecuteNonQuery();

                    Console.WriteLine("\nExecuteNonQuery() returned.");

                }  // end using IngresConnection
            }  // end Main

    #region OnInfoMessage - Ingres Informational Messages Event Handler
            /// <summary>
            /// Event handler for informational messages from Ingres.
            /// </summary>
            /// <param name="sender"></param>
            /// <param name="e"></param>
            static void OnInfoMessage(Object sender, IngresInfoMessageEventArgs e)
            {
                Console.WriteLine("OnInfoMessage() was called.");

                IngresErrorCollection errs = e.Errors as IngresErrorCollection;
                if (errs == null) return;

                foreach (IngresError err in errs)
                {
                    Console.WriteLine("OnInfoMessage message: (" +
                        "ErrorCode=" + err.Number +
                        ",\n    Message=\"" + err.Message + "\"" +
                        ",\n    Source=\"" + err.Source + "\")");
                }
            }
    #endregion

        } // end Program
    }  // end namespace

## Compile the Sample Program

1. Set the compiler environment variables to enable command line builds.  Run (with the quotes):

            "%VS80COMNTOOLS%\vsvars32.bat"

2. Compile DBProcInfoMessage.cs using the C# compiler
         with a reference to the Ingres.Client assembly:

           csc.exe
             /r:"%II_SYSTEM%\ingres\dotnet\assembly\v2.1\Ingres.Client.dll"  
             DBProcInfoMessage.cs

## Execute the Sample Program

             DBProcInfoMessage.exe

## Expected Output

           Calling DB Procedure messagetest...

           ExecuteNonQuery() begins...

           OnInfoMessage() was called.
           OnInfoMessage message: (ErrorCode=0,
               Message="MESSAGE without a message number",
               Source="Ingres .NET Data Provider")
           OnInfoMessage message: (ErrorCode=100,
               Message="MESSAGE with message number 100",
               Source="Ingres .NET Data Provider")
           OnInfoMessage message: (ErrorCode=200, Message="",
               Source="Ingres .NET Data Provider")

           ExecuteNonQuery() returned.
