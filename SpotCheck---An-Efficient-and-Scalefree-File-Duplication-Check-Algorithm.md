# SpotCheck is a lightweight software utility algorithm written in C#.NET that provides a powerful and highly efficient, input size-invariant, file content binary dupe check function 

The design goal for SpotCheck was to design and develop a more efficient and reliable solution to the frequent software development need to check very large data files for possible duplication errors in run-time memory in software code and to provide a more efficient, general computation level solution to the basic problem of efficiently comparing very large file binaries.

> In performance benchmarking testing, SpotCheck consistently shows no visible performance degradation regardless of input file size, and consistently and reliably returns accurate file match results with subsecond response times (typically fewer than 20 milliseconds even with very large data rich (>500MB) files, depending on local processor load and performance). 

And in multiple rounds of accuracy testing, SpotCheck failed to detect differences only to the most trivial, non-structural single bit-flip edits to the sample file binaries tested. 

This algorithm utilizes a file fingerprinting approach to file comparison that effectively treats the file's own binary structure as a hash on the fly, allowing for highly efficient, position based file I/O read operations that don't require reading the entire file contents, nor as many steps in copying the same information from the file in an encoded form into memory. 

By treating the file's own binary structure as a natural file key, SpotCheck only has to inspect and compare enough structurally isomorphic sample points between one file and a duplication check candidate to determine if the files are reasonably likely to have identical binary content. Except in the event of deliberate file tampering, it's highly unlikely any two arbitrary binary data files would ever produce a false match on this test.