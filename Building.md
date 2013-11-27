## grind deploy / deploy-test

Building is done using the `./grind` script. We have two main build targets, `./grind deploy` and `./grind deploy-test`.

For the `deploy` target:

 * a full copy of the app is made to `build/deploy`
 * a polymer deploy step is run on that copy, with the output going into `build/deploy-out`
 * dart2js is run on the results
 * a fully polymerized, JavaScript compiled version of the app is available in `build/deploy-out`

Similarly for the `deploy-test` target:
 * app copied into `build/deploy-test`
 * polymer deployed, and dart2js compiled, into `build/deploy-test-out`
 * that version of the app has our tests compiled in, and can test itself

Build for Windows.
 * Use `.\grind.cmd` batch file. `./grind.cmd deploy` and `.grind.cmd deploy-test`.


## Archive

The `./grind archive` task will run a `deploy`, and archive the results into `dist/spark.zip`.

For Windows.
 * We use 7zip to make a zip file. Install [7zip](http://www.7-zip.org/download.html) first.
 * Set 7zip directory(probably C:\Program Files\7-Zip by default) to PATH environment variable. 
 * run `.\grind.cmd archive`.