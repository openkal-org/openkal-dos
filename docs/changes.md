# openkal-dos: what each version changed

Newest first, as the README kept them before it was shortened; the README states the current release.

## What 0.4.0 changes (openkal 0.27)

openkal 0.27 converges the surface (its `docs/model.md` is the model, `docs/migration/0.27.md` the
names), and this implementation follows it: what it provided behaves as before under the new names, and what is
new is stated here. `src/general.cpp` holds the
general operations: `kal_close` and `kal_stream_of` dispatch on a handle's kind, `kal_props` on an
interface's position, to the unit that implements each. What 0.26.3 added to `openkal.process` and this
implementation does not claim --- the terminal's foreground --- is refused with `kal_err_not_supported`. A file with no name (`KAL_OPEN_ANONYMOUS`) is a unique temporary file (int 21h, 5Ah) in the
directory the caller holds, removed when its handle is released: this system has no memory a handle reaches
without a name, and runs one program at a time.

## Starting a program (0.3.0)

`openkal.process` is provided through EXEC (int 21h, 4B00h). DOS runs one
program: EXEC suspends the caller until the program it started ends, so
`kal_process_spawn` returns after the end and `kal_process_wait` answers the
status at once, int 21h 4Dh's (`KAL_PROCESS_PROP_RUNS_TO_END`, openkal clause
7.19). A program ended by Ctrl-C is reported ended with 130, one ended by a
critical error ended with its code. `TERMINATE` and `CHANNEL` are not claimed;
`BOUND_LIFETIME` is, a started program being unable to outlive its starter;
`EXIT_STATUS`, `STREAM_PASSING`, `NULL_STREAMS` and `ONE_STRING` are claimed. A
started program of this implementation enters protected mode through the DPMI
host already resident, as a client of its own.

| what a start gives | how it reaches the started program |
|---|---|
| the vector after the first element | the command tail: a blank before each element, and an element that is empty or holds a blank or a quote quoted, its quotes preceded by a backslash and the backslashes before a quote doubled; `KAL_SPAWN_ONE_STRING` joins the elements as they are |
| the first element | `KAL_ARG0=<the program's name>\|<first element>` among the variables: DOS gives a program no first element, only the name EXEC was given; a program of this implementation reads it where the name is its own, and does not list it among its variables |
| the variables | an environment block of their own in conventional memory (DPMI 0100h) |
| the directory it runs in | DOS's current drive and directory for the call, restored after it |
| the three streams | for the call, the caller's handle table (PSP:34h) holds at positions 0, 1 and 2 the caller's own handles, those it placed, or NUL opened for the position, then DOS's AUX and PRN at 3 and 4, and nothing else; the table is restored after |
| the resource preference | `KAL_RESOURCES` among the variables, which `kal_env_resources` reads |

THE STARTED PROGRAM RECEIVES NO OTHER HANDLE (clause 7.13). DOS gives a started
program every handle of its starter that was opened to be inherited, which is
every handle DOS's 3Ch, 3Dh and 5Bh open: the stub's own file, the files a
program holds. Measured: a copy that probes DOS handles 5 to 19 finds only its
own program's file, which its stub opens, while its starter holds a file open;
with the caller's handle table left as it was, it finds the starter's too.

THE BOUNDS ARE DOS'S (clause 7.6): the command tail holds 126 bytes before its
carriage return and an environment 32 KiB, and a start beyond either is
`kal_err_no_space`; nothing is shortened. A start that cannot happen is refused
by its reason before DOS is asked (a name that is not there, a directory, an
entry without `=`), and EXEC's own refusals are mapped: not found, access
denied, no memory, an environment DOS does not take (`kal_err_no_space`), a file
that is no program (`kal_err_not_program`).

THE TAIL IS DIVIDED AS DOS'S C COMPILERS DIVIDE IT. Blanks separate; a double
quote begins or ends a part in which they do not; backslashes before a quote are
halved, and an odd one makes the quote a character; other backslashes are
themselves. 0.2.0 divided at blanks alone, so `"a b"` arrived as two arguments
with their quotes, and no starter could pass an argument holding a blank.

`kal_interfaces()` names the nine interfaces the manifest states. Until 0.3.0
it named five, leaving out `exec`, `fs` and `terminal`.

`tests/starts`, C beneath openkal-musl on openkal-platform 0.31.2's row with this
repository's openkal-dos, run by dirun under DOSBox Staging 0.83.0-2 (where the
program is itself started by REDIR, a DJGPP program): `posix_spawn` starts the
program again with the first element `kid`, `a b`, an empty argument, `q"uote`
and `C:\A B\`, and a variable set by `setenv`, and `waitpid` reads its status 3;
a copy's standard output placed on a file writes the file, and on `/dev/null`
writes nothing; a copy finds no handle of its starter's; an absent name is
`ENOENT`; a tail of more than 126 bytes is `E2BIG`. The program ends with 42.

The examples and tests name openkal-platform 0.31.2, whose group holds openkal
0.26 (under 0.28.0 the build refused the specification's version), and enable
its runner. `tests/fault` writes at offset 0x7ffffff0 of the block rather than
0xfffffff0: under the platform's runner the program is a DPMI client started by
REDIR, and the address 16 bytes below its block is REDIR's memory, where the
write did not fault (measured with openkal-dos 0.2.0, status 3 in place of 139).
