Contributing
------------

(TODO: Explain some way to find out what is or isn't a good thing to add to AthenaTBS)

Submitting a Patch
------------------

The only way I'll pay any attention to a patch or change is through a pull request.

I'm more likely to accept a patch as a set of several smaller pull requests. Even if the earlier ones are just extra infrastructure, just make a note of how and why it will be important later.

Coding Style
------------

Athena has only a few hard coding rules. The biggest one is: no loops. Athena is written in part as a challenge to write a working game in as functional a style as possible, and so loops are implemented using recursion. You may note a few cases of gotos being used, but this is only to combat a few critical cases of compilers not being able to properly apply TCO to certain recursive functions, and should be the exception rather than the rule.

Other than that, some general guidelines:

 * Use Prefix_CamelCase for most functions (IE, Athena_SomeFunction())
 * Use underscore_seperated_names for variables, prefixed with `athena_` when `extern`'ed.
 * Use athena_underscore_seperated_names for static functions
 * Every variable should be as const as possible. This means you should prefer (when dealing with pointers in particular) constant pointers to constant data wherever possible. The idea is that we should be using as const variables as possible until there is a reason to make them not const.
 * Just try to be consistent with how the file is already written