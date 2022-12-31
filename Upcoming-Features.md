This page lists completed changes coming with the next version that are notable enough to warrant consideration for inclusion into release notes. It's a place to gather the small fixes and changes that may not have an issue associated.

### Next Version
This page lists changes to be included in the upcoming 1.2.0 release.

### Changes Completed
* Modify implementation of `gem.String` to turn its grapheme cluster slice into a pointer-to-slice so we can retain the info in them in between `gem.String` operations for where it makes sense, instead of just destroying it every time. This should make prior performance improvements actually visible. May want to add benchmark tests in the future.
* All code conforms to staticcheck and thus we avoid errors (also where we found the above error)
* Example output for Options.WithX functions updated to show what was actually affected instead of the entire string (except in Options.String()'s case, as that one is explicitly designed to show the entire string output, but now only that one does it).
* Refactored gem internal library so the filenames make more sense.
* `gem.Reverse` came with the `Index` funcs