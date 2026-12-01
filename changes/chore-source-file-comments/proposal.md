# Comment the source files the same way

## Description
As a Mordoc contributor, I want every source file to start with the same header and every comment to match the code, so that I know what a file is for, under which license it is, and can trust what the comments say.

## Why
- The source files start in different ways: most start with an import, some with a comment, so a reader doesn't see what a file is for or under which license it is.
- Some functions are explained with a `//` comment, which editors don't show when a reader hovers over the function.
- Some comments no longer match the code, because the code changed and the comment didn't, so they send a reader the wrong way.
- Companies that check the license of the packages they use can read it from each file.

## What
- Every source file of Mordoc starts with a header that says in one or two sentences what the file is for, and gives the copyright and the MIT license, with a pointer to the LICENSE file.
- A function, class, type or constant that has a comment has it as a `/** */` comment directly above it.
- Every existing comment is checked against the code: a wrong comment is corrected, a comment that adds nothing to the code, such as one that only repeats it, is removed, and a long or hard comment is rewritten in short, plain sentences.
- A function without a comment stays without one.
- The tests fail when a source file has no header, so new files get one too.
- The rules for comments are written down for contributors and agents.
