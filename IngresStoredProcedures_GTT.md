# IngresStoredProcedures - Global Session Temporary Table

How To Call an Ingres Stored Procedure in Visual C# .NET, passing a Global Session Temporary Table

## SUMMARY

This step-by-step article calls a stored procedure, passing a session temporary table, and then validates that the procedure has been executed successfully

## REQUIREMENTS

The following list outlines the recommended hardware and software that you need:

* PC/Laptop running Microsoft Windows
* Microsoft Visual Studio .NET
* Ingres / Actian X DBMS

This article assumes that you are familiar with the following topics:

* Microsoft Visual Basic .NET
* ADO .NET fundamentals and syntax
* Basic Ingres commands and syntax (e.g. terminal monitor)

## CREATE THE INGRES DATABASE PROCEDURE

This database procedure will take the passed global session temporary table, will retrieve rows one row at a time, and update the "seq" column with an incrementing sequence value.

      create procedure gttproc (gtt1 set of (
      seq integer,
      tabname varchar(32),
      tabowner varchar(32),
      numpages integer)) as
      declare cnt=integer not null;
      tab=varchar(32) not null;
      own=varchar(32) not null;
      begin
      cnt=0;
      for select tabname,tabowner into :tab, :own from gtt1
         do
            cnt=:cnt+1;
            update gtt1 set seq=:cnt where tabname=:tab and tabowner=:own;
      endfor;
      end;
      \p\g

      grant execute on procedure gttproc to public ;
      \p\g
      commit ;
      \p\g

## CREATE THE VISUAL BASIC .NET APPLICATION

1. Create a new Visual Basic Windows Application project. Form1 is added to the project by default. Create a listbox and a label.

2. Add references to the Ingres .NET data provider, data provider support and Ingres data provider Visual Studio .NET developer (see Ingres 2006 Connectivity Guide - p 264-270).

3. Add the Data Provider into the toolbox (see Ingres 2006 Connectivity Guide - p 264-270).

4. Add an Ingresconnection object, an Ingrescommand object from the toolbox and supply the necessary URLconnection string info.

5. Add the following code so the global session temporary table is declared and populated, and the database procedure is executed when the form is loaded:

         static void TestDbProc(string connstring, Type type)
         {
            int recsaffected;
            string strSeq;
            string strName;

            IngresConnection conn = new IngresConnection(connstring);
            IngresCommand cmd;

            conn.Open();
         //
         //     declare the GTT with some columns from iitables, plus one extra column named "seq"
         //
            cmd = new IngresCommand(
               "declare global temporary table session.tab (seq integer,"+
               "tabname varchar(32), tabowner varchar(32), numpages integer)"+
               " on commit preserve rows with norecovery", conn);
            recsaffected = cmd.ExecuteNonQuery();
            Console.WriteLine("ExecuteNonQuery(\"declare gtt\") returned " +
            recsaffected.ToString());
         //
         //      now insert all of the rows from iitables into this GTT, setting seq to 0 for all
         //
            cmd = new IngresCommand(
               "insert into session.tab (seq,tabname,tabowner,numpages)"+
               " select 0,table_name,table_owner,number_pages from iitables", conn);
            recsaffected = cmd.ExecuteNonQuery();
            Console.WriteLine("ExecuteNonQuery(\"insert into gtt\") returned " +
            recsaffected.ToString());

         //
         //      execute the stored procedure
         //      the stored procedure allocates a sequential number to the "seq" column
         //
         //      note: the syntax "{ call gttproc(session.tab)}" is also valid
         //
            cmd = new IngresCommand(
               "{ call gttproc(gtt1 = session.tab)}", conn);
            cmd.CommandType = CommandType.Text;
            recsaffected = cmd.ExecuteNonQuery();
            Console.WriteLine("ExecuteNonQuery(\"execute proc\") returned " +
            recsaffected.ToString());
         //  
         //       retrieve the rows from the GTT - the seq column is now populated
         //  
            cmd = new IngresCommand(
                     "select seq,tabname from session.tab", conn);

               IngresDataReader reader = cmd.ExecuteReader();

               Console.Write(reader.GetName(0) + "\t");
               Console.Write(reader.GetName(1));
               Console.WriteLine();

               while (reader.Read())
               {
                     strSeq= reader.IsDBNull(0)?
                        "<none>":reader.GetInt32(0).ToString();
                     strName  = reader.IsDBNull(1)?
                        "<none>":reader.GetString(1);

                     Console.WriteLine( strSeq + "\t" + strName );
               }  // end while loop through result set

               reader.Close();

6. Build and execute the project.

How To Call an Ingres Stored Procedure in Visual C# .NET, passing a Global Session Temporary Table: Accessing Ingres Stored Procedures with VB .NET

The code for this example is here: [Example Code](https://github.com/iancr01/Ingres-Dot-Net-Examples/tree/master/IngresStoredProcedures_GTT)