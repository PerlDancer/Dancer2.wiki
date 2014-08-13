This is the documentation which finally ends up as Dancer2::Migration POD. 
See Github issue [#583](https://github.com/PerlDancer/Dancer2/issues/583).

# Import syntax

The following import tags are not valid/needed anymore:

```perl
use Dancer2 qw(:syntax);
use Dancer2 qw(:tests);
```

You can set the application name in each of your Dancer2 application modules
if you just want to split up the routes into several files:

```perl
package MyApp::Routes::Account;
use Dancer2 appname => 'MyApp';
```

Otherwise each module becomes a separate Dancer2 application.

# Apps

Dancer2 differs from Dancer1 with respect to handling modules. By default each module is a new app with its own namespace and variables.

Different modules can be tied into the same app by setting the appname directive explicitly:
```perl
package myapp;
use Dancer2 appname="Foo";
use myapp::admin;

hook before => sub {
    var db => "...";
};

prefix undef;
get '/' => sub {...};

1;

package myapp::admin;
use Dancer2 appname="Foo";

prefix '/admin';
get '/' => sub {...};
```

Without the appname directive, myapp::admin would not have access to var->{db}, in fact, when accessing "/admin" the before hook would not be executed.

# Plugins

## plugin_setting

Cannot be called anymore outside `register` or `on_plugin_import`.

# Tests

Use `Plack::Test` for tests.

## Logs

We cannot use `read_logs` anymore as with `Dancer2::Test`.

# TODO list 
This list things we need to do in the D2 eco system before we can recommend it as 
Dancer 1 replacement for the public.

* Plack::Test documentation #656
* Walk through documentation and amend copy&waste from Dancer1


