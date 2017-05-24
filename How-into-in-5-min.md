## <br>Create main configuration class
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-53-34.png"/> 
<br><br><br>

## Create some entity
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-57-51.png"/><br><br>
Entities requires public empty constructor and (optional, but good to, to avoid bugs) getters and setters.
Entities could contains other Entities (then u must annotate that as <b>@Table</b> to create a table and <b>@Relation</b> to create relations between them. All fields that must be saved in database must be annotated as <b> @Column</b>, at least one field must be annotated as <b>@Id</b> which means it's primary key. Column could have default values if you initialize field in place. Also Entity could contains arrays and lists, but you must annotate them as <b>@Array</b>, arrays has fixed size, by default it's 10, but you can set size in annotation argument. If you decide to use List's, pay attention that in declaration field of list can only be type of <b>List<> or ArrayList<></b>.<br><br>
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-59-23.png"/><br><br><br>

## <br>Set up configuration
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-54-22.png"/>
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-56-59.png"/><br><br>
In configuration class, you declare tables (using <b>@Table</b> annotation) which must be created and other configuration classes. <b>@Drop</b> annotation, means that table which will contains your entity, will be deleted each time you will update database version or restart application.<br><br><br>

## <br>Create repository
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-56-00.png"/><br><br>
To get access to basic repository functionality, just create interface annotated as <b>@Repository</b> and extend <b>LightningRepository</b> class.<br><br><br><br>

## Run it!
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-23%2023-49-24.png"/><br><br>
To make it come to life, invoke <b>SQLightning.run(...)</b> method when your application start.
Than you can call repository builder wherever the app-context is in reach to create required repository and work with database as it is shown in the screenshot below. Pay attention, <b>SQLightning.run(...)</b> must be called only one time, other next calls will be ignored.<br><br>
<img src="https://raw.githubusercontent.com/henryco/SQLightning/master/howto/Screenshot%20from%202017-05-24%2000-13-27.png"/>
<br><br>
That is! You also may read about advanced features <a href="https://github.com/henryco/SQLightning/wiki/Advanced-features"> here</a> or list of all annotations <a href="https://github.com/henryco/SQLightning/wiki/List-of-annotations"> here</a>.

