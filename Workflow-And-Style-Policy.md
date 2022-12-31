This page defines process for accepting code into the main branch and suggestions for running workflow. None of them are absolute and all have special cases that could change things. Remember, people over process, glub!

## Branches

* The `main` branch will be protected and will attempt to have only working code that passes all tests and CI gates as its latest commit. It should not be directly committed to. This is done to protect the public API and to ensure that `HEAD` is in a pullable and usable state in case someone were to attempt to directly `go get` the latest commit as opposed to the latest public version.
* Work is done in feature branches off of the main branch. In-progress, incomplete, and broken code may be committed to these branches. This is done to protect main from having in-progress work. For reference sake, it is suggested that they be given names that start with the pattern `ghiXXX` where XXX is the zero-filled GitHub Issue number of the feature being worked on, followed optionally by a dash and a short description of the issue. For example: "ghi109-insert-table". If there is no particular issue related to it, `adhoc` can be used as the prefix, though in this case it should always be followed by a dash and a description. For example: "adhoc-fix-doc-formatting".

## Unit Testing And Example Functions
* Every exported function of the `rosed` package must have at least one Example function. For functions where there is significant functionality changes with different arguments/options, there should be an Example function for each of those cases.
* Every exported function of the `rosed` package must be unit tested with reasonable coverage.
* Exported functions of internal packages do not require Example functions.
* In general, every exported function of internal packages should have an associated unit test with reasonable coverage.
* The exception to the above is exported functions of internal packages whose sole purpose is to wrap another exported function in the same package to provide an easy interface. For instance, `gem.RepeatStr(s string, count int)` simply calls `gem.Repeat(gem.New(s), count)`, and only exists so callers do not have to constantly do `gem.New` if they don't already have a `gem.String` to use as the repetition string. In this case, testing only `gem.Repeat` is perfectly sufficient.

## Documentation
* Every exported identifiers of the `rosed` package that does not end in `Opts` must have an extensive doc comment detailing how it functions. In addition, if it affected by any values of `Editor.Options`, it must list them out.
* Exported identifiers of the `rosed` package that end in `Opts` must have a doc comment, but may defer to the non-Opts version of the function for documentation.
* Identifiers exported by internal packages should have a doc comment detailing its functionality but this is not a requirement. Such comments, should they be used, should follow the convention of starting with a complete sentence which starts with the identifier.