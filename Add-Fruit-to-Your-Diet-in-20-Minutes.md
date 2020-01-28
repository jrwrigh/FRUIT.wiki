**This is the second part of the FRUIT tutorial. First part is: [[Add Fruit to Your Diet in 3 Minutes|Add-Fruit-to-Your-Diet-in-3-Minutes]]**

OK. Now we've done a simple example. However, life is not quite easy... Relax, here are some more Fruit for you.

## Prerequisite
Follow instructions at [[Installation Guide|Installation-Guide]] from step 2.

## Fruit Samples
OK. Let's do one example that fully explore FRUIT features...

#### 1. You have 2 test files in the directory: `calculator_test.f90` file, and `module_b_test.f90`.
`calculator_test.f90`:

```fortran
module calculator_test
  use fruit
contains
  ! setup_before_all
  ! setup = setup_before_each
  subroutine setup
  end subroutine setup

  ! teardown_before_all
  ! teardown = teardown_before_each
  subroutine teardown
  end subroutine teardown

  subroutine test_calculator_should_produce_4_when_2_and_2_are_inputs
    use calculator, only: add
    integer:: result

    call add (2,2,result)
    call assertEquals (4, result)
  end subroutine test_calculator_should_produce_4_when_2_and_2_are_inputs

  subroutine test_more_with_spec_in_spec_variable
    use calculator, only: add
    character :: spec = 'calculation should produce 4.0 when 2.0 and 2.0 &
         are &
         inputs'
    real:: result, a, b
    a=2.0
    b=2.0

    call add (a,b,result)
    call assertEquals (4.0, result)
  end subroutine test_more_with_spec_in_spec_variable

  subroutine test_calculator_should_remember_previous_calculation_results
    call add_success
  end subroutine test_calculator_should_remember_previous_calculation_results

end module calculator_test
```

`module_b_test.f90` :

```fortran
module module_b_test
contains
  subroutine test_another_module_module_can_be_in_other_directories
    use fruit
    use calculator, only: add
    integer:: result, a, b
    a=2
    b=2

    call add (a,b,result)
    call assertEquals (4, result)
  end subroutine test_another_module_module_can_be_in_other_directories
end module module_b_test
```

#### 2. Modify `rakefile` if necessary:

```ruby
require 'rubygems'
require 'fruit_processor'

# include this if there is generated code in this dir
FruitProcessor.new.pre_process

$goal='calculator_fruit_driver'

$lib_bases = {'fruit' => FruitProcessor.new.build_dir,
  'calculator' => nil}

task :default => [$goal, :deploy, :spec]

task :gen do
  FruitProcessor.new.pre_process
end

task :spec do
  FruitProcessor.new.spec_report
end

#file ['calculator_test.o', 'module_b_test.o']  => '/users/chena/workspace/sourceforge_fruit/build/libfruit.a'
#file 'calculator_test.o'  => '/users/chena/workspace/sourceforge_fruit/build/libfruit.a'

load "#{FruitProcessor.new.base_dir}/rake_base.rb"
include RakeBase
```

**Note:**
1) You don't need to specify newly added FORTRAN modules in the rakefile, unless you want to specify the specific build order
2) By include the RakeBase at the end of the file, you include all the default build targets specified in the <fruit>/rake_base.rb file

#### 3. Use fruit processor to generate `fruit_basket_gen.f90` file. It contains all the testing modules and methods in the current directory.

`prj/fruit/sample/test > rake gen`

It will generate `fruit_basket.f90`:

