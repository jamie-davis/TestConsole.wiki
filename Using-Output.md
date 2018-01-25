The features of the console are delivered using the ```Output``` object, which provides a number of methods for producing output, and the ```Report``` property which assembles all of the output into a string.

The intention of writing this library was to provide an easy way for unit tests to nicely format large amounts of text that could be fed to [ApprovalTests](http://approvaltests.com/).

Here's an example:

```
    [Test]
    public void DemonstrateWhatIMean()
    {
        //Arrange
        var output = new Output();
        var cut = new CoolClassBeingTested();

        //Act
        cut.DoSomethingCool();

        //Assert
        output.WrapLine("Results of test:");
        ... write a lot of information about the state of the class under test...
        Approvals.Verify(output.Report);
    }
```

#### Displaying Text
```Output``` supports ```Write``` and ```WriteLine``` functionality, which acts like the static ```Console``` object methods of the same name. In addition, ```Output``` also provides word wrapping based on the buffer width through ```Wrap``` and ```WrapLine```.

#### Tabular data
```Output``` is able to automatically format data in columns. For example:

    var data = Enumerable.Range(0, 10)
        .Select(i => new { Value = i, Squared = i * i, String = new string('I', i)});
    output.FormatTable(data);

Which emits:	

	      Value     Squared String
	----------- ----------- ---------
	          0           0
	          1           1 I
	          2           4 II
	          3           9 III
	          4          16 IIII
	          5          25 IIIII
	          6          36 IIIIII
	          7          49 IIIIIII
	          8          64 IIIIIIII
	          9          81 IIIIIIIII

```FormatTable``` can do this automatically with any ```IEnumerable```. It has built in support for certain types, and will use the ```ToString()``` output for the rest.

Columns are sized automatically by examining the data and attempting to work out the best fit given the width of the buffer. Long strings will be wrapped onto multiple lines if they will not fit the width. Generally this process works well, but when the buffer is too narrow, ```Output``` has to resort to "stacking" columns vertically, which looks like this:
	
	Value    Value2 Value3
	----- --------- ------
	    0         0      0 Value4:         0
	                       Value5:         0
	                       Squared:        0
	                       String:
	    1         1      1 Value4:         1
	                       Value5:         1
	                       Squared:        1
	                       String:         I
	    2         2      2 Value4:         2
	                       Value5:         2
	                       Squared:        4
	                       String:        II
	    3         3      3 Value4:         3
	                       Value5:         3
	                       Squared:        9
	                       String:       III
	    4         4      4 Value4:         4
	                       Value5:         4
	                       Squared:       16
	                       String:      IIII
	    5         5      5 Value4:         5
	                       Value5:         5
	                       Squared:       25
	                       String:     IIIII
	    6         6      6 Value4:         6
	                       Value5:         6
	                       Squared:       36
	                       String:    IIIIII
	    7         7      7 Value4:         7
	                       Value5:         7
	                       Squared:       49
	                       String:   IIIIIII
	    8         8      8 Value4:         8
	                       Value5:         8
	                       Squared:       64
	                       String:  IIIIIIII
	    9         9      9 Value4:         9
	                       Value5:         9
	                       Squared:       81
	                       String: IIIIIIIII

In this example, ```Output``` has been unable to fit the data in columns. The first 3 columns are formatted normally, but the rest of the data has been stacked in the last column.

Automatic formatting is all well and good, but if you need more control, you can use [[AsReport|as-report]].
