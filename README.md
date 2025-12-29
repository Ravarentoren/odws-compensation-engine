# ODWS Compensation Engine

ODWS Compensation Engine is a cross-platform, offline-first engine
for calculating driver compensation based on real worktime data.

It is an implementation built on top of the
Open Driver Worktime Space (ODWS) specification.

## Purpose

- compute, not decide
- tolerate real-world input imperfections
- respect human and local context
- remain portable across systems and environments

## Specification

The authoritative ODWS specification is included as a git submodule:

spec/odws:
Implementations MUST NOT redefine or reinterpret the specification.
