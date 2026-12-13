# ZPD-Template
[English](README.md) · Русский · [Latviski](README.lv.md)

## Сборка
Для локальной сборки нужны XeLaTeX, `latexmk` и поддержка латышского языка в Babel.

```sh
latexmk main.tex
```

Для ZPD нужен Times New Roman. Если шрифт не найден, шаблон выдаёт предупреждение и использует TeX Gyre Termes для черновика.

## Титульный лист и аннотации

```tex
\zpdsetup{
  school           = {Skolas nosaukums},
  title            = {Bruģa temperatūra saulē un ēnā},
  title-en         = {Pavement Temperature in Sun and Shade},
  field            = {Dabaszinātnes},              % группа наук
  authors          = {Anna Bērziņa, Kārlis Ozols}, % 1–2 автора через запятую
  % author-label   = {Darba autori},
  supervisor       = {Ilze Ozola},
  supervisor-label = {Darba vadītāja},             % по умолчанию Darba vadītājs
  consultant       = {},                           % пусто — строка скрыта
  % consultant-label = {Darba konsultants},
  city             = {Rīga},
  year             = {\the\year}
}
```

```tex
\begin{zpdannotation} % authors + title
  \ldots
  \zpdkeywords{bruģis, ēna, temperatūra} % до 5 ключевых слов через запятую
\end{zpdannotation}

\begin{zpdabstract} % authors + title-en
  \ldots
  \zpdkeywords{paving, shade, temperature}
\end{zpdabstract}
```

## Основной текст

```tex
\begin{zpdintroduction}
  \zpdquestion{\ldots}
  % \zpdhypothesis{\ldots}  % гипотеза
\end{zpdintroduction}

\section{Pētījuma metodes}  % автонумерация, запись в оглавлении
\subsection{Mērījumu vietas}
\subsection{Mērinstrumenti}
```

## Рисунок

```tex
% Файл vietas.png лежит рядом с main.tex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{vietas.png} % 80% ширины строки
  \caption{Mērījumu vietas skolas pagalmā}
  \label{fig:vietas} % метка после \caption
\end{figure}

% В PDF «1. attēlā»
Mērījumu vietas redzamas \ref{fig:vietas}.~attēlā.
```

## Таблица

```tex
\begin{table}[htbp]
  \centering
  \caption{Bruģa virsmas temperatūra saulē un ēnā} % название над таблицей
  \label{tab:temp}
  \begin{tabular}{lrr} % & разделяет ячейки, \\ завершает строку
    \toprule
    Laiks & Saulē (°C) & Ēnā (°C) \\
    \midrule
    10.00 & 25,4 & 21,2 \\ % пример данных
    12.00 & 32,1 & 23,6 \\
    \bottomrule
  \end{tabular}
\end{table}

% В PDF «1. tabulā»
Mērījumu rezultāti apkopoti \ref{tab:temp}.~tabulā.
```

## Формула

```tex
% формула в строке
Temperatūras starpību apzīmē ar \(\Delta T\).

\begin{equation}
  \Delta T = T_{\text{saulē}} - T_{\text{ēnā}}
  \label{eq:starpiba}
\end{equation}

% \eqref ставит номер формулы в скобки, например (1)
Temperatūras starpību aprēķina pēc formulas~\eqref{eq:starpiba}.
```

У каждого рисунка, таблицы и формулы своя метка. Если вместо номера видно `??`, обычно помогает повторная сборка. Если нет, проверьте, совпадает ли метка в ссылке и в `\label`.

## Ссылки и приложения

```tex
\zpdref{avots}{Uzvārds, 2020, 15}
\zpdref{avots}{Uzvārds, 2020, 42}  % та же книга, другая страница

\begin{zpdreferences}
  \begin{zpdsource}{avots}  % ключ из \zpdref
    Uzvārds, V. (2020). \textit{Grāmatas nosaukums}. Rīga: Izdevniecība. 120~lpp.
  \end{zpdsource}
\end{zpdreferences}

\begin{zpdappendix}{Mērījumu dati}  % номер и запись в оглавлении
  \ldots
\end{zpdappendix}
```

## Проверка

```tex
% В main.tex вместо \usepackage{zpd-styler}
\usepackage[check]{zpd-styler}
```

Если у ссылки `\zpdref{avots}{…}` нет пары `\begin{zpdsource}{avots}`, в журнале появится предупреждение. С `check` сборка на этом остановится.
