# Overview
As developers, it is really useful for use to understand our code coverage levels. As always the C++ ecosystem doesn't offer much in the ways of "clean" code coverage quite like other languages, but there is still a way. Leveraging a combination of gcov, and IDE tooling, a developer can get some insight into what lines of code are and are not being covered with any given run of test. 

# Assumptions
Viewing coverage is entirely dependent on what IDE tooling you use. I have documented one process with VSCode. If you choose something else, it will be up to you to figure out its integration.

# Tools
There are two pieces at play to make this work: gcov, and VS code. GCov is a GNU tool that generates code coverage reports with integration into ctest (dependency, but you should already have it). Finally, your IDE like visual studio code takes this detailed report and provides this information along side with your code. 

# Installations
I am running a Ubuntu 22.04 machine, and I already had access to gcov. Ensure you have gcov with `gcov --version`. You should use version 11.4.0 or newer. Finally, I am using a VSCode extension called Gcov Viewer by Jacques Lucke to visualize the code coverage. 

# Running code coverage
The first step is to build your targets. Navigate to your build folder and enter: 

`cmake .. -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS_DEBUG="-g -fprofile-arcs -ftest-coverage" && make`. 

Upon successful completion, we need to generate the gcov report. We need to run our tests, and generate the gcov report from them with ctest using the following command: `ctest -T Test -T Coverage`. You should see a print out of your test results followed by a blurb about line coverage. Now that this test report is generated, we can load it into our IDE by opening the command palette (`ctrl+shift+p`) and search "Gcov viewer: Reload". This will import the gcov report in a form the extension can use. From there, you should see highlighting over all tested code.

## Single test coverage
To run coverage on a singular test file, use `ctest -R <test-name>` where test-name is the name of whatever test executable you are looking to run. Make note, the -R flag means "regex match" meaning this can be a partial name, and so on.

## Additional reporting
While GCov produces a usable test report, tools like LLVM's lcov do a much better job because they stand on the shoulders of gcov. If you wanted to get html based reports that show more indepth cover coverage, line coverage, etc. reporting, all that is needed is the following:
1. install lcov with `sudo apt install lcov`
1. in your project, build your project with test coverage flags as described above, and run ctest to generate the gcov report with `ctest -T Test -T Coverage`
1. run lcov to generate detailed coverage report with `lcov -c --directory . --output-file lcov.info`
1. finally generate a user friendly html report with `genhtml lcov.info --output-directory coverage`

If you are using lcov, there is another VSCode exenstion called Coverage Gutters by "ryanluker" that can consume the html report generated and overlay coverage data ontop of your code. This is the extra nice and fancy option