*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 05

## Description

Sixth module of the C++ series at 42. Bureaucrats with a grade from 150 (lowest) to 1 (highest) sign and execute forms, and every rule they break throws an exception.

**What it covers:** exceptions, `try` / `catch`, nested exception classes, abstract classes, a simple factory.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `bureaucrat` | `Bureaucrat`, with grade checks that throw `GradeTooHighException` and `GradeTooLowException`. |
| `ex01` | `bureaucrat_signing_forms` | `Form`, which a bureaucrat can sign only with a high enough grade. |
| `ex02` | `bureaucrat_signing_forms` | Abstract `AForm` and three concrete forms: shrubbery creation, robotomy request and presidential pardon. |
| `ex03` | `intern` | `Intern`, which creates the right form from its name. |

Exercise 03 reuses the classes of exercise 02, so keep the whole repository together.

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp05.git
cd cpp05/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./intern
Intern default constructor called

AForm parameterized constructor called
RobotomyRequestForm parameterized constructor called
Intern creates Robotomy Request
...
```

## Resources

- [ISO C++ FAQ: exceptions and error handling](https://isocpp.org/wiki/faq/exceptions)
- [cppreference: `std::exception`](https://en.cppreference.com/w/cpp/error/exception)
- [Subject of the module](en.subject.cpp05.pdf) (PDF)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
