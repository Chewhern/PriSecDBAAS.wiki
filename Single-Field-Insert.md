Except Select and Delete, all SQL queries need to follow stored procedure kind of approach. This will help to address on SQL Injection issue.

Web API endpoint: IPAddress/NormalSealedDHDBInsert\
Type: POST\
POST Data(In JSON): NormalDBInsertModel\
Receive Data(String)\
SQL Query, Names, plain text values will be all in Base64 format(Will be changed in future updates), while the Primary/Foreign key will be in normal String.

There're 2 modes, one is inserting values into pure lookup table and one is inserting values into a very specific non lookup table that has only 1 foreign key within that table.

SQL Query Format:
```
INSERT INTO TableName (Attribute1,Attribute2,Attribute3) VALUES (@Attribute1,@Attribute2,@ID)
OR
INSERT INTO TableName (Attribute1,Attribute2,Attribute3) VALUES (@Attribute1,@Attribute2,@FK_ID)
```


SQL Query Example:
```
INSERT INTO User (Name,Password,User_ID) VALUES (@Name,@Password,@ID)
OR
INSERT INTO User_Address (User_ID,Address) VALUES (@FK_ID,@Address)
```
@ID and @FK_ID can be anywhere within the SQL Query.

SQL Query Names:\
For example, **Name,Password,Address** are some of the query names. Maybe there's a more appropriate name but this will be the case for now.

SQL Query Values:\
These can be plaintext values encoded in Base64 or cipher text encoded in Base64. There're 2 types of value, the first type of value you need to exclude the ID value. For example, input values to only @Name,@Password,@Address. The 2nd type of value, is specifically for primary or foreign key values, these need to be plaintext encoded Base64 values.


