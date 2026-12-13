# Language feedback

What writing Ernest felt against the principles, a line each, carried to Ernest as `CLAUDE.md`'s *The work* says.

- **`ern doc` writes a constructor's doc block past its first paragraph outside the constructor's item**, met in `Http.Error`'s `Malformed` with `ern 0.14.0`. §11.4 writes the doc blocks of a type's constructors and fields "as a list", and says no more. Above `Circle(Int)` in `export type Shape = Circle(Int) | Square(Int)`, the doc block `/// A circle.`, an empty `///`, then `/// - one item` and `/// - another item`, gives the item for `Circle` and then two items at the list's own indent, in the CommonMark page and the manual page alike. They read as constructors of their own, where a reader predicts the list stays under its constructor (principle 1). The ask: `ern doc` indents a constructor's or a field's later blocks under its item, or §11.4 says that such a doc block is one paragraph and refuses more.
