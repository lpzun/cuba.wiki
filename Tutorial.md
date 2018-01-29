 Run the tool with the following command:
    <pre><code>./cuba -f [--input-file] arg  -i [--initial] arg -s C -x -all </code></pre>

    Or using the following command for help:

>   /cuba -h [--help]


```
Usage:                     Purpose:
 ./cuba -h [--help]         show help message

Problem Instance:
 -f [--input-file] arg      an input pushdown system (default = X)
 -i [--initial] arg         an initial global state (default = 0|0,0)
 -a [--target] arg          a  target  global state (default = 0|0,0)
 -m [--mode] arg            input program mode (default = C):
                             'S': sequential mode
                             'C': concurrent mode
                             'O': overapproximation mode
 -l [--list-input]          show the input pushdown system
 -r [--reachability]        check the reachability of the given target

Sequential Mode:
 -atm [--automaton]         show the pushdown store automaton

Concurrent Mode:
 -s [--resource] arg        the type of resource-unbounded analysis (default = C):
                             'C': CBA or CUBA (context-(un)bounded analysis)
                             'W': WBA or WUBA (write-(un)bounded analysis)
 -k [--res-bound] arg       resource bound, performing resource-unbounded analysis if specify nothing.
                            Per parameter -s, it has different meanings:
                             if -s = 'C', then k represents the context bound
                             if -s = 'W', then k represents the write access bound
 -n [--threads] arg         the number of threads (used only for parameterized systems) (default = 0)
 -x [--explicit]            the explicit exploration assuming finite resource reachability
 -p [--parameterized]       the input is a parameterized pushdown system

Other Options:
 -h [--help]                help information
 -cmd [--cmd-line]          show the command line
 -all [--all]               show all of above messages
 -v [--version]             show version information and exit
```