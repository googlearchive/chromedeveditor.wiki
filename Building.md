## New to Dart?
 * `Spark` entirely works with `Dart`. You might want to install [Dart SDK](https://www.dartlang.org/tools/sdk/) first. 

## Build / Deploy

#### Linux and Mac:

Building is done using the `./grind` script. We have two main build targets, `./grind deploy` and `./grind deploy-test`.

For the `deploy` target:

 * A full copy of the app is made to `build/deploy`
 * A polymer deploy step is run on that copy, with the output going into `build/deploy-out`
 * `dart2js` is run on the results.
 * A fully polymerized, JavaScript compiled version of the app is available in `build/deploy-out`

Similarly for the `deploy-test` target:

 * App copied into `build/deploy-test`
 * Polymer deployed, and dart2js compiled, into `build/deploy-test-out`
 * That version of the app has our tests compiled in, and can test itself.

#### Windows:
 * Use the `.\grind.cmd` batch file instead of the `grind` script. The build targets become, respectively, `./grind.cmd deploy` and `.grind.cmd deploy-test`.

## Archive

#### Linux and Mac:

The `./grind archive` task will run a `deploy`, and archive the results into `dist/spark.zip`.

#### Windows:

 * We use 7zip to make a zip file. Install [7zip](http://www.7-zip.org/download.html) first.
 * Add 7zip installation directory (probably "C:\Program Files\7-Zip" by default) to your PATH environment variable.
 * Run `.\grind.cmd archive`.