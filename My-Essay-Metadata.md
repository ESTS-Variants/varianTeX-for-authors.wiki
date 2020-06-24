## Author and title

### Full information

First, you will need to provide all the information about the authors and title of your proposed contribution, by respectively updating the lines `Firstname Lastname, Firstname Lastname, etc.` and `Essay Title. Subtitle.` in the `\contributor{}` and `\contribution{}` commands. In the latter, the subtitle is optional of course: it is possible to just have an essay title. Have a look at the sample essay (`essays/martines.tex`) for an example if you need one.

```
\contributor{
% Add all authors
Firstname Lastname, Firstname Lastname, etc.
}

\contribution{
% Add full title
Essay Title. Subtitle.
}
```

### Short forms for the running header

The author names and full title above will be used for the title page of your contribution (and table of contents of the issue). For the running header, however, we often need a short form of that information, so as to not overcrowd its limited space. For multiple authors, we usually only use the first author (followed by `et al.`), and for the title we usually leave out the subtitle (if there is one). You can make a suggestion for these in `\shortcontributor{}` and `\shortcontribution{}`, check out what it would look like by (re)compiling the PDF. As the editors of the journal, however, we reserve the right to make changes to the short forms you fill out.


```
\shortcontributor{
% short version of authors for running header
Lastname et al.
}

\shortcontribution{
% short version of title for running header
Short Title
}
```

## Abstract

```
\begin{abstract}
% write your abstract here
Sample Abstract.
\end{abstract}
```