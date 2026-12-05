[![Build Status](https://github.com/pqrs-org/cpp-osx-iokit_iterator/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-iokit_iterator/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-iokit_iterator/blob/main/LICENSE.md)

# cpp-osx-iokit_iterator

A smart pointer of `io_iterator_t`.

## Requirements

cpp-osx-iokit_iterator depends the following classes.

- [pqrs::osx::iokit_object_ptr](https://github.com/pqrs-org/cpp-osx-iokit_object_ptr)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
