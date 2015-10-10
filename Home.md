FlatMapper
==========

FlatMapper is a library to import and export data from and to plain text files.

Plain text files are still very widely used on legacy systems and a favorite format for Human-to-System interface. This project was born from a need to read and write data from plain text files. I needed a lightweight module that would do just that, no extra needless weight. Since most of the libraries that I found at the time were either code intrusive, or had extra dependencies, I decided to write my own.

Since the project that originated this library, I already used it again on 2 other projects.

## Key Features

+ It supports character delimited and fixed length files
+ Non intrusive - You don't have to change your code
+ No external Dependencies
+ Simple to use
+ Iterative reads - Doesn't need to load the entire file into memory
+ Multi-line support - Only on character delimited and quoted
+ Nullables support
+ Fluent Interface
+ Per line Error handling

## How to use

Before we start reading or writing from files, we need to specify the layout of the file. We only need to do this once.
Imagine the following scenario. We need to read and write from text files to and from this class:

    public class TestObject
    {
        public int Id { get; set; }
        public string Description { get; set; }
        public int? NullableInt { get; set; }
    }

In the following sections, you'll find out how to setup the file layout with both fixed length and character delimited.

### Fixed Length Layout

    var layout = new Layout<TestObject>.FixedLengthLayout()
					.HeaderLines(1)
					.WithMember(o => o.Id, set => set.WithLenght(5).WithLeftPadding('0'))
					.WithMember(o => o.Description, set => set.WithLenght(25).WithRightPadding(' '))
					.WithMember(o => o.NullableInt, set => set.WithLenght(5).AllowNull("=Null").WithLeftPadding('0'));
    

### Delimited Layout

    var layout = new Layout<TestObject>.DelimitedLayout()
		            .WithDelimiter(";")
		            .WithQuote("\"")
					.HeaderLines(1)
		            .WithMember(o => o.Id, set => set.WithLenght(5).WithLeftPadding('0'))
		            .WithMember(o => o.Description, set => set.WithLenght(25).WithRightPadding(' '))
		            .WithMember(o => o.NullableInt, set => set.WithLenght(5).AllowNull("=Null").WithLeftPadding('0'));

With this setup is also possible to have multi-line fields, as long they are Quoted.

### Reading and Writing

The reading is interactive, meaning that only when a new item is requested, the data will be read. This helps avoiding reading the entire file into memory and only then parsing the data. Data is parsed on demand.

This library connects into the `Stream` class of the core framework. This way, don't have restrictions in the encoding and it's outside the scope of the library to free any resource.

    //Reading data
    using (var fileStream = File.OpenRead("c:\temp\data.txt"))
    {
        var flatfile = new FlatFile<TestObject>(layout, fileStream);
        foreach(var objectInstance in flatfile.Read())
        {
            //Do Somethig....
        }
    }
    
    //Writing data
    using (var fileStream = File.OpenWrite("c:\temp\data.txt"))
    {
        var flatfile = new FlatFile<TestObject>(layout, fileStream)
        flatfile.Write(listOfObjects);
    }

### Error Handling

