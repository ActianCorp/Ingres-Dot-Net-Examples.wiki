# How To Use the IngresDataReader Against an Ingres Stored Procedure in Visual Basic .NET

## SUMMARY

This step-by-step article uses the IngresDataReader object to retrieve data from an Ingres stored procedure.

## REQUIREMENTS

The following list outlines the recommended hardware and software that you need:
•    PC/Laptop running Microsoft Windows
•    Microsoft Visual Studio .NET
•    Ingres / Actian X
This article assumes that you are familiar with the following topics:
•    Microsoft Visual Basic .NET
•    ADO.NET fundamentals and syntax
•    Basic Ingres commands and syntax (e.g. terminal monitor)

## CREATE AND POPULATE THE INGRES TABLES

The tables used in this example are based on tables in the Ingres ABFDEMO database. If you have not created the ABFDEMO database, you may create a test database and populate the database using a small subset of data from that example database with the following command:

    create table dependents(
        name varchar(20) not null not default,
        depname varchar(15) not null not default,
        birth Ingresdate not null not default
    )
    with noduplicates,
        nojournaling,
        page_size = 8192,
        location = (ii_database),
        security_audit=(table,norow)
    ;
    \p\g
    modify dependents to btree on
        name,
        depname
    with nonleaffill = 80,
        leaffill = 70,
        fillfactor = 80,
        extend = 16,
        page_size = 8192 ;
    commit ;
    \p\g
    create table emp(
        name varchar(20) not null not default,
        title varchar(15) not null default ' ',
        hourly_rate money not null default 0,
        manager varchar(20)
    )
    with noduplicates,
    nojournaling,
        page_size = 8192,
    location = (ii_database),
    security_audit=(table,norow)
    ;
    \p\g
    modify emp to btree on
        name
    with nonleaffill = 80,
        leaffill = 70,
        fillfactor = 80,
        extend = 16,
        page_size = 8192
    ; commit ;
    \p\g
    /* insert some test data */
    insert into emp
    (name, title, hourly_rate, manager)
    Values
    ('Alcot, Scott','Sr Programmer',50.00,'Wolfe, Neal');
    insert into emp
    (name, title, hourly_rate, manager)
    Values
    ('Applegate, Donald','Analyst',51.00,'Wolfe, Neal');
    insert into emp
    (name, title, hourly_rate, manager)
    Values
    ('Bee, Charles','Sr Programmer',43.00,'Fielding, Wallace');
    insert into emp
    (name, title, hourly_rate, manager)
    Values
    ('Belter, Kris','Programmer',33.00,'Alcott, Scott') ;
    insert into dependents
    (name, depname, birth )
    values
    ('Alcott, Scott','Deborah','05-may-1986') ;
    insert into dependents
    (name, depname, birth )
    values
    ('Alcott, Scott','Jason','08-jan-1971') ;
    insert into dependents
    (name, depname, birth )
    values
    ('Bee, Charles','Chester','24-aug-1981') ;
    insert into dependents
    (name, depname, birth )
    values
    ('Bee, Charles','Tom','10-jun-1983') ;
    insert into dependents
    (name, depname, birth )
    values
    ('Belter, Kris','Alfred','26-sep-1988') ;
    insert into dependents
    (name, depname, birth )
    values
    ('Belter, Kris','Janet','16-sep-1985') ;
    insert into dependents
    (name, depname, birth )
    values
    ('Belter, Kris','Jennifer','08-jun-1988') ;
    \p\g

## CREATE THE INGRES DATABASE PROCEDURE

This database procedure will return zero or more rows and accept a parameter as input. If no input parameter is given the default is to retrieve all matching rows from the two tables. When this database procedure is executed it updates the errlog.log file with a message.

    create procedure rpp_proc  ( n_name=VARCHAR(20) not null)
    result row ( VARCHAR(20) ,VARCHAR(15), VARCHAR(9) , DECIMAL(4,0) )
    as
    declare
    NAME VARCHAR(20);
    TITLE VARCHAR(15);
    DEPNAME VARCHAR(9) ;
    HOURLY_RATE DECIMAL(4,0) ;
    begin
    message 'START' with destination = (ERROR_LOG);
    IF n_name <> ''
    THEN
    for  select e.name  , e.title , d.depname , e.hourly_rate
    into         :NAME , :TITLE , :DEPNAME , :HOURLY_RATE
    from emp e , dependents d
    where e.name  = d.name
            AND e.name = :n_name
    do
            message 'PARAMETER PASSED IN' with destination = (ERROR_LOG);
            return row (:NAME , :TITLE , :DEPNAME , :HOURLY_RATE  );

    endfor;
    ELSE
    for
    select e.name  , e.title , d.depname , e.hourly_rate
    into         :NAME , :TITLE , :DEPNAME , :HOURLY_RATE
    from emp e , dependents d
    where e.name  = d.name
    do
            message 'NO PARAMETER' with destination = (ERROR_LOG);
        return row ( :NAME , :TITLE , :DEPNAME , :HOURLY_RATE );
    endfor;
    endif ;
    end  ; /* of dbproc */
    commit ;
    \p\g

    grant execute on procedure rpp_proc to public ;
    \p\g
    commit ;
    \p\g

## CREATE THE VISUAL BASIC .NET APPLICATION

1. Create a new Visual Basic Windows Application project. Form1 is added to the project by default. Create a listbox and a label.

2. Add references to the Ingres .NET data provider, data provider support and Ingres data provider Visual Studio .NET developer (see Ingres 2006 Connectivity Guide - p 264-270).

3. Add the Data Provider into the toolbox (see Ingres 2006 Connectivity Guide - p 264-270).

4. Add an Ingresconnection object, an Ingrescommand object from the toolbox and supply the necessary URLconnection string info.

5. Add the following code so the database procedure is executed when the form is loaded:

        Private Sub Form1_Load(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles MyBase.Load

            Label1.Text = "Using the IngresDataReader object to retrieve data from an Ingres stored procedure"
            Dim x As Exception
            IngresConnection1.Open()
            IngresCommand1.Connection = IngresConnection1
            IngresCommand1.CommandText = "rpp_proc"
            IngresCommand1.CommandType = Data.CommandType.StoredProcedure
            ' pass in a parameter to the row producing procedure
            IngresCommand1.Parameters.Add(New Ingres.Client.IngresParameter("n_name", Ingres.Client.IngresType.VarChar)).Value = "Alcott, Scott"
            ' uncomment the line below and comment the line above to execute the dbproc to retrieve all matching data

            'IngresCommand1.Parameters.Add(New Ingres.Client.IngresParameter("n_name", Ingres.Client.IngresType.VarChar)).Value = ""
            Dim rdr As Ingres.Client.IngresDataReader

            Try
                rdr = IngresCommand1.ExecuteReader()
                While (rdr.Read())
                    'do something with the data -
                    'I just display them in the list box
                    ListBox1.Items.Add(rdr.GetString(0) + ", " + rdr.GetString(1) + ", " + rdr.GetString(2) + ", $" + rdr.GetDecimal(3).ToString())
                End While
                rdr.Close()
            Catch x
                MessageBox.Show(x.Message.ToString)
            Finally
                IngresConnection1.Close()
            End Try
        End Sub

6. Build and execute the project.

How To Use the IngresDataReader Against an Ingres Stored Procedure in Visual Basic .NET: Accessing Ingres Stored Procedures with VB .Net

The code for this example is here: [Example Code](https://github.com/iancr01/Ingres-Dot-Net-Examples/tree/master/IngresStoredProcedures)
