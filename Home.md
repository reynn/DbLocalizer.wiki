# DbLocalizer wiki!

### Why use this?
You are a ASP.NET developer who is frustrated with cumbersome resx files or you want to be able to provide your users with the ability to quickly and easily update localizations for their customized sites.

### Project Setup
There are two options to get this library into your existing project, my goal is for this to be as easy as possible.
* Nuget: Search for DbLocalizer in the NuGet package manager or in the package manager console type Install-Package DbLocalizer.  This will do any necessary web.config transformations including setting the resource provider and adding a new connection string that you will have to update to point to the database you will be using for your new resources.
* Git: Pull this repository and include this project into your existing solution. Add a new connection string to your web.config called localizationConnectionString and modify or add a globalization tag under system.web like the following.
    <pre><code>&lt;globalization culture="auto" uiCulture="auto" resourceProviderFactoryType="DbLocalizer.DbResourceProviderFactory"/&gt;</code></pre>

### Database setup
In the SQL folder of this project there is a Database Schema.sql file that contains everything you need to get the database setup. This will create a table named dblocalizer_resources and add any necessary functions that we will call in the C# library.  If the entire script is run then it will add triggers to the base table that will cause a new child table to be created for each new resx file essentially. In a test project I setup for work this caused about 100 tables to be created in a new database, if this functionality is not desired do not allow the following things to run:
<pre><code>CREATE OR REPLACE FUNCTION resources_insert_trigger() and CREATE TRIGGER insert_resource_trigger</code></pre>
as a warning, the child tables have checks in place that can drastically reduce the amount of time queries take by up to ~50% so it is suggested to run everything.

### Getting your RESX information into your database
In a console application bring this project in through NuGet or with the source and call
<pre><code>new DbImporter().ImportProject(@"--base path--");</code></pre>
this will go through your entire project and find any resx files to import. The DbImporter constructor can take one argument for a connection string if you want to provide it here, if not it will pull from the app.config connectionstrings named localizationConnectionString. Depending on how many resx files you have this could take awhile, so you may want to run this while 

### Generating RESX files from the database
If it is desired to go back to using basic RESX files there is an exporter build in for that just run the following code:
<pre><code>new DbExporter().ExportFromDatabase(@"-- Export base path --")</code></pre> 
as with the importer the DbExporter constructor will take a connection string otherwise it tries to pull from the app.config.