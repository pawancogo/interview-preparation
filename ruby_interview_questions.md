# Ruby Interview Questions

This document contains interview questions for Ruby developers, categorized by experience level: Basic, Medium, High, and Advanced.

## Basic Level

1. What is Ruby? Describe its key features.
2. How do you install Ruby on your system?
3. What is IRB (Interactive Ruby Shell)? How do you use it?
4. Explain the difference between `puts` and `print` in Ruby.
5. What are Ruby variables? How do you declare them?
6. What are the different data types in Ruby?
7. How do you create and use arrays in Ruby?
8. What are hashes in Ruby? How do they differ from arrays?
9. Explain string interpolation in Ruby.
10. What are symbols in Ruby? How are they different from strings?
11. How do you write a simple if-else statement in Ruby?
12. What are loops in Ruby? Give examples of `for`, `while`, and `each`.
13. What is a method in Ruby? How do you define and call one?
14. Explain the concept of nil in Ruby.
15. How do you handle exceptions in Ruby using `begin-rescue`?
16. What is the difference between `raise` and `throw` in Ruby?
17. How do you use the `case` statement in Ruby?
18. Explain the `unless` statement and its use cases.
19. What are ranges in Ruby? How do you create them?
20. How do you convert between data types in Ruby? (e.g., to_i, to_s)
21. What is the `defined?` operator in Ruby?
22. How do you use the ternary operator in Ruby?
23. Explain the `||=` operator (or-equals).
24. What are constants in Ruby? How do they differ from variables?
25. How do you comment code in Ruby?

### Practical Questions

1. Write a Ruby program to print "Hello, World!" using `puts`.
2. What will be the output of `puts "Ruby".reverse`?
3. Write a Ruby script to check if a number is even or odd.
4. Create an array of numbers from 1 to 10 and print only the even ones.
5. Write a Ruby code to concatenate two strings.
6. What is the output of `[1,2,3].map { |x| x * 2 }`?
7. Write a method that takes two arguments and returns their sum.
8. How do you handle a division by zero error in Ruby?
9. Write a Ruby program to read a file and print its contents.
10. What will `nil.nil?` return? Explain.

## Medium Level

