# Review prompts

Remove secrets before pasting code.

**Full review**
```
Review this code as a security tester. Look for XSS, injection, missing
ownership checks, missing server validation, exposed secrets and missing
rate limits. For each: file and line, the risk in plain English, how to
test it on my own app, the fix, and how serious it is. Say what you
could not check.
```

**Attacker's view**
```
List 10 "what if a user does this?" cases for this feature, worst first.
```

**After a fix**
```
Here is the old code and the new code. Is the problem really fixed, and
did anything else break? Write a test that fails on the old code.
```
