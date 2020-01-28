## Introduction
FRUIT promotes Test Driven Development, not Waterfall Model, nor Requirement Driven Development(a term only exists in vendor's Whitepaper).

Fruit made Test Driven Development(TDD), Behavior Driven Development(BDD) possible in FORTRAN code development.

## Write Test First by Fruit
The [[3 Minute Guide|Add-Fruit-to-Your-Diet-in-3-Minutes]] shows one example of Test First development via FRUIT.

## Executable Requirement by Fruit
The tests can be write in the way that the requirements are embedded into the test codes. Then the majority part of the Requirement Document, Test Plan, and Test Report Document can be generated from the execution of the test code.

Here is the way the tests can be written:

```fortran
  subroutine test_**calculator_should_produce_4_when_2_and_2_are_inputs**
    use calculator, only: add
    integer:: result

    call add (2,2,result)
    call assertEquals (4, result)
  end subroutine test_calculator_should_produce_4_when_2_and_2_are_inputs
```

Or if the spec is more complex, it can be stated in a character variable spec :

```fortran
  subroutine test_more_with_spec_in_spec_variable
    use calculator, only: add
    character :: **spec = 'calculation should produce 4.0 when 2.0 and 2.0 &
         are &
         inputs'**
    real:: result, a, b
    a=2.0
    b=2.0

    call add (a,b,result)
    call assertEquals (4.0, result)
  end subroutine test_more_with_spec_in_spec_variable
```
The specification (what feature we try to accomplish), is stated right in the test.

Fruit processor can then generate all software specifications in a report by parsing the test codes:

```
fruit/sample/test >rake spec
(in fruit/sample/test)

All executable specifications from tests:
  calculator
  --
    -- calculator should produce 4 when 2 and 2 are inputs
    -- calculation should produce 4.0 when 2.0 and 2.0
         are
         inputs
    -- calculator should remember previous calculation results
```
Fruit can generate Test Report during each test run :

```
   ..running test: test_calculator_should_produce_4_when_2_and_2_are_inputs
.   ..running test: test_more_with_spec_in_spec_variable
F
   **Un-satisfied spec:
   -- calculation should produce 4.0 when 2.0 and 2.0 are inputs**
```
The specification report can be used to generate Requirement Document, and Test documents.

## Executable requirements have the following benefits:
 - Able to obtain up-to-date and more accurate Requirement Document, and Test documents.
 - Have clear definition of what and when a feature is done.
 - Team focus on test codes and production codes.
 - Reduce document overhead.