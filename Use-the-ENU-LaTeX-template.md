You can download LaTeX tools for most operating systems. However a useful alternative is an online editor, a bit like google docs, but for editing and compiling LaTeX documents instead of word processed documents.

# ShareLaTeX

ShareLaTeX is an online LaTeX editor and compiler that is quite useful. Got to the ShareLaTeX website and create yourself an account then log in to your new account.
Select Templates > View All from the New Project menu. In the next screen type "Napier" into the search bar. There should only be a single result for the "Edinburgh Napier Coursework Report" template. Select this then click the "Open in ShareLaTex" button. A three-pane interface should now be displayed. In the left pane is a file organizer, the central pane contains your source code for your report, and the right pane is the generated PDF of your report. The first time this opens you will need to compile your PDF. Do this now be hitting the recompile button. After a few moments a beautiful, formatted PDF should be displayed in the right hand pane.

To edit your report you must make changes to the source code in the center page then recompile periodically to see your generated PDF. You will notice that the template is split into three sections labelled with comments (which are indicated using the # symbol in LaTeX). The first section is for information about you and the module, e.g. your name, matriculation number, etc. so complete these parts, e.g.

    % #######################################
    % ########### FILL THESE IN #############
    % #######################################
    \def\mytitle{Coursework Report}
    \def\mykeywords{Fill, These, In, So, google, can, find, your, report}
    \def\myauthor{Cool Student}
    \def\contact{4008000@napier.ac.uk}
    \def\mymodule{Module Title (SET00000)}

Fill out all these sections, e.g. replace `\def\mymodule{Module Title (SET00000)}` with `\def\mymodule{Advanced Web Technologies (SET09103)}`. For keywords you can choose 6-10 words that describe your work, perhaps starting with Python, Flask, but maybe adding some others that match your particular project.

The next section, which looks like this should NOT be touched (unless you are a LaTeX expert or have a very good reason):

    % #######################################
    % #### YOU DON'T NEED TO TOUCH BELOW ####
    % #######################################
    \documentclass[10pt, a4paper]{article}
    \usepackage[a4paper,outer=1.5cm,inner=1.5cm,top=1.75cm,bottom=1.5cm]{geometry}
    \twocolumn
    \usepackage{graphicx}
    \graphicspath{{./images/}}
    %colour our links, remove weird boxes
    \usepackage[colorlinks,linkcolor={black},citecolor={blue!80!black},urlcolor={blue!80!black}]{hyperref}
    %Stop indentation on new paragraphs
    \usepackage[parfill]{parskip}
    %% Arial-like font
    \usepackage{lmodern}
    \renewcommand*\familydefault{\sfdefault}
    %Napier logo top right
    \usepackage{watermark}
    %Lorem Ipusm dolor please don't leave any in you final report ;)
    \usepackage{lipsum}
    \usepackage{xcolor}
    \usepackage{listings}
    %give us the Capital H that we all know and love
    \usepackage{float}
    %tone down the line spacing after section titles
    \usepackage{titlesec}
    %Cool maths printing
    \usepackage{amsmath}
    %PseudoCode
    \usepackage{algorithm2e}

    \titlespacing{\subsection}{0pt}{\parskip}{-3pt}
    \titlespacing{\subsubsection}{0pt}{\parskip}{-\parskip}
    \titlespacing{\paragraph}{0pt}{\parskip}{\parskip}
    \newcommand{\figuremacro}[5]{
        \begin{figure}[#1]
            \centering
            \includegraphics[width=#5\columnwidth]{#2}
            \caption[#3]{\textbf{#3}#4}
            \label{fig:#2}
        \end{figure}
    }

    \lstset{
        escapeinside={/*@}{@*/}, language=C++,
        basicstyle=\fontsize{8.5}{12}\selectfont,
        numbers=left,numbersep=2pt,xleftmargin=2pt,frame=tb,
        columns=fullflexible,showstringspaces=false,tabsize=4,
        keepspaces=true,showtabs=false,showspaces=false,
        backgroundcolor=\color{white}, morekeywords={inline,public,
        class,private,protected,struct},captionpos=t,lineskip=-0.4em,
        aboveskip=10pt, extendedchars=true, breaklines=true,
        prebreak = \raisebox{0ex}[0ex][0ex]{\ensuremath{\hookleftarrow}},
        keywordstyle=\color[rgb]{0,0,1},
        commentstyle=\color[rgb]{0.133,0.545,0.133},
        stringstyle=\color[rgb]{0.627,0.126,0.941}
    }

    \thiswatermark{\centering \put(336.5,-38.0){\includegraphics[scale=0.8]{logo}} }
    \title{\mytitle}
    \author{\myauthor\hspace{1em}\\\contact\\Edinburgh Napier University\hspace{0.5em}-\hspace{0.5em}\mymodule}
    \date{}
    \hypersetup{pdfauthor=\myauthor,pdftitle=\mytitle,pdfkeywords=\mykeywords}
    \sloppy

Finally, this last section is where you will write your report:

    % #######################################
    % ########### START FROM HERE ###########
    % #######################################
    \begin{document}
        \maketitle
        \begin{abstract}
            %Replace the lipsum command with actual text 
            \lipsum[2]
        \end{abstract}
        
        \textbf{Keywords -- }{\mykeywords}

        \section{Introduction}
        \paragraph{Referencing}
        You should cite References like this: \cite{Keshav}. The references are saved in an external .bib file, and will automatically be added to the bibliography at the end once cited.
        
        \figuremacro{h}{placeholder}{ImageTitle}{ - Some Descriptive Text}{1.0}
        
        \section{Formatting}
        Some common formatting you may need uses these commands for \textbf{Bold Text}, \textit{Italics}, and \underline{underlined}.
        \subsection{LineBreaks}
        Here is a line
        
        Here is a line followed by a double line break.
        This line is only one line break down from the above, Notice that latex can ignore this
        
        We can force a break \\ with the break operator.
        
        \subsection{Maths}
        Embedding Maths is Latex's bread and butter    
        
        {\centering \Large \(
            J = \begin{bmatrix}
                \frac{\delta e}{\delta \theta _0}
                \frac{\delta e}{\delta \theta _1}
                \frac{\delta e}{\delta \theta _2}
            \end{bmatrix}
            = e_{current} - e_{target} 
        \)\par}
        
        \subsection{Code Listing}
        You can load segments of code from a file, or embed them directly.
        
    \begin{lstlisting}[caption = Hello World! in c++]
    #include <iostream>

    int main() {
        std::cout << "Hello World!" << std::endl;
        std::cin.get();
        return 0;
    }
    \end{lstlisting}
        
    \subsection{PseudoCode}

    \begin{algorithm}[h]
    \For{$i = 0$ \KwTo $100$}{
     print\_number = true\;
    \If{i is divisible by 3}{
     print "Fizz"\;
     print\_number = false\;
    }
    \If{i is divisible by 5}{
     print "Buzz"\;
     print\_number = false\;
    }
    \If{print\_number}{
        print i\;
    }
    print a newline\;
    }
    \caption{FizzBuzz}
    \end{algorithm}
        
    \section{Conclusion}	
    \bibliographystyle{ieeetr}
    \bibliography{references}
            
    \end{document}

Notice that there is already some placeholder text in most sections. You should replace the placeholder text with your own report contents.

You should be aware that LaTeX is a typesetting language with similarities to programming languages, i.e. it can be compiled to various forms including PDF, Postscript, HTML, and many others. It also has similarities to markup languages like HTML in that you indicate how various sections of text should be treated by using tags, e.g. to say that a string should be treated as a section title we use the `\section{}` tag and put our new section title between the curly brackets, e.g. `\section{My Fabulous New Section}`. Because it is a programming language, weird things will happen (or break) if you get things wrong, for example forgetting to close a curly bracket. As a result it is useful to recompile your document frequently, just like compiling your programming source code frequently.

Give it a try, and if you get stuck, ask for help.
