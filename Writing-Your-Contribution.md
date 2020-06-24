** If you need a refresher on how LaTeX works, [have a look at our FAQ](https://github.com/WoutDLN/variantx-for-authors/wiki/FAQ) **


## The 'Paper' and 'Review' environments

In LaTeX, text that needs to be typeset has to be written inside a designated environment. This means that you will have to place the main text of your contribution (be that an essay or a review) between `\begin{}` and `\end{}` tags. For essays, that would be between:

```
\begin{paper}

\end{paper}
```

For reviews that would be between: 

```
\begin{review}

\end{review}
```

Everything that comes before the relevant `\begin{}` tag is called the document's "preamble" and provides only metadata and processing information for the PDF compilation. 

In `essays\my-essay.tex` and `reviews\my-review.tex`, these `\begin{}` and `\end{}` tags are already set in place, and you can just start writing your text after:

```
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%% YOUR ESSAY/REVIEW STARTS HERE %%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

% remove asterisk (*) if you want to number your sections
% add a title for your section in between the {curly brackets} if you need one
\section*{} 

```
Just make sure that you don't remove the relevant `\end{}` tag at the end of the document.