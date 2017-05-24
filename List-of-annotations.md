## <br>Configuration annotations
<b>@Configuration</b> - class is sqlightning configuration

<b>@Main</b> - configuration is main configuration

<b>@DBName</b> - name of configured database

<b>@DBVersion</b> - version of configured database

<b>@DBHelper</b> - configured database has custom implementation of DBExtraHelper.class

<br><br>
## Tables annotations
<b>@Column</b> - declares that field represents column in table

<b>@Id</b> - column is primary key

<b>@NotNULL</b> - column cannot be NULL

<b>@Unique</b> - column must have unique value

<b>@Relation</b> - create relation between two tables

<b>@Array</b> - create array that will be automatically joined to table that holds this array

<b>@Table</b> - create table that will store entity

<b>@Drop</b> - table or array with this annotation will be dropped each time database will be updated or application will be restarted

<b>@Entity</b> - class with that annotation will be stored in database

<br><br>
## Repository annotations 
<b>@Repository</b> - Interface that provides basic crud functionality

<b>@Query</b> - SQL query method

<b>@Alias</b> - argument with that annotation may be used in SQL query

<b>@Read</b> - set read mode on database provider

<b>@Write</b> - set write mode on database provider

<b>@Implementation</b> - method has custom implementation

 