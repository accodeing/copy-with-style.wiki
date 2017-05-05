# Other options

If you want only RTF and don't need any of the fancy features you could use the [copy-as-rtf](https://atom.io/packages/copy-as-rtf) package instead. Be aware that it uses the Pygments python program for the syntax highlighting though, so the visuals might not match the Atom view depending on your theme etc.

If you want another option have a look at [copy-with-syntax](https://atom.io/packages/copy-with-syntax) that also produces RTF but uses Atoms internal editor DOM to extract the colors from the editor.

# Why another one then?

Well RTF doesn't paste well into Google docs and that is primarily what I use. I tried a lot of RTF to HTML transformations using tools like `textutil` or applescript etc and while that worked ok I never got OS X to mark the copied HTML as HTML on the clipboard. That means that it pastes as text instead, including the markup, and defeats the point entirely.

I used a modified version of [copy-as-rtf](https://atom.io/packages/copy-as-rtf) for my experiments but didn't like the fact that it used an external program to do the highlighting, the colors never ended up exactly like in Atom. I looked at [copy-with-syntax](https://atom.io/packages/copy-with-syntax) and it was easy enough to modify to create HTML and used Atoms coloring, but ...

Since I wanted to be able to switch between RTF and HTML output (just because I use Google docs doesn't mean everyone does) and want the option to pipe the output to an external program (to get it into the OS X clipboard properly in my case) I still needed to modify either of the other packages a lot or write my own.

So I wrote my own.