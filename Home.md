# DbLocalizer wiki!

### Why use this?
You are a ASP.NET developer who is frustrated with cumbersome resx files or you want to be able to provide your users with the ability to quickly and easily update localizations for their customized sites.

### Project Setup
There are two options to get this library into your existing project, my goal is for this to be as easy as possible.
* Nuget: Search for DbLocalizer in the NuGet package manager or in the package manager console type Install-Package DbLocalizer.  This will do any necessary web.config transformations including setting the resource provider and adding a new connection string that you will have to update to point to the database you will be using for your new resources.
* Git: Pull this repository and include this project into your existing solution. Add a new connection string to your web.config called localizationConnectionString and modify or add a globalization tag under system.web like the following.
    <pre><code>&lt;globalization culture="auto" uiCulture="auto" resourceProviderFactoryType="DbLocalizer.DbResourceProviderFactory"/&gt;</code></pre>

### Database setup
In the SQL folder of this project there is a Database Schema.sql file that contains everything you need to get the database setup.  It starts by adding a table named resources

### Getting your RESX information into your database