# CLI Daddy   
A flexible terminal workshop runner framework
<p>[30 Seconds of C](https://github.com/fredsiika/30-seconds-of-c)Programming on the Command Line!</p>
---
**title:** Creating a flexible testing framework Command Line Interface built in Node.js. 
**date:** 2018-OCT-08

## High-level overview 

CLI Daddy is essentially a test-runner with a fancy terminal UI. The Workshopper package itself is largely concerned with the menu system and some of the basic command-line parsing. Much of the work for executing the exercise validation is handled by workshopper-exercise.

The best time to write docs for newbies is when you've just figured something out yourself. It gives you a unique vantage point on where things are confusing.

Node.js has a great tool for creating interactive tutorials for novice programmers called CLI Daddy. Unfortunately, it can be hard to figure out how CLI Daddy works when you're still at that newbie stage where you have the insight to offer. This post will be a brief intro to the functionality of this CLI and help you figure out how to create your own lessons, contribute to coding problems and even write your own test cases.

**More importantly,** this document will serve as a roadmap and public documentation for the team at [@30SecondsofC](https://github.com/fredsiika/30-seconds-of-c) as we build out this new project.

#### **TL;DR** Download the [Demo Workshopper](https://github.com/fredsiika/demo-workshopper) repo to get a working skeleton lesson.
---
## How CLI Daddy Works 

A workshopper lesson can have multiple exercises. Each exercise consists of a problem (e.g. get the first argument to a script and uppercase it) and the suggested solution to the problem.

The user will work on their submission in a <code>program.js</code> file in their own directory (the submission directory). When the user runs the verify command, workshopper will create two processes, one for the submission (<code>program.js</code>) and one for the solution (<code>solution.js</code>) and will pass arguments to both. It will then compare the outputs from the two processes to see whether they match.

## Basic setup
1. Add your <code>package.json</code> file, which will include the workshopper modules that you will be using, as well as any additional modules that will be used in solutions. Here's a example:
```json
{
  "name": "cli-daddy",
  "version": "1.0.4",
  "repository": {
    "type": "git",
    "url": "git://github.com/fredsiika/cli-daddy"
  },
  "license": "BSD-3-Clause",
  "bin": "./demo-workshopper.js",
  "dependencies": {
    "workshopper": "1.x",
    "workshopper-exercise": "^0.2.2",
    "workshopper-wrappedexec": "^0.1.1",
    "workshopper-boilerplate": "0.0.1",
    "hyperquest": "0.1.x",
    "hapi": "6.x.x",
    "colors-tmpl": "^1.0.0",
    "through2": "^0.4.1",
    "bl": "^0.8.0"
  },
  "scripts": {
          "daddy": "node ./cli-daddy.js",
          "daddy run test": "node ./cli-daddy.js run",
          "daddy submit": "node ./cli-daddy.js verify",
          "daddy help": "node ./cli-daddy.js help"
  }
}
```

The example in the above is pretty minimal. There are also other options that you can use, such as help and credits. You can see examples taken from a similar workshop framework [learnyounode](https://github.com/rvagg/workshopper/blob/master/package.json) which has tutorials on Node.js from the command line.
```json
{
  "name": "workshopper",
  "version": "2.7.0",
  "description": "A terminal workshop runner framework",
  "main": "./workshopper.js",
  "author": "Rod Vagg <rod@vagg.org> (https://github.com/rvagg)",
  "repository": {
    "type": "git",
    "url": "https://github.com/rvagg/workshopper.git"
  },
  "license": "MITNFA",
  "dependencies": {
    "chalk": "~0.4.0",
    "colors-tmpl": "~0.1.0",
    "i18n-core": "^1.3.2",
    "map-async": "~0.1.1",
    "mkdirp": "~0.3.5",
    "msee": "~0.1.1",
    "optimist": "~0.6.1",
    "terminal-menu": "^2.1.1",
    "visualwidth": "~0.0.1",
    "xtend": "~3.0.0"
  },
  "bugs": {
    "url": "https://github.com/rvagg/workshopper/issues"
  },
  "homepage": "https://github.com/rvagg/workshopper",
  "directories": {
    "example": "examples"
  },
  "devDependencies": {
    "workshopper-exercise": "^1.1.0"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```
2. Add your executable file (e.g. learnyounode for the Learn You Node lesson). 
When this is run, it will display the menu for your lesson. It will also be used for the **run** and **verify** commands. The filename is indicated in package.json with the <code>bin</code> key.</p>

```json
#!/usr/bin/env node

const workshopper = require('workshopper'),
      path        = require('path')

function fpath (f) {
    return path.join(__dirname, f)
}

workshopper({
    name        : 'cli-daddy',
    title       : 'CLI DADDY',
    subtitle    : '🔌 30 Seconds of C Programming on the Command Line!',
    appDir      : __dirname,
    menuItems   : [],
    exerciseDir : fpath('./exercises/');
});
```
---
**OPTIONAL:**
You may also want to run <code>npm link</code> to make <code>cli-daddy</code> available as a command executable. 
If you don't, you can still run the command using <code>node cli-daddy.js</code>.
```sh
npm link
Output:
/nfs/2018/f/fredsiika/.npm-global/bin/cli-daddy -> /nfs/2018/f/fredsiika/.npm-global/lib/node_modules/cli-daddy/demo-workshopper.js
/nfs/2018/f/fredsiika/.npm-global/lib/node_modules/cli-daddy -> /nfs/2018/f/fredsiika/Projects/demo-workshopper
```
---
3. Run <code>npm install</code> to install the <code>./node_modules</code> directory.

**NEXT**

4. Add <code>exercises/menu.json</code> file which is an array of exercise titles.
```sh
mkdir exercises
cd exercises
touch menu.json
```  
Here's an example of my <code>menu.json</code> file.
```json
[
	"Hello Daddy",
	"FLOW CONTROL",
	"FUNCTIONS",
	"ARRAYS",
	"C POINTERS",
	"STRUCTURE AND FILE",
	"ADDITIONAL RESOURCES"
]
```

5. Add a skeleton for an exercise. Each exercise in the menu will have a corresponding directory, which is a lowercase version of the name in the menu.

You can automatically use the menu to generate the exercise files by running:
```sh
node_modules/workshopper/bin/makews.js exercises/menu.json
Output:
/nfs/2018/f/fredsiika/Projects/demo-workshopper/exercises/menu.json /nfs/2018/f/frsiika/Projects/demo-workshopper/exercises
Making Hello Daddy ...
Making FLOW CONTROL ...
Making FUNCTIONS ...
Making ARRAYS ...
Making C POINTERS ...
Making STRUCTURE AND FILE ...
Making ADDITIONAL RESOURCES ...
```
<script src="https://gist.github.com/linclark/2626ed3e3de7a870edcc.js"></script>
Or you can create the empty files in the <code>exercise</code> directory manually:
  <div class="tree well">
      <ul>
          <li class="parent_li"><span>test_exercise</span>
              <ul>
                  <li><span><i class="icon-folder-open"></i>solution</span>
                      <ul>
                          <li><span>solution.js</span></li>
                      </ul>
                  </li>
                  <li><span>exercise.js</span></li>
                  <li><span>problem.md</span></li>
              </ul>
          </li>
      </ul>
  </div>
6. Run your lesson with <code>node cli-daddy.js</code>. 
You should get a menu like the following.
      <img src="/images/blog/2014/demo-workshopper-menu.png" />
    
## Figure out your solution
I like to start each of my workshopper excercises by figuring out what solution I want the learner to find. 
For example, here's a solution from the makemehapi lesson:

<script src="http://gist-it.appspot.com/github/linclark/demo-workshopper/blob/master/exercises/test_exercise/solution/solution.js"></script>
```js
var Hapi = require('hapi');
var path = require('path');

var server = Hapi.createServer('localhost', Number(process.argv[2] || 8080));
server.route({
    method: 'GET',
    path: '/',
    handler: {
        file: path.join(__dirname, '/index.html')
    }
});
server.start();
```
Put your solution in the <code>solution/solution.js</code> file.

<p>In the example above, there is another file which is required for the solution to work, <code>index.html</code>. Because the path uses <code>__dirname</code>, the server is going to be looking for the file in the same directory as the currently running script (solution.js when running the solution, program.js when running the submission).</p>

## Get it running
In order to actually run this code from demo-workshopper.js, we need to add code to exercise.js. For the most part, you can simply copy exercise.js from one exercise to another. The two parts that are likely to vary between exercises are the setup and processing.

I'm not going to include the full code here, but you can see it in the <a href="https://github.com/linclark/demo-workshopper/blob/master/exercises/test_exercise/exercise.js">exercise.js</a> file.</p>

### addSetup
- Set up dependencies
```js
var through2 = require('through2');
var hyperquest = require('hyperquest');
var bl = require('bl');
var exercise = require('workshopper-exercise')();
var filecheck = require('workshopper-exercise/filecheck');
var execute = require('workshopper-exercise/execute');
var comparestdout = require('workshopper-exercise/comparestdout');
```
In the setup callback, you can add arguments to be passed to the solution and submission processes. 
For example, because we're testing the output of the servers that the submission and solution are creating, we will need a port for each of these servers to listen on. 
```js
// the output will be long lines so make the comparison take that into account
exercise.longCompareOutput = true;

// checks that the submission file actually exists
exercise = filecheck(exercise);

// execute the solution and submission in parallel with spawn()
exercise = execute(exercise);
```
- We generate two ports. 
```js
function rndport() {
    return 1024 + Math.floor(Math.random() * 64511);
}
```
- Add one to each of the arguments arrays, <code>this.submissionArgs</code>, and <code>this.solutionArgs.</code>
```js 
// set up the data file to be passed to the submission
exercise.addSetup(function (mode, callback) {

    this.submissionPort = rndport();
    this.solutionPort = this.submissionPort + 1;

    this.submissionArgs = [this.submissionPort];
    this.solutionArgs = [this.solutionPort];

    process.nextTick(callback);
});
```
You'll see that in the solution, we use this argument in the call to createServer.

<script src="http://gist-it.appspot.com/github/linclark/demo-workshopper/blob/master/exercises/test_exercise/exercise.js?slice=22:32"></script>

You also might want to add other steps to this setup process. 
For example, in the proxies exercise for makemehapi, a third server is created so that both the submission and solution servers can proxy to it.

### addProcessor
The processor tells workshopper how to test the solution. Sometimes just getting the output of a script is good enough, in which case you don't need to add a processor. However, there are many times that you need to do something else to really test.

In the example of the Hapi server, we need to run requests against a particular URL to see what the response is. The processor in the example below does that
<script src="http://gist-it.appspot.com/github/linclark/demo-workshopper/blob/master/exercises/test_exercise/exercise.js?slice=35:83"></script>

Once you've added your setup and processor, you can try running your solution to make sure that it gives you the expected output. You should also try copying the solution files to another directory and running the verify command.

## Flesh out your problem description
Now that you have your solution in place, **you need to write a problem description that will help guide people to getting to that solution.**