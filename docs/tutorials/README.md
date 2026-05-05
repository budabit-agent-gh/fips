# Tutorials

Learning-oriented, hand-held lessons for users who are new to FIPS.
A tutorial takes a beginner through a complete, working experience —
they finish having built something real and seen it work. The goal
is acquisition of basic competence and confidence, not coverage of
options or correctness in edge cases.

Tutorials are the only documentation category aimed at novices.
How-to guides assume an existing operator with a specific problem;
reference assumes lookup-on-demand; design assumes a reader who
wants to understand *why*.

## Available Tutorials

| Tutorial | What you'll build |
| -------- | ------------------ |
| [first-mesh.md](first-mesh.md) | Two local FIPS daemons peered over UDP, with one node reaching the other by `.fips` hostname. |
| [ipv6-adapter-walkthrough.md](ipv6-adapter-walkthrough.md) | Trace one `ssh` from DNS through session setup to the far-side TUN, using `fipstop` and `fipsctl` to observe each step. |

Read them in order. The second tutorial assumes the two-node setup
from the first.
