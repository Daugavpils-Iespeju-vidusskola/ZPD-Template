# ZPD-Template
[English](README.md) · [Русский](README.ru.md) · Latviski

## Kompilēšana
Kompilēšanai savā datorā vajadzīgs XeLaTeX, `latexmk` un Babel atbalsts latviešu valodai.

```sh
latexmk main.tex
```

Iesniedzamajam darbam vajadzīgs Times New Roman. Ja fonts nav pieejams, veidne parāda brīdinājumu un melnrakstam izmanto TeX Gyre Termes.

## Titullapa un anotācijas

```tex
\zpdsetup{
  school           = {Skolas nosaukums},
  title            = {Bruģa temperatūra saulē un ēnā},
  title-en         = {Pavement Temperature in Sun and Shade},
  field            = {Dabaszinātnes},              % zinātnes nozaru grupa
  authors          = {Anna Bērziņa, Kārlis Ozols}, % 1–2 autori, atdalīti ar komatu
  % author-label   = {Darba autori},
  supervisor       = {Ilze Ozola},
  supervisor-label = {Darba vadītāja},             % pēc noklusējuma Darba vadītājs
  consultant       = {},                           % tukšs lauks paslēpj rindu
  % consultant-label = {Darba konsultants},
  city             = {Rīga},
  year             = {\the\year}
}
```

```tex
\begin{zpdannotation} % authors + title
  \ldots
  \zpdkeywords{bruģis, ēna, temperatūra} % līdz 5 atslēgvārdiem, atdalītiem ar komatiem
\end{zpdannotation}

\begin{zpdabstract} % authors + title-en
  \ldots
  \zpdkeywords{paving, shade, temperature}
\end{zpdabstract}
```

## Pamatteksts

```tex
\begin{zpdintroduction}
  \zpdquestion{\ldots}
  % \zpdhypothesis{\ldots}  % hipotēze
\end{zpdintroduction}

\section{Pētījuma metodes}  % automātiska numerācija un ieraksts saturā
\subsection{Mērījumu vietas}
\subsection{Mērinstrumenti}
```

## Attēls

```tex
% vietas.png un main.tex ir vienā mapē
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{vietas.png} % 80% no rindas platuma
  \caption{Mērījumu vietas skolas pagalmā}
  \label{fig:vietas} % iezīme aiz \caption
\end{figure}

% PDF failā “1. attēlā”
Mērījumu vietas redzamas \ref{fig:vietas}.~attēlā.
```

## Tabula

```tex
\begin{table}[htbp]
  \centering
  \caption{Bruģa virsmas temperatūra saulē un ēnā} % virsraksts virs tabulas
  \label{tab:temp}
  \begin{tabular}{lrr} % & atdala šūnas, \\ noslēdz rindu
    \toprule
    Laiks & Saulē (°C) & Ēnā (°C) \\
    \midrule
    10.00 & 25,4 & 21,2 \\ % piemēra dati
    12.00 & 32,1 & 23,6 \\
    \bottomrule
  \end{tabular}
\end{table}

% PDF failā “1. tabulā”
Mērījumu rezultāti apkopoti \ref{tab:temp}.~tabulā.
```

## Formula

```tex
% formula tekstā
Temperatūras starpību apzīmē ar \(\Delta T\).

\begin{equation}
  \Delta T = T_{\text{saulē}} - T_{\text{ēnā}}
  \label{eq:starpiba}
\end{equation}

% \eqref liek numuru iekavās, piemēram, (1)
Temperatūras starpību aprēķina pēc formulas~\eqref{eq:starpiba}.
```

Katram attēlam, tabulai un formulai ir sava iezīme. Ja numura vietā redzams `??`, parasti pietiek darbu kompilēt vēlreiz. Ja tas nepalīdz, jāsalīdzina iezīme atsaucē un komandā `\label`.

## Atsauces un pielikumi

```tex
\zpdref{avots}{Uzvārds, 2020, 15}
\zpdref{avots}{Uzvārds, 2020, 42}  % tā pati grāmata, cita lappuse

\begin{zpdreferences}
  \begin{zpdsource}{avots}  % tā pati atslēga kā \zpdref
    Uzvārds, V. (2020). \textit{Grāmatas nosaukums}. Rīga: Izdevniecība. 120~lpp.
  \end{zpdsource}
\end{zpdreferences}

\begin{zpdappendix}{Mērījumu dati}  % numurēts pielikums satura rādītājā
  \ldots
\end{zpdappendix}
```

## Pārbaude

```tex
% Failā main.tex aizstāj \usepackage{zpd-styler}
\usepackage[check]{zpd-styler}
```

Ja atsaucei `\zpdref{avots}{…}` trūkst ieraksta `\begin{zpdsource}{avots}`, žurnālā parādās brīdinājums. Ar `check` šī kļūda aptur kompilāciju.