```fortran
module fruit_basket_gen
  use fruit
contains
  subroutine calculator_test_all_tests
    use calculator_test

    call setup
    write (*, *) "  ..running test: test_calculator_should_produce_4_when_2_and_2_are_inputs"
    call set_unit_name ('test_calculator_should_produce_4_when_2_and_2_are_inputs')
    call test_calculator_should_produce_4_when_2_and_2_are_inputs
    if (.not. is_last_passed()) then
      write(*,*)
      write(*,*) '  Un-satisfied spec:'
      write(*,*) '  -- calculator should produce 4 when 2 and 2 are inputs'
      write(*,*)
    end if
    call teardown

    call setup
    write (*, *) "  ..running test: test_more_with_spec_in_spec_variable"
    call set_unit_name ('test_more_with_spec_in_spec_variable')
    call run_test_case(test_more_with_spec_in_spec_variable)
    if (.not. is_last_passed()) then
      write(*,*)
      write(*,*) '  Un-satisfied spec:'
      write(*,*) '  -- calculation should produce 4.0 when 2.0 and 2.0 &
       are &
       inputs'
      write(*,*)
    end if
    call teardown
  end subroutine calculator_test_all_tests

  subroutine module_b_test_all_tests
    use module_b_test

    write (*, *) "  ..running test: test_another_module_module_can_be_in_other_directories"
    call set_unit_name ('test_another_module_module_can_be_in_other_directories')
    call run_test_case(test_another_module_module_can_be_in_other_directories)
    if (.not. is_last_passed()) then
      write(*,*)
      write(*,*) '  Un-satisfied spec:'
      write(*,*) '  -- another module module can be in other directories'
      write(*,*)
    end if

  end subroutine module_b_test_all_tests

  subroutine fruit_basket
    call calculator_test_all_tests
    call module_b_test_all_tests
  end subroutine fruit_basket

end module fruit_basket_gen
```

#### 4. Fruit processor will also generate another driver file `fruit_driver_gen.f90`, where the main program is.

```fortran
program fruit_driver_gen
  use fruit
  use fruit_basket_gen
  call init_fruit
  call fruit_basket
  call fruit_summary
end program fruit_driver_gen
```
This is the main program that will run all tests in the fruit baskets. It is recommended to have one driver program per project.

#### 5. Now build (assume you have built the fruit library by issuing rake at the project directory, see [[Installation Guide|Installation-Guide]])

```
fruit/sample >ls
CVS  rakefile  src  test
fruit/sample >rake
(in fruit/sample)
cd src;rake
/users/chena/opt/gem-repository/gems/rake-0.7.3/lib/rake.rb:725: warning: Insecure world writable dir /opt/lsf in PATH, mode 040777
(in /users/chena/workspace/sourceforge_fruit/sample/src)
cd test;rake;./calculator_fruit_driver
(in /users/chena/workspace/sourceforge_fruit/sample/test)

All executable specifications from tests:
  calculator
  --
    -- calculator should produce 4 when 2 and 2 are inputs
    -- calculation should produce 4.0 when 2.0 and 2.0
         are
         inputs
    -- calculator should remember previous calculation results

  module_b
  --
    -- another module module can be in other directories


 Test module initialized

    . : successful assert,   F : failed assert

   ..running test: test_calculator_should_produce_4_when_2_and_2_are_inputs
.   ..running test: test_more_with_spec_in_spec_variable
F
   Un-satisfied spec:
   -- calculation should produce 4.0 when 2.0 and 2.0 are inputs

   ..running test: test_calculator_should_remember_previous_calculation_results
.   ..running test: test_another_module_module_can_be_in_other_directories
.

     Start of FRUIT summary:

 Some tests failed!

   -- Failed assertion messages:
[test_more_with_spec_in_spec_variable]: Expected [4.000000], Got [4.100000]
   -- end of failed assertion messages.

 Total asserts :              4
 Successful    :              3
 Failed        :              1
Successful rate:    75.00%

 Successful asserts / total asserts : [            3 /           4  ]
 Successful cases   / total cases   : [            1 /           2  ]
   -- end of FRUIT summary
fruit/sample >
```

You will see all `.o` files, and program files are generated in test directory:

