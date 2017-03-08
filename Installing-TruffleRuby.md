## Install

### MacOS

First go to http://www.oracle.com/technetwork/oracle-labs/program-languages/downloads/index.html, click the "Accept License Agreement" radio button and download "GraalVM preview for Mac OS X (0.20)."

```bash
cd ~/.rubies
tar -xzf ~/Downloads/graalvm-0.20-macosx-amd64-jdk8.tar.gz
cd graalvm-0.20/lib
ln -s ../language/ruby/lib/mri
```

## Verify

Reload `chruby`!

Then run

```bash
chruby graalvm-0.20
ruby -v
```

This should display

```
truffleruby SNAPSHOT, like ruby 2.3.1 <Java HotSpot(TM) 64-Bit Server VM 1.8.0_111-b14 with Graal> [darwin-x86_64]
```

Running

```bash
ruby -e 'puts "Hello, world!"'
```

should display

    Hello, world!
