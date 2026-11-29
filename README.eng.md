[Русский](README.md) | **English**

# Educational Multics (`multics_sim`)

An educational software model of the key architectural mechanisms of the **Multics** operating system.
The model reproduces mechanisms at the level of concepts (it does not emulate GE-645 / Honeywell 6180)
and prints a detailed kernel action log to the console, so the student can see what is happening inside.

What is modeled:

| Multics mechanism | Where in the code | What can be observed |
|---|---|---|
| Segments and the Known Segment Table (KST) | `segment.py`, `process.py` | "everything is a segment", segment numbers |
| Hierarchical file system (>, <, links, add_name, star names, quotas, safety switch) | `filesystem.py`, `starname.py` | commands `list`, `tree`, `link`, `add_name` |
| ACL (Person.Project.tag, most specific entry) | `acl.py` | `set_acl`, `list_acl` |
| Protection rings 0–7, ring brackets, gates | `rings.py`, `access.py` | `effective_access`, entering gate 4 → 0 |
| Virtual memory: pages, frames, page fault; clock / FIFO / LRU | `memory.py` | `memstat`, `page_table`, `set_policy` |
| Dynamic linking: linkage fault, search rules, snapping | `linker.py` | `run`, `print_linkage`, `list_ref_names` |
| Processes and the round-robin scheduler | `process.py`, `scheduler.py` | `start`, `ps`, `schedule` |
| Command processor, ~100 commands, 61 active functions, `exec_com` | `shell.py`, `commands/` | `help`, `help -af` |

All kernel messages are printed with the prefix `[kernel]` or `[kernel, ring 0]`.

## Requirements

* Python **3.12+**
* Standard library only, nothing to install
* Works on Windows, Linux, and macOS (on Windows the console automatically switches to UTF-8).

## Quick start

```bash
git clone <https://github.com/faxvex/multics_simulate.git>
cd <multics_simulate>

python -m multics_sim --demo   # demo scenario (all mechanisms in sequence)
python -m multics_sim          # interactive shell
```

On Windows you can run `run.bat`.

Default accounts (login → password):

| User | Password |
|---|---|
| `Ivanov.Students` | `ivan` |
| `Petrov.Students` | `petr` |
| `Guest.Visitors` | `guest` |

Login: `login Ivanov.Students ivan`. Help: `help`, `help -af`.
Example of ready-made demo output: [`docs/demo_output.txt`](docs/demo_output.txt).

## Use in the classroom

Three levels of work: **demonstration** (the instructor shows `--demo` and walks through the log),
**guided experiment** (the student follows a ready-made scenario) and **free experiment**
(the student changes ACLs, ring brackets, the page replacement policy, and runs parallel tasks).

Ready-made scenarios with commands and discussion questions: [`docs/scenarios.md`](docs/scenarios.md).
Assessment questions with reference answers for testing students: [`docs/assessment_questions.md`](docs/assessment_questions.md).

## Tests

```bash
python -m unittest discover -s tests -v
```

74 tests cover path parsing, ACLs, ring brackets and gates, page faults and the three replacement
algorithms, linkage faults, the scheduler, and the main command groups.

## Repository structure

```
multics_sim/
  system.py        kernel (System)
  shell.py         command processor
  access.py        access checking: ACL + ring
  memory.py        virtual memory
  linker.py        dynamic linker
  scheduler.py     round-robin scheduler
  commands/        commands and active functions
  demo.py          demo scenario
tests/test_multics.py
docs/              class scenarios, example output
```

## Model simplifications

* no emulation of machine instructions or 36-bit words — a mini-language of executable segments is used;
* small pages (64 characters) and a small number of frames (4) — so that page faults are visible;
* a segment number is assigned to a file-system object once (in the original — in each process);
* permissions on intermediate path directories are not checked when resolving a name;
* virtual time: one tick — one mini-language instruction;
* system state is not saved between runs.

## How to cite

See `CITATION.cff`. Article: *[citation information is also available via the Zenodo DOI]*.

Publication describing the development: bibliographic details will be added after the article is published.

## License

MIT, © 2026  Loskutov I.A., see `LICENSE`.
