This page is intended to keep track of OSS efforts related to Kulture.

### Related Projects
 - [Kulture](https://github.com/ligershark/Kulture)
 - [OmniSharpServer](https://github.com/nosami/OmniSharpServer)
 - [OmniSharp for Vim](https://github.com/nosami/Omnisharp)
 - [OmniSharpSublime](https://github.com/moonrabbit/OmniSharpSublime)
 - [omnisharp-emacs](https://github.com/sp3ctum/omnisharp-emacs)
 - [atom-sharper](https://github.com/Mpdreamz/atom-sharper)
 - [crossplat.net](https://github.com/shanselman/crossplatnet)
 - [phoenix](https://github.com/mat-mcloughlin/phoenix)
 - [yeoman aspnet](https://github.com/ligershark/generator-aspnet)

### Added features

* Registered [crossplat.net](http://crossplat.net) domain

#### Atom

* [atom-sharper](https://github.com/Mpdreamz/atom-sharper) project started
* Auto complete (as you type)
* Find usage
* Go to definition
* refactored shared feature code so that features require less wiring up to write.
* Submitted package to package manager
* As you type live error and quick fixes adornments in the editor (squiggles!)
* Quick fixes also shown in the error list view.
* [Atom-sharper package](https://atom.io/packages/atom-sharper) approved in Package Manager!

####Brackets

* [phoenix](https://github.com/mat-mcloughlin/phoenix) started

####Emacs

* [Templated autocomplete](https://cloud.githubusercontent.com/assets/667194/4607759/1cd4163a-525e-11e4-802c-9620427778dc.gif)

#### Sublime

* semantic checking
* Auto complete
* Go to implementation
* Find usage
* Format document
* Remove and sort usings
* Highlight code issues
* Fix code issues
* Updates to Find Usages
* Add Reference
* Code Actions (_similar to R# options_)
* Display 'override' options
* Rename variables
* Go to definition
* Submitted to Package Manager _(awaiting approval)_
* [OmniSharp Sublime package](https://sublime.wbond.net/packages/OmniSharp) approved in Package Manager!
* Add new files to csproj when new file is saved
* Added menu options to remove files from csproj
* Added ability to Build, Clean & Rebuild Solution 
* Added keybindings for all operating systems
* Added ability for Sublime to create a new file which is a class or interface with the namespace and class name injected and the new file added to the csproj. These are templates so user can define their own file types and adjust menu to give more options
* Contributed to [C# Snippets plugin](https://github.com/etic/CSharpSnippets) which includes many populate C# snippets for code eg/`ctor` and documentation `\\\`
* Type lookup with supporting docs presented to user
* Ability to show/hide info panel added
* Ability to run unit test projects from within Sublime
* Improved key bindings fo features

####OmniSharpServer

* Support for completions based on .kre packages
* Support for autocomplete inside conditional symbols 
* Better support for vNext

#### Yeoman

* Nancy generators added to asp.net yeoman generators
* Update Nancy templates to use ```aspnet50```
* Update to remove ```kpm restore```
* Update to ```beta1```