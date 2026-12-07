---
title: Regular Expressions
weight: 90
description: >-
  Source-generated compiled regular expressions for email and character-class checks, with a match timeout.
---

## Features

- `RegexCollection`: source-generated compiled regex methods for common patterns — email address, contains a digit, contains a lowercase letter, contains an uppercase letter, contains all three (digit + lowercase + uppercase).
- `RegexExtensions`: `Remove` extension method on `Regex` that strips all pattern matches from a string.

Every pattern except `HasNumberLowerAndUpperCharPattern` (whose `\d` matches any Unicode decimal digit) is ASCII
only. Every pattern is anchored with `\z` where it is anchored at all, and compiled with a
`MatchTimeoutMilliseconds` ceiling (one second) so no input can make a match run unbounded. The ceiling is
wall-clock time, so it leaves room for the first match in a process, which compiles the matcher, and for the pauses
of a process under a CPU quota. For faster character class
checks, results that name which requirement failed, or email normalization, see [Text](../text/).

## Class Diagram

```mermaid
classDiagram
    namespace RegularExpressions {
        class RegexCollection {
            <<static>>
            +const int MatchTimeoutMilliseconds
            +const string EmailPattern
            +const string HasNumberPattern
            +const string HasLowerCharPattern
            +const string HasUpperCharPattern
            +const string HasNumberLowerAndUpperCharPattern
            +Regex Email()
            +Regex HasNumber()
            +Regex HasLowerChar()
            +Regex HasUpperChar()
            +Regex HasNumberLowerAndUpperChar()
        }
        class RegexExtensions {
            <<static>>
            +string Remove(Regex regex, string @string)
        }
    }
    RegexExtensions ..> RegexCollection : used with
```

## Usage

### Matching

```csharp
using ArturRios.Util.RegularExpressions;

bool isEmail  = RegexCollection.Email().IsMatch("john@doe.com"); // true
bool isEmail2 = RegexCollection.Email().IsMatch("not-an-email"); // false

bool hasDigit = RegexCollection.HasNumber().IsMatch("abc123");   // true
bool hasLower = RegexCollection.HasLowerChar().IsMatch("Hello"); // true
bool hasUpper = RegexCollection.HasUpperChar().IsMatch("Hello"); // true

// Check password complexity in a single call
bool isComplex = RegexCollection.HasNumberLowerAndUpperChar().IsMatch("Password1"); // true
```

`EmailPattern` accepts a single address only. Display names, comments, groups and comma-separated lists are
rejected by design, as are non-ASCII local parts and unbracketed IP hosts — an address literal must be written
`user@[192.168.1.1]`. To accept an internationalized domain, normalize the address first with
`EmailAddress.TryNormalize`.

### Removing matches

```csharp
using ArturRios.Util.RegularExpressions;

// Strip all digits from a string
string lettersOnly = RegexCollection.HasNumber().Remove("abc123def456"); // "abcdef"

// Strip all lowercase letters
string noLower = RegexCollection.HasLowerChar().Remove("Hello World"); // "H W"
```
