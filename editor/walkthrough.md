## Keep terminal help visible after a resize

Returns [wrapped line count, first visible line, exclusive end, last line width]. The host supplies display-cell widths for its font. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `nuthatch-demo.blyx`.
2. Type `blyx-nuthatch-demo` and select **Nuthatch — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
4
2
4
4
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-nuthatch)
