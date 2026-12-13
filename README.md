# ZPD-Template
English · [Русский](README.ru.md) · [Latviski](README.lv.md)

## Build
Local builds require XeLaTeX, `latexmk` and Latvian language support for Babel.

```sh
latexmk main.tex
```

The final paper requires Times New Roman. If it's missing, the template logs a warning and uses TeX Gyre Termes for drafts.

## Title page and abstracts

```tex
\zpdsetup{
  school           = {Skolas nosaukums},
  title            = {Bruģa temperatūra saulē un ēnā},
  title-en         = {Pavement Temperature in Sun and Shade},
  field            = {Dabaszinātnes},              % research field group
  authors          = {Anna Bērziņa, Kārlis Ozols}, % 1–2 names, comma-separated
  % author-label   = {Darba autori},
  supervisor       = {Ilze Ozola},
  supervisor-label = {Darba vadītāja},             % default Darba vadītājs
  consultant       = {},                           % empty hides the line
  % consultant-label = {Darba konsultants},
  city             = {Rīga},
  year             = {\the\year}
}
```

```tex
\begin{zpdannotation} % authors + title
  \ldots
  \zpdkeywords{bruģis, ēna, temperatūra} % up to 5, comma-separated
\end{zpdannotation}

\begin{zpdabstract} % authors + title-en
  \ldots
  \zpdkeywords{paving, shade, temperature}
\end{zpdabstract}
```

## Body

```tex
\begin{zpdintroduction}
  \zpdquestion{\ldots}
  % \zpdhypothesis{\ldots}  % hypothesis
\end{zpdintroduction}

\section{Pētījuma metodes}  % automatic numbering and TOC entry
\subsection{Mērījumu vietas}
\subsection{Mērinstrumenti}
```

## Figure

```tex
% vietas.png is in the same folder as main.tex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{vietas.png} % 80% of the line width
  \caption{Mērījumu vietas skolas pagalmā}
  \label{fig:vietas} % label after \caption
\end{figure}

% In the PDF “1. attēlā”
Mērījumu vietas redzamas \ref{fig:vietas}.~attēlā.
```

## Table

```tex
\begin{table}[htbp]
  \centering
  \caption{Bruģa virsmas temperatūra saulē un ēnā} % title above the table
  \label{tab:temp}
  \begin{tabular}{lrr} % & separates cells, \\ ends a row
    \toprule
    Laiks & Saulē (°C) & Ēnā (°C) \\
    \midrule
    10.00 & 25,4 & 21,2 \\ % sample data
    12.00 & 32,1 & 23,6 \\
    \bottomrule
  \end{tabular}
\end{table}

% In the PDF “1. tabulā”
Mērījumu rezultāti apkopoti \ref{tab:temp}.~tabulā.
```

## Equation

```tex
% inline math
Temperatūras starpību apzīmē ar \(\Delta T\).

\begin{equation}
  \Delta T = T_{\text{saulē}} - T_{\text{ēnā}}
  \label{eq:starpiba}
\end{equation}

% \eqref adds parentheses around the number, e.g. (1)
Temperatūras starpību aprēķina pēc formulas~\eqref{eq:starpiba}.
```

Each figure, table and equation needs a unique label. If the PDF shows `??`, rebuild once. If it persists, check that the reference matches `\label`.

## Citations and appendices

```tex
\zpdref{avots}{Uzvārds, 2020, 15}
\zpdref{avots}{Uzvārds, 2020, 42}  % same book, different page

\begin{zpdreferences}
  \begin{zpdsource}{avots}  % key from \zpdref
    Uzvārds, V. (2020). \textit{Grāmatas nosaukums}. Rīga: Izdevniecība. 120~lpp.
  \end{zpdsource}
\end{zpdreferences}

\begin{zpdappendix}{Mērījumu dati}  % numbered, listed in the TOC
  \ldots
\end{zpdappendix}
```

## Build checks

```tex
% Replaces \usepackage{zpd-styler} in main.tex
\usepackage[check]{zpd-styler}
```

If `\zpdref{avots}{…}` has no matching `\begin{zpdsource}{avots}` entry, the template issues a warning. With `check`, the build stops on that error.
