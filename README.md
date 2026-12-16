# cl-passkey

A planned portable WebAuthn and passkey verification library for Common
Lisp web servers. It does the relying party's side of WebAuthn and nothing
else: it builds the options a server sends to the browser and checks the
registration and sign-in responses that come back (WebAuthn Level 3,
sections 7.1 and 7.2). It is plain ANSI Common Lisp plus ironclad, with no
CFFI, no HTTP layer and no storage; the application keeps its users and
credentials.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  portability approach and assumptions.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan, as milestones,
  tasks and steps.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> approved the
idea and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
