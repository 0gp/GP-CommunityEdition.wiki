The execStatus primitive allows you to find if the process ran by the exec primitive has finished running. If the process has finished running, it returns NIL.

In text code it looks like this, requiring an integer for an argument

`(execStatus 1)`