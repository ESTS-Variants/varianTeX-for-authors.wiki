Here, we go over some of the metadata we need for your contribution, and the LaTeX commands where you can provide that information. 

## Author of the review

Please put your name inside the `contributor{}` command. For example: 

```
\contributor{
Elli Bleeker
}
```

## Author and title of the reviewed Work

Please fill out the complete information on the reviewed work in the `\contribution{}` command. The title of the reviewed works comes inside the nested `\emph{}` command, to make sure it is rendered in italics. For example:

```
\contribution{
Elena Pierazzo, \emph{Digital Scholarly Editing: Theories, Models and Methods}
}

```

## Bibliographical description of the reviewed work

Please fill out the complete bibliographical information of the reviewed work, by providing its place of publication, publisher, year of publication, total number of pages, ISBN number, and price. While doing so, **please do not change the string:** `Review of \thecontribution`. For example: 

```
\begin{reviewed}
Review of \thecontribution. New York: Routledge, 2015. 252 pp. ISBN 978-1472412119. £90.
\end{reviewed}
```