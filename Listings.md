# LaTeX Listings

## `lstinputlistinc`

`\lstinputlisting[<options>]{/path/to/file}`

### Options

```
language=Java                           % language of the snippets
firstline=<int>                         % first line of the snippet
lastline=<int>                          % last line of the snippet
firstnumber=<int>                       % should be the same as 'firstline', but can be any positiv integer
linerange=<prefix>-<suffix>             % use 'rangeprefix' and 'rangesuffix' for this
caption=<String>                        % The caption of the snippet
rangeprefix=<String>                    % prefix to add as a comment into the source-code file
rangesuffix=<String>                    % suffix to add as a comment into the source-code file
includerangemarker=<true|false>         % hides the comment of the source code in the document
columns=fixed                           % hat mit dem auffuellen mit leerzeichen und dem stretching von woertern zu tun
                                        % other options: fixed , flexible , fullflexible
numbers=<none|left|right>               % line numbers of the source file
stepnumber=<int>                        % only show every n-th line number
numberstyle=\tiny                       % font size of line numbers
numbersep=6pt                           % margin of line numbers from snippet
numberblanklines=<true|false>           % include empty lines
literate=%                              % encoding, umlauts, whatever
    {Ö}{{\"O}}1                         % Ö   to    \"O
    {Ä}{{\"A}}1                         % Ä   to    \"A
    {Ü}{{\"U}}1                         % Ü   to    \"U
    {ß}{{\ss}}1                         % ß   to    \ss{}
    {ü}{{\"u}}1                         % ü   to    \"u
    {ä}{{\"a}}1                         % ä   to    \"a
    {ö}{{\"o}}1                         % ö   to    \"o
    {~}{{\textasciitilde}}1             % ~   to    \textasciitilde
    {°}{{$^\circ$}}1,                   % °   to    $^\circ$
basicstyle=\ttfamily\footnotesize       % layout/rendering/portrait of the source code in the document
showspaces=<true|false>                 % show whitespaces as ␣
showtabs=<true|false>                   % show tabs
showstringspaces=<true|false>           % include ␣ if a string contains a whitespace
keywordstyle=\bfseries                  % keyword rendering
tabsize=4                               % size of tabs
frameround=<t|f><t|f><t|f><t|f>         % t: round corners, f: not round ;-)
frame=single                            % frame: none | leftline | topline | bottomline | lines | single | shadowbox
extendedchars=<true|false>              % extended chars in listings (national characters codes 128-255), use with fontenc or inputenc
breaklines=<true|false>                 % automatic new-line on very long source code lines. (wrapping)
breakindent=5pt                         % is the indention of the second, third, ... line of broken lines.
postbreak=\space                        % define a sign/character/whatever to indicate wrapped lines
backgroundcolor=\color{myBGcolor}       % background color, needs color package and definition
```
