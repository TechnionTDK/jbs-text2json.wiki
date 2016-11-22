# Initial description for Sprint 1

There is no need for a library, but a single well-written Java project.

1. The code should reside within a Gradle project.

1. Producing jsons for the following texts:

Text | URL
------------ | -------------
...| ...

3. Raw text may reside in this repo.

1. Output json should reside in a separate repo called **jbs-text**. The repo should have a well-organized directory structure that we should define together with Oren.

1. Testing - a comprehensive set of automatic JUnit tests should be developed to verify the correctness of the parsers.

1. Modularity - each parser should defined in a separate unit of code (class).

1. Reusability - common parsing (and testing) functionality should be shared among the parsers.

1. Extensibility - it should be easy to add another parser for a different raw text.