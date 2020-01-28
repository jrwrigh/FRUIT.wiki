#### 1. Download and untar/unzip the archive file

`unzip fruit_2.1.1.zip`

or

`tar -zxvf fruit_2.1.1.tar.gz`

You can start the Add Fruit to Your Diet in 3 Minutes now

If you want to do the Add Fruit in your Diet in 20 Minutes , follow on...

#### 2. Put Ruby in your path.

```
lap1:~/workspace/fruit/fruit_processor_gem chen$ ruby --version
ruby 1.8.6 (2007-03-13 patchlevel 0) [i686-darwin8.10.1]
lap1:~/workspace/fruit/fruit_processor_gem chen$ which ruby
/usr/local/bin/ruby
```
#### 3. Install rake gem

```
lap1:~/workspace/fruit/fruit_processor_gem chen$ sudo gem install rake
Password:
Bulk updating Gem source index for: http://gems.rubyforge.org
Successfully installed rake-0.8.1
Installing ri documentation for rake-0.8.1...
Installing RDoc documentation for rake-0.8.1...
lap1:~/workspace/fruit/fruit_processor_gem chen$ which rake
/usr/local/bin/rake
```
#### 4. Install fruit_processor gem

```
lap1:~/workspace/fruit/fruit_processor_gem chen$ sudo rake install
(in /Users/chen/workspace/fruit/fruit_processor_gem)
generated latest version
gem install pkg/fruit_processor-2.1.1.gem
Successfully installed fruit_processor, version 2.1.1
Installing ri documentation for fruit_processor-2.1.1...
Installing RDoc documentation for fruit_processor-2.1.1...
lap1:~/workspace/fruit/fruit_processor_gem chen$
```
#### 5. Customize FORTRAN compiler if necessary in rake_base.rb

```
$compiler = 'ifort'
```

#### 6. Build and run all the test

```
lap1:~/workspace/fruit chen$ rake clobber
(in /Users/chen/workspace/fruit)
lap1:~/workspace/fruit chen$ ls
CVS                     ROOT_ANCHOR             fruit_processor_gem     rakefile                src
INSTALL                 doc                     rake_base.rb            sample                  test
lap1:~/workspace/fruit chen$ rake
```