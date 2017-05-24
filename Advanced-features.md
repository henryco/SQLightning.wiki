## <br>Database helper
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-24%2000-32-23.png"/><br><br>
If you need to set-up database helper behavior, you can annotate main configuration class as <b>@DBHelper</b> passing in the argument class which implements <b>DBExtraHelper</b> as it is shown below.<br><br>
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-24%2000-31-48.png"/> <br><br><br><br>

## <br>Repository: queries and custom methods implementations
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-56-00.png"/><br><br>
Lest look at default repository interface. It's absolutely empty, of course it provides basic functionality, but sometimes we need more. For this case, SQLightning provides queries and custom method implementations.
<br><br>
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-24%2000-29-26.png"/><br><br>
All methods annotated as <b>@Query</b> must returns <b>Cursor</b> object, it also may arguments annotated as <b>@Alias</b> in cases when sql-query uses method arguments in own body. Also methods annotated as <b>@Query</b> must be annotated as <b>@Read or @Write</b> to resolve which work mode of database provider use, but in most of queries like SELECT, INSERT, DELETE etc... those annotations may be omitted, because work mode will be recognized automatically.<br><br>
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-24%2000-30-41.png"/><br><br>
Methods annotated as <b>@Implementation</b> don't have restrictions on the type of returned objects and the type and number of arguments, only thing you need is to specify in the body of the annotation the class which contains declaration and definition of method has the same return type, name, and arguments types (in the same order). To avoid mistakes, I highly recommend using a separate interface for these purposes.