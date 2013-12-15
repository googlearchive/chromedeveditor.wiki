### Prerequisites

Spark is based on [Dart](https://www.dartlang.org/) - a new object-oriented programming language for writing scalable web apps and reusable libraries. You must install [Dart SDK](http://www.dartlang.org/tools/sdk/) in order to build and run Spark. One easy way to do that is to install [Dart Editor](https://www.dartlang.org/tools/editor/), which is an excellent open-source IDE for editing, debugging, and running web applications based on Dart/HTML/CSS.

##### Windows:

On Windows, we use the [7zip](http://www.7-zip.org/download.html) utility for archiving Spark (see below). That step is optional, but if you want to run it, you should install 7zip and add its installation directory (the default is "C:\Program Files\7-Zip") to your PATH environment variable.

### Build / Deploy

##### Linux and Mac:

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

##### Windows:
 * Use the `.\grind.cmd` batch file instead of the `grind` script. The build targets become, respectively, `./grind.cmd deploy` and `.grind.cmd deploy-test`.

### Archive (optional)

##### Linux and Mac:

The `./grind archive` command will run the `deploy` step, and archive the results into `dist/spark.zip`.

##### Windows:

The `.\grind.cmd archive` command will run the `deploy` step, and archive the results into `dist/spark.zip`.
