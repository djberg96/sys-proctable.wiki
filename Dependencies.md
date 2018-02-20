## Ruby

As of version 1.2.0, the sys-proctable gem requires Ruby 2.0 or later. This is because it now uses the baked in keyword arguments.

But really, if you're using anything less than Ruby 2.2 in any sort of production environment at this point, well, please reconsider.

## FFI

Technically the FFI gem is not a dependency for every operating system. It is currently only needed for OSX and FreeBSD. Setting it as a universal dependency was done to simplify gem creation, and eliminate the need to release platform-specific gems. One of the driving forces behind this was Bundler, which never could get its act together when it came to this gem.

Issues like https://github.com/bundler/bundler/issues/5536 (which was never really solved, btw) were a nuisance, and telling people to tweak their bundle config over and over became tiresome.

In any case, if you're on a platform other than OSX or FreeBSD, and you want to bypass the FFI dependency, just use the `--force` option during a `gem install`.