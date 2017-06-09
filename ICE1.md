some of the difference between python 2 and python 3:
1.**Print** statement in python 2 version is replaced with **Print()** function in python 3.
python 2: print "The answer is", 2*2
python 3: print("The answer is", 2*2)

**python 2**: print x,           # Trailing comma suppresses newline
**python 3**: print(x, end=" ")  # Appends a space instead of a newline

**python 2**: print              # Prints a newline
**python 3**: print()            # You must call the function!

**python 2**: print >>sys.stderr, "fatal error"
**python 3**: print("fatal error", file=sys.stderr)

**python 2**: print (x, y)       # prints repr((x, y))
**python 3**: print((x, y))      # Not the same as print(x, y)!
2.**Integer Division** 
**python 2**
3 / 2 = 1
3 // 2 = 1
3 / 2.0 = 1.5
3 // 2.0 = 1.0
**python 3**
3 / 2 = 1.5
3 // 2 = 1
3 / 2.0 = 1.5
3 // 2.0 = 1.0
Python 3.0 has simplified the rules for ordering comparisons:
