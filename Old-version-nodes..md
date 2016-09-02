# Old build instructions for Standalone Engine

Node dependencies you have to install:

     closure
     closure-compiler
     closure-library
     xmldom
     xpath
     commander
     xml-mapping
 
Using npm run

     npm install closure closure-compiler closure-library xmldom xpath commander xml-mapping


In version 1.43 of the closure library there is a mistake in the file 

    closure-library/closure/bin/build/jscompiler.py 

You might need to change

    # Attempt 32-bit mode if we're <= Java 1.7
    if java_version >= 1.7:
      args += ['-d32']

to 

    # Attempt 32-bit mode if we're <= Java 1.7
    if java_version <= 1.7:
      args += ['-d32']

