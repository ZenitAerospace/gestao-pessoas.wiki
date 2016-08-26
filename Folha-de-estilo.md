# STYLE SHEET

In this document you will see how to program using pre set technics about the code, organization of files and more.

* [1. Identation and spacing](#1-indentation-and-spacing)
* [2. Syntax](#2-syntax)
* [3. Naming](#3-naming)
* [4. Comments](#4-comments)
* [5. Classes and modules](#5-classes-and-modules)
* [6. Exceptions](#6-exceptions)
* [7. Collections](#7-collections)
* [8. References](#8-references)

# 1. Indentation and Spacing

* Indentations levels are defined with a hard tab, which size is of two Spacings.

```Ruby

#right
def enterprise_group_ranking
  @quantity = params[:sanctions_count]
  @enterprises = Enterprise.where(sanctions_count: @quantity).paginate(:page => params[:page], :per_page => 10)
end
```
* There are only one statement per line.

```Ruby
# wrong
puts 'testcase'; # superfluous semicolon

puts 'test'; puts 'case' # two expressions on the same line

#right
puts 'testcase'

puts 'test'
puts 'case'
```

* Classes with no body definitions are not defined in a single-line format.

```Ruby
#wrong
PaymentClass = Class.new(Payment)

#right
class Payment < ActiveRecord::Base
  #content starts here
end
```

* Methods also must not be defined in a single-line format.

```Ruby
#wrong
def refresh!; something; something_else; end

#right
def refresh!
  s = SanctionType.find_by_description(self.description)
end
```

* Spaces are used after:
  * commas
  * colons
  * operators
  * semicolons
  * around {, [, ( and before }, ] and )
  * Spaces are also used before operators.
  * The exception regarding operators is the exponent operator.
  * No spaces are used after `!`.

```Ruby
#wrong
array = [element1,element2,element3]

puts "(I'm a string)"
puts "[I'm a string]"
puts "{I'm a string}"

range1 = ( 1 .. 10 )

exponent_variable = 2 ** 5

false_boolean = ! true

#right
array = [ element1, element2, element3 ]

puts "( I'm a word )"
puts "[ I'm a string ]"
puts "{ I'm a string }"

range1 = (1..10)

exponent_variable = 2**5

false_boolean = !true
```

* No spaces are used inside range operators.
* The **when** statement is indented one level deeper than **case** statement.

```Ruby
#wrong
case
when variable.action == ''
  puts 'Case 1'
when variable.action == 'variable_action'
  puts 'Case 2'
when variable.action == 'wrong_variable.action'
  puts 'Case 3'
else
  variable.action
end

#right
case
  when variable.action == ''
    puts 'Case 1'
  when variable.action == 'variable_action'
    puts 'Case 2'
  when variable.action == 'wrong_variable_action'
    puts 'Case 3'
  else
    variable.action
end

```

* Methods are separated between them with empty lines. There are no empty lines between the method definition and its scope.

```Ruby
#wrong
def enterprise_group_ranking

  @quantity = params[:sanctions_count]
  @enterprises = Enterprise.where(sanctions_count: @quantity).paginate(:page => params[:page], :per_page => 10)

end
def payment_group_ranking

  @quantity = params[:payments_count]
  @enterprises = Enterprise.where(payments_count: @quantity).paginate(:page => params[:page], :per_page => 10)

end

#right
def enterprise_group_ranking
  @quantity = params[:sanctions_count]
  @enterprises = Enterprise.where(sanctions_count: @quantity).paginate(:page => params[:page], :per_page => 10)
end

def payment_group_ranking
  @quantity = params[:payments_count]
  @enterprises = Enterprise.where(payments_count: @quantity).paginate(:page => params[:page], :per_page => 10)
end
```

* Each line is limited to 80 characters.

```Ruby
#wrong
long_variable = "here_have_a_very_long_string_to_exemplify_a_line_thats_have_more_than_80_characters."

#right
long_variable = "here_have_a_very_long_string_to_exemplify_a_line_thats_have_80_characters."
```

* Align the elements of an array that appears in more than one line.

```Ruby
#wrong
a_long_array = [ element1, element2, element3, element4, element5, element6,
element7, element8, element9, element10, element11 ]

#right
a_long_array = [ element1, element2, element3, element4, element5, element6,
                 element7, element8, element9, element10, element11 ]

```

# 2. Syntax

* `::` is used only for constants and constructors. Not for regular method invocation.

```Ruby
#wrong
PaymentClass::payment_class_method

#right
PaymentClass.payment_class_method
EnterpriseModule::EnterpriseSomeClass::SOME_CONST
```

* `each` must be used instead of `for`, unless it is unavoidable.

```Ruby
#wrong
def last_sanction
  sanctions = [ "section1","section2","section3" ]

  for sanction in sanctions
    puts sanction
  end
end

#right
def last_sanction
  sanctions = [ "section1","section2","section3" ]

  sanctions.each do |sanction|
    puts sanction
  end
end
```

* Use `if`/`else` statement to express conditions. The condition of a `if`/`else` statement is written on the same line and without parenthesis, and the body of an `if`/`else` statement is not closed by `{}`.

```Ruby
#wrong
if ( 5 > 4 )
  puts "It's true"
end

#right
if 5 > 4
  puts "It's true"
end

```

* Only one expression per line is used in the body of a constructor, like `if`/`else`.
[comment]: # (* The nested form `if` x;... must not be used.)
* Ternary Operator ?: must not be used. `if`/`then`/`else`/`end` must be used instead.
* The operator `not` must be used instead of `!`.
* The operators `&&` and `||` must not be used. Instead, are used the keywords `and` and `or`.

```Ruby
#wrong
if 5 > 4 && 6 > 5
  puts "It's true"
end

if 5 > 4 || 6 > 5
  puts "It's true"
end

#right

if 5 > 4 and 6 > 5
  puts "It's true"
end

if 5 > 4 or 6 > 5
  puts "It's true"
end

```

* `unless` must be used instead of `else`.

# 3. Naming

* Names are defined in **english**.

* snake_case is used for:
  * symbols
  * methods
  * variables
  * naming files
  * naming directories

```Ruby
  #wrong
def LastPayment
  puts paymentVariable
end

#right
def last_payment
  puts payment_variable
end
```

```Ruby
#wrong
sanctioType.rb

#right
sanction_type.rb
```

```Ruby
#wrong
App/allModels/sanction_type.rb

#right
app/all_models/sanction_type.rb
```
* camelCase is used for classes.

```Ruby

#wrong
class User_controller < ActiveRecord::Base
  #class content
end

#right
class UserController < ActiveRecord::Base
  #class content
end

```

* SCREAMING_SNAKE_CASE is used for constants and global variables.

```Ruby
#wrong
constant_sanction = "I'm a constant"

#right
CONSTANT_SANCTION = "I'm a constant"
```

# 4. Comments

* Comments are written in english.

[comment]: # (Comment Annotations)

# 5. Classes and Modules

* Classes must have a consistent structure. The class definition is followed by, in this order: `extend`and `include`, inner classes, constants, attribute macros, other macros (if any), public class methods, initializations, public instance methods, and, near the end, protected and private methods.

```Ruby
class Payment
  # extend and include go first
  extend SomeModule
  include AnotherModule

  # inner classes
  CustomErrorKlass = Class.new(StandardError)

  # constants are next
  SOME_CONSTANT = 20

  # afterwards we have attribute macros
  attr_reader :name

  # followed by other macros (if any)
  validates :name

  # public class methods are next in line
  def self.some_method
    #content starts here
  end

  # initialization goes between class methods and other instance methods
  def initialize
    #content starts here
  end

  # followed by other public instance methods
  def some_method
    #content starts here
  end

  # protected and private methods are grouped near the end
  protected

  def some_protected_method
    #content starts here
  end

  private

  def some_private_method
    #content starts here
  end

end
```

* Multi-line classes must not be nested. Instead, each class must have its own file.

```Ruby
# wrong

# foo.rb
class User
  class Payment
    # 30 methods inside
  end

  class State
    # 20 methods inside
  end
  # 30 methods inside
end

# right

# foo.rb
class User
  # 30 methods inside
end

# foo/bar.rb
class User
  class Payment
    # 30 methods inside
  end
end

# foo/car.rb
class User
  class State
    # 20 methods inside
  end
end

```

* Modules should be preferred instead of classes, if they only have class methods. A class should only be created if it makes sense to do so.

```Ruby
# wrong
class UserClass
  def self.some_method
    # content starts here
  end

  def self.some_other_method
    #content starts here
  end
end

# right
module SomeModule
  module_function

  def some_method
    #content starts here
  end

  def some_other_method
    #content starts here
  end
end

```

* Visibility levels to methods, like **public**, **protected**, **private**, must be used properly, depending on the method and its functionality and objective.

* The visibility method must be indented on the same level as the method they apply to. One blank line must be used above and below the visibility level.

```Ruby
class Payment
  def public_method
    #content starts here
  end

  private

  def another_private_method
    #content starts here
  end
end
```

* `self.method` must be used to define class methods.

```Ruby
Class User
  self.user_self_method
    #content starts here
  end
end
```

# 6. Exceptions

* Exceptions are signaled with the fail method. The raise method must be used only when purposely raising the exception.

* **RuntimeError** must not be explicitly specified in **fail**/**raise**.

* **fail**/**raise** must not be used with an exception instance, instead being used with an exception and a message as arguments.

```Ruby
# wrong
fail PaymentException.new('message')
# Note that there is no way to do `fail SomeException.new('message'), backtrace`.

# right
fail PaymentException, 'message'
# Consistent with `fail SomeException, 'message', ba´cktrace`.
```

# 7. Collections

* Array and hash creation notation must be used in its literal form.

```Ruby
# wrong
array = %w(here have an array)

# right
array = [ 'here',  'have',  'an', 'array' ]
```

* Comma after the last item of an array or hash must not be used.

```Ruby
# wrong
array = [ 'here',  'have',  'an', 'array
', ]

# right
array = [ 'here',  'have',  'an', 'array' ]
```

* `first` and `last` must be used accessing the first or last item of an array or hash, instead of [0] or `[-1]`.

```Ruby
#wrong
First_element = array[0]

#right
First_element = array.first
```

* Symbols must be used instead of strings as hash keys, unless for some reason unavoidable.

```Ruby
# wrong
hash = { key1: 1, key2: 2, key3: 3 }

# right
hash = { 'key1' => 1, 'key2' => 2, 'key3' => 3 }
```

* Hash keys must follow the syntax below , being composed by a colon, followed by symbol name, a hash rocket and then the value.

```Ruby
#wrong
hash = { key1: 1, key2: 2, key3: 3 }

# right
hash = { :key1 => 1, :key2 => 2, :key3 => 3 }
```

# 8. References

https://github.com/bbatsov/rails-style-guide
