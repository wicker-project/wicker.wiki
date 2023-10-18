# Overview
I want to build a custom logger for logging in c++. This logger is an application internal logger and not a wider logging service. It’s function is to log leveled messes to one or more targets. These logging targets can be many things, like local files and string streams, all while maintaining POSIX compliance, and high efficiency performance

# Goals
## User simplicity
For any user familiar with a feature rich logger like log4, python.logging, .net logging this should feel familiar. The difference here (besides the language) is that all the functionality is posix compliant and built in a specific way to allow its use in future wicker efforts.

## Scalability
The logger should scale easily to high output needs, and multiple concurrent inputs. This means the logger needs to be efficient, and multi-threaded. 

## Compliance
This tool should be written to be POSIX compliant, memory safe, and efficient. This will help its adoption into future tooling down the road

# Features
## Multiple loggers
Logging should be able to group messages within given "logger" contexts. These loggers are global names to use (with a default as "default") to provide context and scoping for reports. Each logger will act as its own entity and have its own set of targets. Loggers can also define a log-level mask that effects all of its internal targets, and effectively scopes the log contexts. This should likely leverage the [Filter](##Filters) mechanic.

A log mask is a statement of what message level will be reported on that channel. This is an inclusive statement of the stated level, and higher messages. as an example, an "info" mask will allow info, warn, and error messages. If no mask is given directly to a target, the target should inherit its parent's mask. If logger itself has not been given a mask, the default will be "all".

### Cards
#### Logging service singleton
As a developer, I want to be able to reference logging in any point of a code base, and with a few dependencies as possible. I need a logging system that:
* Acts as a singleton logging service (only one log service can exist)
* This single log service can be referenced from disparate code locations
* The service ensures thread safe access, and is designed with multi-threaded high throughput in mind

#### Multiple active loggers
As a developer, I will want to separate some logging concerns from other within an application run. I should be able to specify what logger I am wanting to use, and be able to build up logging behaviors targeting that specific logger.
* Allow service to contain more than one logger at a time
* Loggers are referenced by name, and use "" (empty string) as default name
* Logging service will ensure uniqueness of logger name before adding a new logger

----
## Multiple Targets
The logger should be able to support many different logging targets for any given logger. A logging target should be limited to both local files and output streams for this initial approach. Special attention needs to be paid here to once again ensure posix compliance. A logger should be able to have one or more of each of these types as needed. Each target within a logger should share the logger's name and context

### Stories
#### Logging to stream targets
As a developer, I will want to see log messages printed to console. This can be generalized to developing logs for string streams as a whole. Logging to streams should allow:
* User should be able to  specify stream target to log to (likely as pointer or reference)
* Stream should allow for multi-threaded access

#### Logging to local file targets
As a developer, I will want to log messages not only to a stream like cout, but also to a file for later review. Storing to a file should allow:
* User to specify file with an absolute path (relative paths are not within this scope)
* The destination file should be creating if it doesn't already exist
* The user should be able to specify one of following behaviors, "overwrite-existing", "append-back", "append front", and "increment"
	* overwite should delete all log data at the destination file and create a new one for the given run
	* append-back should retain all log data at the destination file and add this run's data to the **end of the file**
	* append-front should retain all log data at the destination file and add this run's data to the **front of the file**
	* increment should change the log destination to be the next available increment name of the given "base destination name". an example would be saving to log5.txt because 5 other log instances exist, as log.txt, log1.txt, log2.txt, log3.txt, log4.txt
	* Default behavior is to overwrite existing data
* 

NOTE: There is a possibility that both of these options (stream targets and file targets) can be done with a single logging target. If that is the case, that is the ideal solution, and we can seek target diversification at a later time. Still keep in mind the general architectural need for multiple target types in designing the feature

#### Verify logging to multiple targets
As a developer, there are times when I want to log to multiple files, multiple streams, and even a combination of multiple files and multiple streams. I need the logging service to allow this behavior by:
* Logging service should allow arbitrary number of loggers of any logging type
* Unit tests demonstrate multiple logger targets of each type are working in unison

----
## Static file configuration
Logging should be configurable from a non-source code means. The logger will support a config format that specifies all aspects of the logging system for the given application context. This config file will be a simple white space enabled .cfg format with a key-value match sequence 

**I Think this feature set needs to be refined further once we get more logging features done and dusted**
### Stories
#### Spike - investigate parsing approaches
#### Architect feature sets


----
## Log leveling
The logging levels I want to leverage are the 6 standard levels used in most logging applications (all, trace, debug, info, warn, error)

### Stories
**Log level masking** - As a developer, I want to supply a "level of concern" metric with my message to inform a logger how to contextualize the message. Along with this leveling, I want my [loggers](## Multiple loggers) and [targets](## Multiple Targets) to be able to [filter](###Filters) these messages by that logging level.

*COAS:*
* These 7 levels are supported in order (all, trace, debug, info, warn, error, fatal)
* Common filter created to filter report based on log level. If a level of info is specified, the levels of "info", "warn", "error", and "fatal" will be allowed, while "trace", and "debug" will not be.

*Dependencies:*
* Filters need to be developed

----
## Filters
Python has a really neat logging feature, where logs can have behavioral modifications based on given filters. The python approach is for filters to be a generic mechanism (strategy pattern) that allows the user to create any specific type of filter they want. While we want to do the same, it would be really nice to also create some prebuilt filters that do common tasks. The first one I can think of is **handling repeat log messages**.


### Stories
#### Filter repeat messages
As a developer, I will want to log certain message only once within an application run. One use case I can foresee is an entry that occurs every time some required data (like an image) is not found. While the lookup protocol may try this 100 times before failing critically, I only want to log it once, and not pollute the log with a ton of instances of the same message. In this case. I would want to see:
*COAS:*
* Filter an entry based on the message string supplied

#### Filter repeat messages within time span
As a developer, I will want to see a message that will occur more than once, while also not wanting to see it spam my logs for a set amount of time. I can think of a case where a connection timeout has occurred, and while the system is trying to reconnect it logs the timeout message - resulting in a few second long window of hundreds of log entries containing the same information. In this case, I would like to filter an entry to only log once per given time window.
*COAS:*
* Filter an entry based on the message string supplied
* Allow developer to set the "blackout" time window 

#### Filter messages on log level
As a developer, I want to supply a "level of concern" metric with my message to inform a logger how to contextualize the message. Along with this leveling, I want my [loggers](## Multiple loggers) and [targets](## Multiple Targets) to be able to filter these messages by that logging level.
*COAS:*
* These 7 levels are supported in order (all, trace, debug, info, warn, error, fatal)
* Common filter created to filter report based on log level. If a level of info is specified, the levels of "info", "warn", "error", and "fatal" will be allowed, while "trace", and "debug" will not be.


----

## Auto formatting
Handle common formatting concerns like timestamps, file source, message, and overall report order and style. Python's logger has a very similar feature

### Stories

#### Format report string
As a developer, I want my logs to have a constant, and particular presentation. I want to be able to report information such as time of occurrence, log level, and log message. I want to configure my logger to order these three fields in whatever order I specify, and with any separation I specify. I would also like the option to omit one or more of these fields.

*COAS:*
* Allow user to specify entry format with a single formatting string
* Fields are specified with a `{{field}}` syntax
* Separators are specified however a developer wants
* Timestamp field is specified as one of a set of supported time representations. For this card, only support `{{epoch}}` representation
* One or more fields may be omitted from an entry
* A field may appear more than once in a format
* Formatting can be specific to a logger, or to specific targets within a log (just like filters). If a logger specifies a format, that format will be inherited by the target. If the target specifies a format, it will override any inherited filters.

#### Format timestamp
As a developer, I want my logs to have a time format that integrates well into my understanding and other tooling. I want to be able to format display time in the following ways:
* Support time since epoch in seconds with the key `{{epoch}}`
* Support time in a composable form of years, months, days, hours, minute, seconds where all but seconds are integers, and seconds can be decimals.
* Allow the use of any separator desired with the specified binning (ex: `{{Y}}-{{m}}-{{d}} {{H}}:{{M}}:{{S}}`). Note the order showed here is not the only order, and any arrangement of these symbols (all with a 0..* multiplicity) should be permissible

----


# Component Reqs
* Threading capabilities
	* thread manager to start
	* thread pool eventually
* Global singleton
* Configuration service
* log specific configuration interpreter