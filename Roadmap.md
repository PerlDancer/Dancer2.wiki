# Dancer2 Roadmap
## Mission
Dancer2 provides a flexible and lightweight framework for a web application which can be customised using plugins.

## Some goals for the next few months:

### Improvements - General
* Better SPA introductory guidelines or doco
* 

### Improvements - Specific
* [Remove HEAD middleware](https://github.com/PerlDancer/Dancer2/issues/1170)
Middlewares are expensive. The HEAD middleware can be removed because we're already at the point where we decide on the content or not in the core.
* [route parameters with type constraints](https://github.com/PerlDancer/Dancer2/issues/1127)
* [Current use of Return::MultiLevel silently and unexpectedly breaks program flow](https://github.com/PerlDancer/Dancer2/issues/1125)
* [Command line improvements](https://github.com/PerlDancer/Dancer2/issues/1111)
* [Move away from `HTTP::Body`](https://github.com/PerlDancer/Dancer2/issues/1090)
* [Update plugins from old plugin system to new plugin system](https://github.com/PerlDancer/Dancer2/issues/1078)

### Doco
* [Develop  the official PerlDancer Book.](https://github.com/PerlDancer/perldancer-book)
* Distil some of the great info from the [2015 Conference](https://www.perl.dance/talks/archive/2015)
* [New documentation draft:](https://github.com/PerlDancer/Dancer2/pull/1069)
* [Add documentation for settings which don't work in the code](https://github.com/PerlDancer/Dancer2/issues/1169)
* Answer the 'question' tagged issues by upgrading the doco


### Testing/reliability
* [Make sure all Session engines work with current release](https://github.com/PerlDancer/Dancer2/issues/1181)
* Integrate the next major [DBIX release](https://github.com/dbsrgits/dbix-class/commit/ddcc02d14) re: exception_action
* [Current use of Return::MultiLevel silently and unexpectedly breaks program flow](https://github.com/PerlDancer/Dancer2/issues/1125)



## Milestones:
* Ver 0.200001 ...

* Ver 0.210000 ...

### ref
* [Alexis' 2011 roadmap](http://advent.perldancer.org/2011/11)
http://advent.perldancer.org/2011/11
* roadmap was discussed here:
[Dancer2 Roadmap - your help needed!](http://dancer-users.dancer.narkive.com/5sTRL1l7/dancer2-roadmap-your-help-needed)
* The same discussion in a different format:
[http://lists.preshweb.co.uk/pipermail/dancer-users/2014-September/004044.html](http://lists.preshweb.co.uk/pipermail/dancer-users/2014-September/004044.html)