
Here are my infrastructure recommendations for supporting our goal of writing distributable, maintainable software that other clients can consume and enjoy. These recommendations will facillitate this goal from end-to-end: from dependency management to deployment. I'm making these recommendations based on personal experience, research, and discussions with others, but my conclusions are by no means authoritative. Please edit/discuss if you have other ideas :)

# Table of Contents


- [Package management](#package-management)
- [Version Control](#version-control)
  - [Git Hooks](#git-hooks)
  - [Code hosting](#code-hosting)
- [Code](#code)
  - [Project structure ](#project-structure-)
  - [Style guide and Formatting](#style-guide-and-formatting)
  - [Documentation](#documentation)
    - [Convention](#convention)
    - [Tooling](#tooling)
  - [Linting](#linting)
  - [Typing](#typing)
  - [Testing](#testing)
- [Issue Tracking](#issue-tracking)
- [Deployment](#deployment)
- [Continuous Integration and Pipelines](#continuous-integration-and-pipelines)

# Package management

Unless there are strong objections, I think we should use [Nix][nix_pkg_intro] to handle package management.
Nix is a purely functional package manager that allows atomic, contained, deterministic dependency management for MacOS and Linux machines.
This is advantageous over solutions like pip, which are very machine-dependent.

Nix allows builds with non-Python dependencies, plus multiple versions of libraries conflict-free, and does so without overwriting anything on the user's system.

The drawback to this is that the syntax is verbose and sometimes esoteric with less than stellar documentation (in my opinion). If this turns out to be a problem, we can seek something simpler (e.g. conda).

# Version Control

## Git Hooks

I recommend we use a client-side [push-hook][git_push_hook] for [linting](#linting) and [testing](#testing). This will help us catch small mistakes before they can interfere with the build process. 

## Code hosting

I think it's fine to continue hosting in [MISL's Github repository][misl_github]. [Gitlab][git_lab] is also free for University of Washington staff, and has some advantages in terms of issue tracking, but I think cohesion with the rest of the MISL ecosystem is more important.

# Code

## Project structure 

I recommend using the [Hitchhiker's Guide to Python: Structuring Your Project][project_structure_py] format, originally described by Kenneth Reitz (author of the [Requests library][requests_py]-- one of the most elegant and pythonic libraries I've ever used-- to the extent that I read its source code for fun 😅).

For example:
```python
README.md
LICENSE.txt
setup.py
setup.cfg
nanoporeters/__init__.py
nanoporeters/core.py
nanoporeters/helpers.py
nanoporeters/.../
docs/conf.py
docs/index.rst
tests/test_basic.py
tests/test_advanced.py
```

## Style guide and Formatting

Consistent coding styles make code easier to maintain and easier for newcomers to contribute to.

I recommend using [Black library](black_py) for style-enforcement and code formatting. It's a very opinionated code formatter that enforces a subset of [PEP 8][pep_8] guidelines. I think using Black will be easier for us than checking and maintaining a separate MISL style guide.

  - Style consistency makes code more maintainable.
  - (Bonus: Black is recommended by the author of the [Requests library, Kenneth Reitz][requests_py], which is one of the most elegant, pythonic libraries I've ever used (I read its source code for fun :) )

## Documentation

### Convention
I recommend abiding by Python's documentation proposal [PEP 257][pep_257]. Specifically, following the [numpy documentation convention](https://numpydoc.readthedocs.io/en/latest/format.html). I prefer the numpy convention over other conventions because it's easier to read (in my opinion), and also can transpile to the Google or Sphinx styles.

Here's an example of how the numpy convention looks:

```python
def polymerase_chain_reaction(dna: DNA, enzyme: Enzyme, cycles=10) -> List[DNA]:
    """Performs a polymer chain reaction on some DNA, copying it a bunch of times.
    
    Parameters
    ----------
    dna : DNA
        The DNA to be sequenced and copied.
    enzyme : Enzyme
        The specific polymerase to use in the PCR reaction.
    cycles : int, optional
        The number of times to run the PCR, which will result in 2**cycles copies of DNA, by default 10
    
    Returns
    -------
    List[DNA]
        A list of DNA copies synthesized from the original strand.
    """
    pass
```

### Tooling
The tool [Pydocstyle][pydocstyle] is a static analyzer that checks for compliance to this standard automatically.

Choosing Pydocstyle binds us to Python >= 3.5, but this should be acceptable based on my current understanding of the project.

If you're using VSCode, you can configure it to make document stubs automatically using autoDocstring and configuring it for numpy :D 

## Linting

Having consistent style rules often catches mysterious bugs (and also makes developer onboarding easier!), so I suggest using [Flake 8](flake_8). I (@jdunstan) will do my best to obey current conventions as they exist.

If you're using VSCode, you can configure it to run linting automatically :D 

## Typing

In my experience, static typing leads to fewer bugs in production, and this is especially important for dynamically typed languages. Static typing also makes code easier to reason about and discuss, which is critical for collaborative projects.

Type hints were introduced to Python in [Pep 484][pep_484]. And let us write code like this:

```python
def incrementer(i: int) -> int:
    pass
```

Instead of this: 

```python
def incrementer(i):
    pass
```


I recommend PyType because of its type-inference capabilities and leniancy. MyPy, in my opinion, tends to be a little too strict which restricts some of the language's expressiveness. There's a nice Lightning Talk on [MyPy and Pytype from PyCon 2019](https://www.youtube.com/watch?v=yFcCuinRVnU&feature=youtu.be&t=2300)

<a href="https://www.youtube.com/watch?feature=player_embedded&v=yFcCuinRVnU
" target="_blank"><img src="https://img.youtube.com/vi/yFcCuinRVnU/0.jpg"
alt="MyPy vs. PyType" width="240" height="180" border="10" /></a>


PyType only throws error for run-time problems, which is quite convenient. I'm usually suspicous of Google dev tools, as they're notorious for dropping support for projects, but I think PyType has widespread enough adoption that this risk is minimal.


Choosing Pep 484 and PyType force us to build for Python >= 3.5, but this should be acceptable based on my current understanding of the project.


I don't know how well this plays with numpy/scipy out of the box, but there is a [data-science-types][data_science_types_py] type-hints package to help, which covers a subset of matplotlib, pandas, and numpy.


## Testing

Unit tests are a critical part of any sustainable software project.

Integration tests are important as well. I need to understand the NanoporeTERs project more deeply before I make specific recommendations around integration testing.

For unit testing, I recommend using [Pytest][pytest_py].

Unit tests should be run upon pushing to the repository (see [Git Hooks](#git-hooks)). Pipeline builds should only succeed if unit tests pass (see [Continuous Integration and Pipelines](#continuous-integration-and-pipelines)).

I've heard good things about [Hypothesis](hypothesis_py) test framework (it auto-generates edge-cases), but it might be overkill right now.

I recommend we start with the unit test framework available out of the box, then bring in more heavy test frameworks as needed.

# Issue Tracking

It'll be useful to know what each developer is working on, to avoid toe-stepping, merge conflicts, and regressions. This is where [Issue Tracking][issue_tracking] comes in handy. If we take a few moments to create a a Feature/Bug description of what we're working on, it'll likely reduce such collisions.

In my experience, JIRA seems to be the industry standard for issue tracking and project management. However, with so few developers and a straight-forward release path, I think it's likely overkill for our project.

Git issues should suffice.

- Features: Issues that represent general feature work.
- Bugs: Issues that need to be fixed in an upcoming release.
- Security Vulnerabilities: Issues that need to be fixed for security reasons. These often result in immediate patch releases.


# Deployment

In agreement with Katie's GE slides, I think Docker would be a wise choice for distribution, as it's widely used and thus easier for our users to integrate into their existing workflows. It's also easy to set up. By using nix, we can pipe the nix-build output straight into a Docker image.

# Continuous Integration and Pipelines

Continuous integration is important for incremental development and modular releases.

I recommend hooking our repository to [Travis CI][travis_ci] to handle continuous integration and pipelining.
This pipeline will kick off flows to check formatting, linting, and unit tests, before building the final distributable package and uploading it for our consumers.

- This means onitor the pipeline after pushing code

- Pipeline build should only succeed if:
    - All unit tests pass
    - All formatting works pass
    - All linter preferences pass
    - Code coverage remains above `CODE_COVERAGE_THRESHOLD` (I think we should start at 20% and raise it if comfortable)


[unittest_py]: https://docs.python.org/3/library/unittest.html
[black_py]: https://github.com/psf/black
[pytest_py]: https://doc.pytest.org/en/3.0.4/
[hypothesis_py]: https://medium.com/homeaway-tech-blog/write-better-python-with-hypothesis-5b31ac268b69
[travis_ci]: https://travis-ci.org/
[git_push_hook]: https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks
[flake_8]: https://flake8.pycqa.org/en/latest/
[issue_tracking]: https://en.wikipedia.org/wiki/Issue_tracking_system
[nix_pkg_intro]: https://nixos.org/nix/
[pep_8]: https://www.python.org/dev/peps/pep-0008/
[pep_484]: https://www.python.org/dev/peps/pep-0484/
[pydocstyle]: https://github.com/PyCQA/pydocstyle
[pep_257]: https://www.python.org/dev/peps/pep-0257/
[git_lab]: https://www.cs.washington.edu/lab/gitlab
[requests_py]: https://requests.readthedocs.io/en/master/
[data_science_types_py]: https://pypi.org/project/data-science-types/
[project_structure_py]: https://docs.python-guide.org/writing/structure/
[misl_github]: https://github.com/uwmisl/
[numpy_doc_style]: https://numpydoc.readthedocs.io/en/latest/format.html