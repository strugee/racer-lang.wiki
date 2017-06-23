Rough notes from the party discussion (which lasted about 1.5 _hours_):

* XML-based syntax; required to conform to a DTD
* Type system combines Perl and JavaScript's, and borrows PHP's combined Array/AssociativeArray type
* Operator precedence is difficult, so operators are evaluated left-to-right
  * This means that e.g. `x = a + b` would assign `a` to `x` and then return `a` + `b`
* `eval` fully supported - works by invoking the compiler and dynamically loading the resulting file into the address space, then jumping to it
  * Note that this introduces a runtime dependency which may or may not be the same version the binary was compiled with
* GOTO is a first class citizen
  * Perhaps replace this with JUMPFROM?
* Comes with M4 macros builtin
* Classes can have multiple superclasses; in the case of method name conflict, both versions are raced against each other and whichever one finishes first is the value that's used
  * This is where the name comes from
* Build system is autoconf
  * Generates files like Makefiles, except they're whitespace-sensitive
  * LF is a newline, but CR is an important part of the grammar (except on platforms that don't use LF as a newline character)
* Strings are EBCDIC, unless they use characters outside that charset, in which case they're UTF-16
* Shell-like variable expansion (`$foobar`), which has the same semantics as shell where whitespace can result in multiple words unless quoted properly
* Shell-like backtick syntax to shell out to the system
  * Unclear if this would capture stdout or stderr
* Unclear what the standard library would be
  * Boost?
  * Other things I can't remember?
* Compiler implemented as a daemon which will accept source code over a raw TCP socket
* Requires the use of a browser-based custom IDE which talks to an HTTP daemon
* Source code is stored in binary format
  * Bold, italics, etc. will be important - maybe keywords have to be bold?
  * Require ALL CAPS to talk to the network?
* Dropping down to assembly is first-class (and is required for some operations)
* Developer can optionally PGP-sign the source code sent to the compiler, but failure to do so will result in a warning being printed when the binary starts up that warns that the binary was compiled insecurely
* Package manager based on Eclipse's
* Binaries contain phone-home telemetry
  * DNS is resolved at compile-time and the IP address is embedded directly onto the binary (compiler will crash if it doesn't have network access)
  * If the IP address embedded in binary can't be connected to to report telemetry data, the binary will crash
* Binaries are DRM'd
* Autoupdate happens on start without user consent; old binaries are kept but won't run due to the DRM
* Failure of the developer to check in regularly will cause the binary to be marked insecure, causing the "insecurely compiled" warnings at startup
* Binaries contain ads
* Developer can pay to give users the option to pay to have ads removed (developer takes a cut in this case)
* All logging goes to syslog (crashes if it can't connect)
* ...

# Session ideas

* All variables have to be emoticons
* Editor uses Comic Sans (or maybe a terrible X11 pixel font that looks terrible on all screens?)