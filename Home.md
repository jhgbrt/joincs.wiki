## Join CSharp

Simple, Roslyn-based tool to join a bunch of .cs files into one. It does the following

- group & order all using statements at the top of the file
- add assembly-level attributes (if any)
- add extern aliases (if any)
- add all code that is scoped in a namespace, grouped per namespace. Namespaces are added in alphabetical order
- add all code that is not in a namespace

You can provide a comma-separated list of preprocessor directives if needed. 

## Installation

The tool can be installed from nuget as a .Net Core global tool as follows:

    dotnet tool install -g Join.CSharp

## Usage

    joincs inputfolder [outputfile] [<comma-separated list of preprocessor directives>]

If no output file is specified, the result is written to the console.

## Known issues

Preprocessor directives and comments are stripped from using statements, namespaces and top-level class definitions.