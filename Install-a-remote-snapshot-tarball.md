We recommend using the stable releases of the different Rubies, but sometimes you may want to install a current snapshot.  One frequent use of this is when you report issues to the Ruby implementations and are asked to verify if the issue is fixed or still present in a recent build.

To install a remote snapshot use the `-u` command line option, and add the correct **URL**, **implementation name**, and **version**.

You may want to use the `-c` option to avoid caching the snapshot for the next download since you will probably want a fresh download the next time you install the snapshot.

For example to install the latest snapshot of JRuby 9K:

    ruby-install -u http://ci.jruby.org/snapshots/master/jruby-bin-9.1.0.0-SNAPSHOT.tar.gz jruby 9.1.0.0-SNAPSHOT

Or with the `-c` option

    ruby-install -c -u http://ci.jruby.org/snapshots/master/jruby-bin-9.1.0.0-SNAPSHOT.tar.gz jruby 9.1.0.0-SNAPSHOT

Most Ruby implementations have recent snapshots.  Please update the list below:

* https://cache.ruby-lang.org/pub/ruby
* http://ci.jruby.org/