```
groucho: /users/chena/workspace/sourceforge_fruit/sample/test >ls -ltr
total 504
-rwxrwxrwx  1 chena softeng    343 2008-01-10 17:36 module_b_test.f90
drwxrwxrwx  3 chena softeng   4096 2008-01-16 15:38 generated_sample
drwxrwxrwx  2 chena softeng   4096 2008-01-16 15:40 CVS
-rwxrwxrwx  1 chena softeng   1056 2008-01-16 18:28 calculator_test.f90
-rwxrwxrwx  1 chena softeng    638 2008-01-18 12:18 rakefile
-rwxrwxrwx  1 chena softeng   2259 2008-01-18 12:26 fruit_basket_gen.f90
-rwxrwxrwx  1 chena softeng    148 2008-01-18 12:26 fruit_driver_gen.f90
-rwxrwxrwx  1 chena softeng   1500 2008-01-18 12:26 calculator_test.o
-rwxrwxrwx  1 chena softeng    864 2008-01-18 12:26 module_b_test.o
-rwxrwxrwx  1 chena softeng   5272 2008-01-18 12:26 fruit_basket_gen.o
-rwxrwxrwx  1 chena softeng    988 2008-01-18 12:26 fruit_driver_gen.o
-rwxrwxrwx  1 chena softeng 459999 2008-01-18 12:26 calculator_fruit_driver
```
All the library files, and mod files are in the <fruit>/build directory:

```
groucho: /users/chena/workspace/sourceforge_fruit >ls -l build
total 132
lrwxrwxrwx  1 chena softeng    76 2008-01-18 12:26 calculator_fruit_driver -> /users/chena/workspace/sourceforge_fruit/sample/test/calculator_fruit_driver
-rwxrwxrwx  1 chena softeng  1078 2008-01-18 12:12 calculator.mod
-rwxrwxrwx  1 chena softeng 15467 2008-01-18 12:26 calculator_test.mod
-rwxrwxrwx  1 chena softeng   929 2008-01-18 12:26 fruit_basket_gen.mod
-rwxrwxrwx  1 chena softeng 18230 2008-01-18 12:12 fruit_data_test.mod
lrwxrwxrwx  1 chena softeng    58 2008-01-18 12:13 fruit_driver -> /users/chena/workspace/sourceforge_fruit/test/fruit_driver
-rwxrwxrwx  1 chena softeng 28659 2008-01-18 12:12 fruit.mod
-rwxrwxrwx  1 chena softeng 19123 2008-01-18 12:12 fruit_test.mod
-rwxrwxrwx  1 chena softeng  6086 2008-01-18 12:12 fruit_util.mod
-rwxrwxrwx  1 chena softeng 18993 2008-01-18 12:12 fruit_util_test.mod
lrwxrwxrwx  1 chena softeng    67 2008-01-18 12:24 libcalculator.a -> /users/chena/workspace/sourceforge_fruit/sample/src/libcalculator.a
lrwxrwxrwx  1 chena softeng    55 2008-01-18 12:13 libfruit.a -> /users/chena/workspace/sourceforge_fruit/src/libfruit.a
-rwxrwxrwx  1 chena softeng   349 2008-01-18 12:26 module_b_test.mod
lrwxrwxrwx  1 chena softeng    48 2008-01-18 12:24 sample -> /users/chena/workspace/sourceforge_fruit/sample/
lrwxrwxrwx  1 chena softeng    41 2008-01-18 12:13 sourceforge_fruit -> /users/chena/workspace/sourceforge_fruit/
groucho: /users/chena/workspace/sourceforge_fruit >
```
#### 6. Other rake targets:

```ruby
# clean all .o and generated file
rake clean
# more thorough clean
rake clobber
# generate spec from tests
rake spec
# generate fruit basket and drivers
rake gen
# build everything and deploy
rake
```
#### 7. Just generate fruit basket and drivers

`fruit/bin >./fruit_process.rb /users/chena/workspace/sourceforge_fruit/sample/test/`