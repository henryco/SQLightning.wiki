## Create main configuration class
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-53-34.png"/> 
<br><br>

## Create some entity
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-57-51.png"/><br><br>
Entities requires public empty constructor and (optional, but good to, to avoid bugs) getters and setters.
Entities could contains other Entities (then u must annotate that as <b>@Table</b> to create a table and <b>@Relation</b> to create relations between them. All fields that must be saved in database must be annotated as <b> @Column</b>, at least one field must be annotated as <b>@Id</b> which means it's primary key. Column could have default values if you initialize field in place. Also Entity could contains arrays and lists, but you must annotate them as <b>@Array</b>, arrays has fixed size, by default it's 10, but you can set size in annotation argument. If you decide to use List's, pay attention that in declaration field of list can only be type of <b>List<> or ArrayList<></b>.<br><br>
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-59-23.png"/><br><br>