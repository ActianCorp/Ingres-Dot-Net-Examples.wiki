# DOT NET Examples

The following code samples demonstrate use of the Ingres .NET Data Provider.

## Contents

1. Demo Applications
2. Connections
3. Executing Queries
4. DataSet
5. IngresStoredProcedures

## Demo Applications

| .NET Program Examples        |    Description |
| ---------------------------- |-------------|
|[Frequent Flyer Demo](https://github.com/iancr01/Ingres-Dot-Net-Examples/tree/master/IngresDemoApp_win)           |     The initial implementation of the Frequent Flyer Demo was in Csharp. The CsharpFrequent Flyer application is a standalone Windows desktop application that uses System.Windows.* APIs that come with Windows OS for its GUI components and makes direct SQL queries to Ingres .NET DataProvider. It doesn't require any external libraries. Obviously, this application only runs on Windows. This application is provided under the demo directory of an Ingres installation if the .NET Data Provider and the demodb is installed.|

## Connections

|.NET Program Examples |    Description |
| ---------------------------- |-------------|
| [.NET - Connect to a database as current user](https://github.com/iancr01/Ingres-Dot-Net-Examples/wiki/Connect-to-a-Database-as-Current-User) |   This simple example shows how to connect to Ingres using the Ingres .NET Data Provider. The connection string defaults to Port=II7 and to the current user credentials.|
| [.NET Provider for ODBC - Insert Strings into Varchar](https://github.com/iancr01/Ingres-Dot-Net-Examples/blob/master/Connections/IngresODBC_Insert.cs) |    The String data type in .NET applications is Unicode based (UTF-16 encoding). This .NET Data Provider for ODBC (ODBC.NET) C# sample program demonstrates how to INSERT Strings into an Ingres varchar datatype. |

## Executing Queries

|.NET Program Examples | Description |
| ---------------------------- |-------------|
| [.NET - DataReader](https://github.com/iancr01/Ingres-Dot-Net-Examples/wiki/DataReader) |    This simple example shows how to access a stream of Ingres data using the IngresDataReader class of the Ingres .NET Data Provider.|
| [.NET - EnlistTransaction and TransactionScope](https://github.com/iancr01/Ingres-Dot-Net-Examples/blob/master/ExecutingQueries/EnlistTransaction_TransactionScope.cs) |    IngresConnection's EnlistTransaction( ) method enables the Ingres .NET Data Provider to interface to an explicit transaction programming model using the .NET Transaction class or to an implicit transaction programming model using the .NET TransactionScope class. The example demonstrates a coordinated commit between two databases within a distributed transaction. This support is in Ingres 9.3 and later. |
| [Using the new Ingres 10 Boolean Data Type with .NET](https://github.com/iancr01/Ingres-Dot-Net-Examples/blob/master/ExecutingQueries/DotNETBooleanTestProgram.cs) |    A sample C# program that displays usage of the new Ingres 10 Boolean Data Type with .NET. |

## DataSet

|.NET Program Examples | Description |
| ---------------------------- |-------------|
| [.NET - DataSet](https://github.com/iancr01/Ingres-Dot-Net-Examples/tree/master/DataSet) | This simple example shows how to access Ingres data and fill a DataSet using the IngresDataAdapter class of the Ingres .NET Data Provider. |

## IngresStoredProcedures

|.NET Program Examples | Description |
| ---------------------------- |-------------|
|[.NET - IngresStoredProcedures](https://github.com/iancr01/Ingres-Dot-Net-Examples/wiki/IngresStoredProcedures) | This step-by-step article uses VB .NET and the IngresDataReader object to retrieve data from an Ingres stored procedure.|
|[.NET - IngresStoredProcedures - Parameters](https://github.com/iancr01/Ingres-Dot-Net-Examples/wiki/IngresStoredProcedures_Parameters) | This C# code fragment calls an Ingres stored procedure with Input and InputOutput parameters.|
|[.NET - IngresStoredProcedures - ReturnValue](https://github.com/iancr01/Ingres-Dot-Net-Examples/wiki/IngresStoredProcedures_ReturnValue) | This C# code fragment calls an Ingres stored procedure with ReturnValue, Input, and InputOutput parameters.|
|[.NET - IngresStoredProcedures - Global Session Temporary Table](https://github.com/iancr01/Ingres-Dot-Net-Examples/wiki/IngresStoredProcedures_GTT) | This C# code fragment calls an Ingres stored procedure passing a session temporary table. The code then retrieves data from the table to verify that the stored procedure executed successfully.|
|[.NET - IngresStoredProcedures - InfoMessageEventHandler](https://github.com/iancr01/Ingres-Dot-Net-Examples/wiki/IngresStoredProcedures_InfoMessageEventHandler) | This C# program accesses the MESSAGE data returned by an Ingres stored procedure. The data provider uses the IngresInfoMessageEventHandler to access the returned string and code. |