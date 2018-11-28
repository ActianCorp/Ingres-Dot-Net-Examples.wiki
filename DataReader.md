# DataReader

This simple example shows how to access a stream of Ingres data using the IngresDataReader class of the Ingres .NET Data Provider. The code opens a connection, executes a SQL query, writes the column headers, loops through the result set, writes the columns for each row in the result set, closes the IngresDataReader, and closes the connection (implicitly by the ```using(IngresConnection)``` construct).

See code [here](https://github.com/iancr01/Ingres-Dot-Net-Examples/blob/master/ExecutingQueries/IngresDataReader_Example.cs).