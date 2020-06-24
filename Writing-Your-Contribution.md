** If you need a refresher on how LaTeX works, [have a look at our FAQ](https://github.com/WoutDLN/variantx-for-authors/wiki/FAQ) **


## The 'Paper' and 'Review' environments

In LaTeX, text that needs to be typeset has to be written inside a designated environment. This means that you will have to place the main text of your contribution (be that an essay or a review) between `\begin{}` and `\end{}` commands. For essays, that would be between:

```
\begin{paper}

\end{paper}
```

For reviews that would be between: 

```
\begin{review}

\end{review}
```

Everything that comes before the relevant `\begin{}` command is called the document's "preamble" and provides only metadata and processing information for the PDF compilation. 

In `essays\my-essay.tex` and `reviews\my-review.tex`, these `\begin{}` and `\end{}` commands are already set in place, and you can just start writing your text after:

```
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%% YOUR ESSAY/REVIEW STARTS HERE %%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

% remove asterisk (*) if you want to number your sections
% add a title for your section in between the {curly brackets} if you need one
\section*{} 

```
Just make sure that you don't remove the relevant `\end{}` command at the end of the document.

## Writing the content of your contribution

Inside the `\begin{}` and `\end{}` commands, you can just start writing (or copy-pasting) your content as you normally would, using LaTeX commands for layouting (e.g. `\emph{}` for emphasis in italics). If you do not have any experience with writing LaTeX, Overleaf provides very accessible and extensive general user documentation including a [Learn LaTeX in 30 minutes](https://overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes)-guide can be found at [https://overleaf.com/learn](https://overleaf.com/learn). 

**This document will be updated to include more use cases on how the journal deals with specific issues (e.g. citation, tables, figures, etc.) in the future.**