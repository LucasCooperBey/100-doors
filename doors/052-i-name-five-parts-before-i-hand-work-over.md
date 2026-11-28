# Door 52: I name five parts before I hand work over: a template and a shell script that refuses a spec that left out a label

- **Date:** November 27, 2026
- **Built:** November 17, 2026
- **Room:** 6
- **Gift:** [five-part-spec](https://github.com/SanDiegoAIStudio/five-part-spec)

## What it is

I name five parts before I hand work over. An agent can start on a spec that never named the files, the interfaces or the check.

five-part-spec is a template, the rules the receiving agent follows, and a shell script. The five parts are the objective, the files, the interfaces, the constraints and the verification. The script refuses a spec with a missing label and can print the verification line.

The check looks for the five labels and nothing more, so a spec whose INTERFACES part is one stand-in word still passes. Passing only means the labels are there.

## Try it today

**The gift:**

[https://github.com/SanDiegoAIStudio/five-part-spec](https://github.com/SanDiegoAIStudio/five-part-spec)

Clone SanDiegoAIStudio/five-part-spec, copy SPEC.template.md to a new file (for example my-spec.md), fill in the five parts, and run sh check-spec.sh my-spec.md. Give the receiving agent your spec and AGENT-RULES.md. The script needs a POSIX shell and nothing needs installing.
100 Doors to Recursion https://github.com/LucasCooperBey/100-doors
