## Ruby

As of version 1.2.0, the sys-proctable gem requires Ruby 2.0 or later. This is because it now uses the baked in keyword arguments.

But really, if you're using anything less than Ruby 2.2 in any sort of production environment at this point, well, please reconsider.

## FFI

Technically the FFI gem is not a dependency for every operating system. It is currently only needed for OSX and FreeBSD. Setting it as a universal dependency was done to simplify gem creation, and eliminate the need to release platform-specific gems. One of the driving forces behind this was Bundler, which never could get its act together when it came to this gem.

Issues like https://github.com/bundler/bundler/issues/5536 (which was never really solved, btw) were a nuisance, and telling people to tweak their bundle config over and over became tiresome.

In any case, if you're on a platform other than OSX or FreeBSD, and you want to bypass the FFI dependency, just use the `--force` option during a `gem install`.

Of course, if you already have FFI as a dependency for some other gem in your project (quite possible), then this is a non-issue in practice.

## RSpec

As of version 1.2.0 the test suite was switched from test-unit2 to rspec. This was both because of occasional, obscure issues caused by conflicts between the stdlib and the test-unit2 gem, but also because rspec appears to be the preferred testing gem of choice these days.

Note that this is only a development dependency. You do not need it to install the sys-proctable gem.