## Using the VariantX-For-Authors Template

Once you have opened the template, you will find template's tree-structure with drop-down menus on the left.  The template will open in the `tex` file `main.tex`. 

`main.tex` describes a series of commands that tie the document together. By clicking on the PDF icon on the top of the menu structure, you can have a look at how the document will be visualized, and by clicking on the 'split screen' icon (on the top right of your browser window) you can visualize both the code and the PDF side by side.

`main.tex` starts with referencing a number of formatting rules that are defined in `\documentclass` & `\include{preamble/all}`, and then opens the document: 

```
\documentclass[]{scrbook}   
\include{preamble/all}

\begin{document}
\sloppy                         % preferences more space between words over overrunning margins
\lefthyphenmin=3                % suppresses hyphenation after only 1 or 2 characters

\pagenumbering{roman}           
\tableofcontents  
\thispagestyle{empty}
\pagenumbering{arabic}

\part{Essays}
\include{essays/my-essay}
% \include{essays/martinez}     % uncomment to visualize the sample essay

\part{Reviews}
\include{reviews/my-review}

\include{back/authors}
\end{document}
```
As you may have guessed, the `\include` command allows us to *include* a number of different documents (also `.tex` files) in the template's larger structure. `include{preamble/all}`, for example, will include the `all.tex` file that can be found in the `preamble` folder in the navigation menu. Similarly, the two documents that we will be working with (`my-essay.tex` and `my-review.tex`) can be respectively be found in the `essays` and `reviews` folders. Since they are both referenced in `main.tex` file, they will also be included in the PDF we are generating.

It are these files (either `essays/my-essay` or `reviews/myreview.tex`, depending on your type of contribution) that we will start filling in, and that you will eventually send to your journal's editors. 

### Note: Changing the filename of your contribution

It is possible to change the filename of your contribution into something other than `my-essay.tex` or `my-review.tex`, but this is not necessary, as that filename will likely be changed by the editors when they prepare the issue. FYI:  for _Variants_, the contribution's filename is usually the surname of the first author (followed by the `.tex` extension). You should be aware that if _do_ you change the file name of your contribution's `.tex` file, you will need to change the path in the relevant `\include{}` command in the `main.tex` file accordingly. If you don't, your contribution will not be compiled and visualised in Overleaf's PDF panel. Note that for the `\include{}` command to work, the path it contains needs to reference the filename **without** its `.tex` extension. 

### Note: comments in LaTeX (with the `%` symbol)

In LaTeX (as in most coding languages) it is possible to write comments in the code -- strings of code that will be ignored by the processor. This is generally used to improve the readability of your code, to provide better documentation, or to anticipate future needs. In LaTeX, writing a comment is easy: just put a `%` sign before the text that needs to be commented out. In the code editor, the commented out text will be rendered in blue; in the compiled PDF, such commented text will not show up. 

If you want to 'uncomment' a string of commented code, you just need to delete the `%` sign that precedes the relevant code. For example, if you want to visualise the sample essay in our template, you could change the line:  

```
% \include{essays/martinez}     % uncomment to visualize the sample essay
```

 into: 

```
\include{essays/martinez}     % uncomment to visualize the sample essay
```

This will uncomment the `\include{}` command, but still leave the string `uncomment to visualize the sample essay` in a comment (as it is preceded by another `%`). If you would also delete the second `%` in that line, the words `uncomment to visualise the sample essay` will show up in your PDF (specifically: in between the template essay `my-essay.tex` and the title page for the review section).