1. What is object-oriented programming in Ruby? Explain classes and objects.
2. How do you define a class in Ruby? What are instance variables and methods?
3. Explain inheritance in Ruby. How does it work?
4. What are modules in Ruby? How do they differ from classes?
5. How do you include a module in a class? Explain mixins.
6. What is the difference between `include` and `extend`?
7. Explain the concept of duck typing in Ruby.
8. What are blocks, procs, and lambdas in Ruby? How do they differ?
9. How do you use the `yield` keyword in Ruby?
10. What is metaprogramming in Ruby? Give an example.
11. Explain the `method_missing` method.
12. How do you work with files in Ruby? (e.g., reading, writing)
13. What are Ruby gems? How do you install and use them?
14. Explain the RubyGems and Bundler.
15. How do you handle concurrency in Ruby? (Threads, Fibers)
16. What is the difference between `require` and `load`?
17. Explain the `attr_accessor`, `attr_reader`, and `attr_writer`.
18. How do you create and use enumerables in Ruby?
19. What are the differences between `map`, `select`, and `reject`?
20. How do you handle dates and times in Ruby?
21. What is the `Time` class in Ruby? How do you use it?
22. Explain the `Date` and `DateTime` classes.
23. How do you parse strings into dates in Ruby?
24. What are Ruby's built-in math operations?
25. How do you use the `Math` module?
26. Explain the concept of namespaces in Ruby.
27. How do you define nested classes in Ruby?
28. What is the `super` keyword in inheritance?
29. How do you override methods in subclasses?
30. Explain polymorphism in Ruby.
31. What are abstract classes in Ruby? (Note: Ruby doesn't have true abstract classes)
32. How do you implement interfaces in Ruby?
33. What is the `Comparable` module? How do you use it?
34. Explain the `Enumerable` module and its methods.
35. How do you sort arrays and hashes in Ruby?
36. What is the `inject` method? Give an example.
37. How do you flatten nested arrays?
38. Explain the `zip` method for arrays.
39. How do you use the `sample` and `shuffle` methods?
40. What are the differences between `merge` and `merge!` for hashes?
41. How do you delete elements from arrays and hashes?
42. Explain the `fetch` method for hashes.
43. How do you check if a key exists in a hash?
44. What is the `default` value for hashes?
45. How do you iterate over hashes with `each`?
46. What are the `keys`, `values`, and `key?` methods?
47. How do you convert arrays to hashes and vice versa?
48. Explain string methods like `upcase`, `downcase`, `capitalize`.
49. How do you split and join strings?
50. What is the `gsub` method for strings?

### Practical Questions

1. Write a Ruby class `Person` with attributes name and age, and a method to display them.
2. Implement inheritance: Create a `Student` class that inherits from `Person` and adds a grade attribute.
3. Write a Ruby program to find the factorial of a number using recursion.
4. How do you sort an array of hashes by a specific key?
5. Write a method that uses blocks to iterate over an array and perform an operation.
6. What will be the output of `{:a => 1, :b => 2}.each { |k,v| puts "#{k}: #{v}" }`?
7. Implement a simple module and include it in a class.
8. Write Ruby code to read a CSV file and print its rows.
9. How do you handle multiple exceptions in a single rescue block?
10. Create a proc and a lambda, and demonstrate the difference in return behavior.

## High Level

1. Explain the Ruby object model. What is the `Object` class?
2. How does method lookup work in Ruby?
3. What are singleton methods and classes in Ruby?
4. Explain the `self` keyword in different contexts.
5. How do you implement operator overloading in Ruby?
6. What is the difference between `==`, `===`, and `eql?`?
7. Explain garbage collection in Ruby.
8. How do you optimize Ruby code for performance?
9. What are Ruby's memory management features?
10. Explain the use of `eval`, `instance_eval`, and `class_eval`.
11. How do you create DSLs (Domain Specific Languages) in Ruby?
12. What is the Ruby Standard Library? Name some useful modules.
13. How do you handle internationalization (i18n) in Ruby?
14. Explain the use of `Struct` and `OpenStruct`.
15. How do you work with regular expressions in Ruby?
16. What are the differences between MRI, JRuby, and Rubinius?
17. How do you profile Ruby applications?
18. Explain the concept of monkey patching in Ruby.
19. How do you ensure thread safety in Ruby?
20. What are the best practices for writing Ruby code?
21. How do you handle encoding in Ruby strings?
22. Explain the use of `Encoding` class.
23. How do you work with binary data in Ruby?
24. What is the `IO` class? How do you read from stdin/stdout?
25. How do you handle file permissions in Ruby?
26. Explain the `Dir` class for directory operations.
27. How do you use the `Pathname` class?
28. What are Ruby's networking capabilities? (Sockets, HTTP)
29. How do you make HTTP requests in Ruby? (Net::HTTP)
30. Explain the use of `URI` class.
31. How do you parse JSON in Ruby?
32. What is the `JSON` library in Ruby?
33. How do you work with XML in Ruby?
34. Explain the `YAML` format and its use in Ruby.
35. How do you serialize objects in Ruby? (Marshal)
36. What is the `CSV` library in Ruby?
37. How do you handle command-line arguments in Ruby? (ARGV)
38. Explain the `OptionParser` class.
39. How do you create command-line scripts in Ruby?
40. What is the `Benchmark` module? How do you use it?
41. How do you measure code execution time?
42. Explain the `Profiler` class.
43. How do you debug Ruby code? (binding.pry)
44. What are Ruby's testing frameworks? (Minitest, RSpec)
45. How do you write unit tests in Ruby?
46. Explain the concept of mocking and stubbing in tests.
47. How do you handle environment variables in Ruby?
48. What is the `ENV` hash?
49. How do you manage configuration in Ruby applications?
50. What are the differences between Ruby versions? (1.8, 1.9, 2.x, 3.x)

### Practical Questions

1. Write a Ruby program to implement a simple cache using a hash.
2. How do you profile a Ruby script for performance bottlenecks?
3. Implement a custom enumerable method like `my_each`.
4. Write Ruby code to parse JSON and handle errors.
5. Demonstrate the use of `eval` safely in a controlled environment.
6. How do you create a DSL for configuration in Ruby?
7. Write a metaclass method that adds functionality to a class.
8. Implement operator overloading for a custom class.
9. How do you use `TracePoint` to log method calls?
10. Write a Ruby extension in C (basic example).

## Advanced Level

1. How does Ruby's garbage collector work? Explain generations.
2. Explain the internals of Ruby's method dispatch.
3. How do you implement custom iterators in Ruby?
4. What is the role of the `TracePoint` API?
5. Explain the use of `Refinements` in Ruby.
6. How do you create and use fibers for cooperative multitasking?
7. What are the differences between processes and threads in Ruby?
8. How do you handle signals in Ruby?
9. Explain the Ruby C API for extending Ruby.
10. How do you write native extensions for Ruby?
11. What is the role of the `Ractor` class in Ruby 3?
12. How do you implement pattern matching in Ruby?
13. Explain the use of `Data` class introduced in Ruby 3.2.
14. How do you work with Ruby's JIT compiler?
15. What are the security considerations when using `eval`?
16. How do you implement custom exceptions in Ruby?
17. Explain the concept of continuations in Ruby.
18. How do you optimize database queries in Ruby applications?
19. What are the advanced features of Ruby's concurrency model?
20. How do you contribute to the Ruby core or ecosystem?
21. Explain the Ruby parser and AST.
22. How do you use the `Ripper` library?
23. What is the `RubyVM` module?
24. How do you access Ruby's internal structures?
25. Explain the use of `ObjectSpace`.
26. How do you implement custom garbage collection?
27. What are weak references in Ruby?
28. How do you handle memory leaks in Ruby?
29. Explain the `GC` module and its methods.
30. How do you implement lazy evaluation in Ruby?
31. What is the `Enumerator` class? How does it work?
32. How do you create infinite enumerators?
33. Explain the `Fiber` class in detail.
34. How do you implement coroutines in Ruby?
35. What is the `Continuation` class?
36. How do you use `callcc` for continuations?
37. Explain the `TracePoint` API in depth.
38. How do you trace method calls in Ruby?
39. What are refinements and how do they work?
40. How do you resolve conflicts with refinements?
41. Explain the `Module#prepend` method.
42. How do you implement aspect-oriented programming in Ruby?
43. What is the `Data` class in Ruby 3.2?
44. How do you use pattern matching with `case`?
45. Explain the `=>` operator in pattern matching.
46. How do you implement custom pattern matchers?
47. What is the `Ractor` class for parallelism?
48. How do you share data between Ractors?
49. Explain the GVL (Global VM Lock) in Ruby.
50. How do you achieve true parallelism in Ruby?
51. Explain the use of `Concurrent::Future` in Ruby.
52. How do you implement actor model in Ruby?
53. What is the `celluloid` gem?
54. How do you handle distributed computing in Ruby?
55. Explain the use of `dRuby` for distributed objects.
56. How do you implement RPC in Ruby?
57. What is the `xmlrpc` library?
58. How do you work with message queues in Ruby? (RabbitMQ)
59. Explain the use of `bunny` gem.
60. How do you implement pub/sub patterns in Ruby?
61. What is the `redis` gem for messaging?
62. How do you handle configuration management in Ruby?
63. Explain the use of `config` gem.
64. How do you implement dependency injection in Ruby?
65. What is the `dry-container` gem?
66. How do you handle application state in Ruby?
67. Explain the use of `state_machine` gem.
68. How do you implement finite state machines?
69. What is the `transitions` gem?
70. How do you handle event-driven programming in Ruby?
71. Explain the use of `wisper` for pub/sub.
72. How do you implement reactive programming in Ruby?
73. What is the `rxruby` gem?
74. How do you work with streams in Ruby?
75. Explain the use of `dry-events`.
76. How do you implement caching in Ruby applications?
77. What is the `dalli` gem for Memcached?
78. How do you use Redis for caching in Ruby?
79. Explain the use of `redis-store`.
80. How do you handle session storage in Ruby?
81. What is the `rack-session` for sessions.
82. How do you implement OAuth in Ruby?
83. Explain the use of `oauth` gem.
84. How do you handle JWT in Ruby?
85. What is the `jwt` gem?
86. How do you implement encryption in Ruby?
87. Explain the use of `openssl` library.
88. How do you handle secure random generation?
89. What is the `securerandom` module?
90. How do you implement digital signatures?
91. Explain the use of `ecdsa` gem.
92. How do you work with certificates in Ruby?
93. What is the `certificate_authority` gem?
94. How do you handle internationalization in Ruby?
95. Explain the use of `i18n` gem.
96. How do you implement localization?
97. What is the `locale` module?
98. How do you handle time zones in Ruby?
99. Explain the use of `tzinfo` gem.
100. How do you implement scheduling in Ruby? (Cron jobs)

### Practical Questions

1. Write a Ruby program using Ractors for parallel computation.
2. Implement pattern matching to parse a data structure.
3. How do you create a native extension and compile it?
4. Demonstrate the use of continuations for control flow.
5. Write Ruby code to handle signals and perform cleanup.
6. Implement a simple pub/sub system using Redis.
7. How do you set up a distributed Ruby application with dRuby?
8. Write a script to monitor memory usage in Ruby.
9. Implement custom garbage collection hooks.
10. How do you contribute a patch to the Ruby core?