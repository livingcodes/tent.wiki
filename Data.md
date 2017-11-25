# Data

The basic workflow would be
1. Writes sql to generate a table
2. Writes c# class with property names that match column names
3. Use Tent's data access when building website
4. Use Tent's scaffolding to generate edit screens (does not exist yet)

## Content Type

A content type is a combination of a database table to store the content and a c# class to use for website logic.

So if you wanted to create a content type for a blog "Post", do this.

Create a sql **table** like you would normally:
```
CREATE TABLE Posts (
  Id INT PRIMARY KEY IDENTITY(1, 1),
  Html VARCHAR(MAX) NOT NULL
)
```

Create a class like you normally would:
```
class Post {
  public int Id { get; set; }
  public string Html { get; set; }
}
```

If you name the property name and the column name the same, then Tent can provide most of the data access that you will need.

Create an instance of Database
```
var db = new Database(connectionString);
```

sproc
```
var postList = db.Sproc("GetPostByTitle")
  .Parameter("@Title", title)
  .Select<Post>();
```

crud
```
var post = db.Select<Post>(id);
post.Html = "new content";
db.Update(post);
```

inline
```
var postList = db.Select<Post>("SELECT TOP 5 * FROM Posts ORDER BY Id DESC");
```

cache
```
var post = db
   .Cache(key)
   .SelectOne<Post>("SELECT TOP 1 * FROM Posts");
```

Tent assumes 
* Microsoft SQL Server is the database
* Id column is named "Id" for crud

## Scaffolding

I haven't got this far yet