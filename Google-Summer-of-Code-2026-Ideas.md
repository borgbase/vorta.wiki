# Introduction

This idea page is for multiple Borg-related projects listed below. In short what each project does:

- **Borg** is a Python-based file backup tool. It can also compress, encrypt/authenticate and deduplicate the data. [Repository for Borg](https://github.com/borgbackup/borg/)
- **Borgmatic** is a CLI wrapper for it that keeps settings and runs pre- and post-backup tasks. It basically helps manage your Borg repos, settings and tasks that go with it. It also deals with monitoring. [Repository for Borgmatic](https://projects.torsion.org/borgmatic-collective/borgmatic)
- **Vorta** is a desktop GUI for Borg. It sits in your task bar and runs backups in the background. You can also use it to view and restore different versions of your files. Vorta officially supports Linux and MacOS while the community is currently testing running vorta on Windows. Our latest release was downloaded over 9000 times via flathub or the MacOS installer. However many users install Vorta from the package repository of their Linux distribution. [Repository for Vorta](https://github.com/borgbase/vorta/)

In addition we have an [Ansible role](https://github.com/borgbase/ansible-role-borgbackup) and a [Docker image](https://github.com/borgmatic-collective/docker-borgmatic) to make installing Borg and Borgmatic easier on servers.

**Technologies used**: All projects use Python as main language. Vorta also relies on Qt for the GUI parts. The devops tasks use Ansible and Docker.

**AI use**: Task durations assume the use of AI coding assistants. Accepted contributors can request a sponsored subscription if needed. While AI tools can accelerate implementation, contributors remain fully responsible for all code they submit. We expect contributors to invest additional time in understanding the codebase, making sound architectural decisions, and ensuring code quality—AI assistance doesn't replace critical thinking and careful review.

# Join the Borg Collective for Google Summer of Code 2026

GSoC is a program that allows students and open source beginners to learn contributing to an open-source project while receiving a stipend from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://developers.google.com/open-source/gsoc/).

The Borg Collective is part of the Python Software Foundation. Please read about our [expectations](https://wiki.python.org/moin/SummerOfCode/Expectations).

## Getting Started

1. Get in touch on [Github](https://github.com/borgbase/vorta/issues/2364) and tell us that you are interested in one of our projects. This doesn't represent any commitment to apply as a contributor. You can choose to apply for a different project at any time.
2. Select an easy issue which are tagged/labelled with `good first issue` and try solving it. (view such issues in each project: [Vorta](https://github.com/borgbase/vorta/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), [Borg](https://github.com/borgbackup/borg/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), [borgmatic](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/?type=all&state=open&milestone=0&project=0&assignee=0&labels=52)) This allows you to get to know the project and its source code. This helps you determining whether it suits you and whether you want to apply as a contributor. Solving an issue and opening a pull request (PR) for it will also be required for applying.
3. Before working on an issue, please comment and make sure it's assigned to you, so no duplicate work is done. Also outline *how* you plan on solving the issue, so you are on the right track from the start. We can give you some hints on how to go about, but we also want to see how you manage on your own.
4. Open a PR fixing the issue. We will then review it as usual. Don't feel discouraged if the reviewer requests changes to your PR. This doesn't question your skills. We just want the code to meet our (formal) standards.
5. When you are sure that you want to apply as a contributor to one of our projects, it is time to discuss the [project ideas](#project-ideas) that you are interested in with your prospected mentors. We will set up a private room with the relevant members. Make sure to communicate your current knowledge and expertise so that your prospected mentors can guide you adequately. After this step you should have a clear understanding of task you will apply for including expected results, tasks and steps towards that goal, time effort.
6. Your prospective mentors will then help you with writing your application. It is very important to check in with them on your application before submitting. Else your likelihood of being accepted shrinks drastically. To get quick feedback it's best to share your application using something like Google Docs with comments enabled.

During all steps communication is key. Talk to the mentors as well as other community members, take their feedback and advise into account.
You can find more information about the process alongside tips on the [website of the PSF](https://python-gsoc.org/index.html#gettingstarted).

To start coding, see the existing contributor guides for each project and setup your development environment:
- [Vorta](https://vorta.borgbase.com/contributing/)
- [Borg Backup](https://borgbackup.readthedocs.io/en/stable/development.html)
- [Borgmatic](https://torsion.org/borgmatic/#support-and-contributing)

Feel free to ask questions. On your journey you might encounter unclear, insufficient or missing documentation.
Don't hesitate to point out the problems, so we can help you out as well as improve the documentation of our projects.

## Mentors

You will be working with the below maintainers to implement your projects and learn more about the daily tasks of maintaining an open source project. Please don't tag any mentors. We will see your comment or PR and someone will respond if you have a question.

- @witten: Primary mentor for Borgmatic
- @m3nu: Primary mentor for Vorta
- @ThomasWaldmann: Mentor for Borg (backup mentor)

# Project Ideas

These are tasks you can work on. **You can combine any number of tasks, so they add up to a full- or part time project.** You can also suggest your own tasks to supplement the ones below. Especially if they are related. Keep in mind that this is not about picking the easiest tasks, but learning something that will be useful later. It's best to pick tasks from a single project, so you can work with the same mentor the whole time. Stated lengths are preliminary approximations.


## Vorta

### Scheduler refactor with Jobs Store and Jobs View
**Difficulty**: Medium to Hard<br />
**Length**: 90 hours<br />
**Skills required**: Python, Qt, SQLite/Peewee ORM<br />
**Description**:
Refactor Vorta's scheduler to improve reliability, maintainability, and user visibility into scheduled and past jobs. This involves adding a persistent jobs store to track pending/scheduled jobs that survive restarts, separating scheduling, execution, and state management into focused components, and adding a new Jobs View UI.<br />
**Task outline**:
- Add a database model to track pending/scheduled jobs, skipped jobs with reasons, and link between scheduled intent and execution results
- Split the current `VortaScheduler` (532 lines) into focused components for scheduling, execution, and state management
- Create new Jobs page showing pending and completed jobs with filtering by profile, repository, job type, and status
- Improve reliability by addressing QTimer limitations and race conditions<br />
**Additional details**: See [#2360](https://github.com/borgbase/vorta/issues/2360)<br />
**Possible mentors**: [@m3nu][m3nu]

### Refactor views layer with BaseTab and ViewModel
**Difficulty**: Medium<br />
**Length**: 90 hours<br />
**Skills required**: Python, Qt, Software Architecture<br />
**Description**:
Comprehensive refactoring of the views layer to reduce code duplication (~200-250 lines of duplicated boilerplate), improve maintainability, and establish clearer architectural patterns. This includes creating a BaseTab class, adding a ViewModel layer, and reorganizing dialogs.<br />
**Task outline**:
- Create `BaseTab` class that manages signal connections with automatic cleanup and provides template methods
- Replace `BackupProfileMixin` with proper dependency injection for better testability
- Add ViewModel layer (e.g., `RepoTabViewModel`) to handle data transformation, validation, and persistence
- Split large tabs like `ArchiveTab` (900+ lines) into smaller focused components
- Reorganize dialogs into logical subfolders<br />
**Additional details**: See [#2361](https://github.com/borgbase/vorta/issues/2361)<br />
**Possible mentors**: [@m3nu][m3nu]

### Add comprehensive type annotations
**Difficulty**: Medium<br />
**Length**: 45 hours<br />
**Skills required**: Python, mypy, Type Systems<br />
**Description**:
Add comprehensive type annotations throughout the Vorta codebase and enforce type checking via CI. Currently only ~22% of files import `typing` and ~32% have actual type hints. This will improve code quality, catch bugs earlier, enable better IDE support, and make the codebase more maintainable.<br />
**Task outline**:
- Configure mypy with appropriate settings for gradual adoption
- Add type stubs for dependencies (PyQt6-stubs, types-peewee)
- Add type checking to CI and pre-commit hooks
- Systematically add type annotations starting with core modules (`store/`, `network_status/`), then Borg layer, then views layer
- Add `py.typed` marker for package type information<br />
**Additional details**: See [#2362](https://github.com/borgbase/vorta/issues/2362)<br />
**Possible mentors**: [@m3nu][m3nu]

### Migrate translations to AI-based workflow
**Difficulty**: Medium<br />
**Length**: 45 hours<br />
**Skills required**: Python, Qt Linguist format, AI/LLM integration<br />
**Description**:
Move translation management from Transifex to an AI-based workflow that keeps translations fully within our repository. This will reduce external dependencies, enable faster iteration on translations, and provide better context-aware translations. The project involves removing the existing Transifex integration, creating an AI translation skill that can parse Qt `.ts` files, generate context-aware translations, and maintain consistency across 13 supported languages.<br />
**Task outline**:
- Remove Transifex configuration and Makefile targets
- Create skill to parse Qt `.ts` files and identify untranslated/fuzzy strings
- Implement translation generation with full application context (UI location, backup terminology, style guide)
- Add review/update capabilities and integrate with existing `translations-to-qm` workflow
- Test translations in running application including RTL support (Arabic)<br />
**Additional details**: See [#2359](https://github.com/borgbase/vorta/issues/2359)<br />
**Possible mentors**: [@m3nu][m3nu]

### Review and document Flatpak sandboxing issues
**Difficulty**: Easy to Medium<br />
**Length**: 22.5 hours<br />
**Skills required**: Linux, Flatpak, D-Bus, Documentation<br />
**Description**:
Systematically review, test, and document known Flatpak sandboxing issues that affect Vorta users, and identify workarounds where possible. Issues include FUSE/mounting problems, D-Bus and keyring access, filesystem access, network/DNS issues, and theme/UI problems.<br />
**Task outline**:
- Review and reproduce ~15 known Flatpak-related issues on recent distros
- Document which issues are still reproducible and identify root causes (sandbox permissions vs. code issues)
- Document workarounds and test Flatseal permission overrides
- Propose manifest changes to flathub/com.borgbase.Vorta if needed
- Create user-facing documentation for Flatpak-specific troubleshooting<br />
**Additional details**: See [#2363](https://github.com/borgbase/vorta/issues/2363)<br />
**Possible mentors**: [@m3nu][m3nu]

### Other issues
You can also come up with own ideas to implement or choose to solve any other existing [issue](https://github.com/borgbase/vorta/issues) tagged with [`type:enhancement`](https://github.com/borgbase/vorta/issues?q=is%3Aissue+is%3Aopen+label%3Atype%3Aenhancement).
Discuss your ideas with your prospective mentors.


## Borg

Issues tagged [help wanted](https://github.com/borgbackup/borg/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) and [good first issue](https://github.com/borgbackup/borg/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22)

### Borg packs feature

**Difficulty:** Hard  
**Length:** 175 hours  
**Skills required:** Software architecture, Python, pytest, CI/CD  
**Description:** BorgBackup (master branch == borg2) is currently storing each chunk separately, which is simple, but bad for performance and efficiency. This needs to be changed so that packs of chunks are stored and efficiently dealt with.

**Task outline:**

- **Pack format design**
- **Indexing**
- **Compaction**
- **Checking**

**Additional Details:** https://github.com/borgbackup/borg/issues/8572

**Possible mentors:** @ThomasWaldmann (primary), Secondary mentor TBD


### Improve Windows Platform Support for BorgBackup

**Difficulty:** Medium-Hard  
**Length:** 175 hours  
**Skills required:** Windows, Python, Filesystem APIs, pytest, CI/CD  
**Description:** BorgBackup is primarily POSIX-oriented backup software. While basic Windows functionality exists, significant work is needed to make it truly usable on Windows. This project focuses on improving Windows-specific features including drive letter handling, metadata support, SSH remote repositories, FUSE mounting, and CI infrastructure.  
**Task outline:**

- **Drive letter support** - Properly handle Windows drive letters in paths and repository URLs (#9279, #4731)
- **Windows metadata support** - Implement birthtime/ctime handling (#8730), fix mode/permissions (#7191), implement real users/groups (#7192), handle inherited ACEs in ACLs (#1341)
- **SSH remote repository support** - Implement and test `ssh://` repository access on Windows (#7261)
- **FUSE support** - Investigate and implement `borg mount` functionality on Windows using WinFsp or similar (#2316)
- **Test suite and CI improvements** - Re-enable Windows CI (#8474), fix spurious test failures (#7616, #6195), resolve path normalization issues (#7120)
- **Additional Windows fixes** - Handle Ctrl-C/SIGINT properly (#7196), fix files-cache with ctime/inode (#7193), character mapping for invalid filenames (#7294)

**Additional details:** There are currently 24 open issues labeled "os: windows" in the Borg repository. Key tracking issues include #983 (Windows roadmap) and #4466 (Windows maintainers wanted). See [all Windows issues](https://github.com/borgbackup/borg/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22os%3A%20windows%22).  
**Possible mentors:** Primary mentor TBD, @ThomasWaldmann (backup)

### Modern Chunking Algorithms for BorgBackup

**Difficulty:** Medium-Hard  
**Length:** 175 hours  
**Skills required:** Python, Cython, Algorithms, Security fundamentals, Research evaluation  
**Description:** Evaluate and implement modern content-defined chunking algorithms (FastCDC, UltraCDC, etc.) for BorgBackup, with a focus on deduplication efficiency, throughput performance, and security against fingerprinting attacks. The final deliverable includes extracting the chunker code into a standalone `borgchunk` library with comprehensive tests and documentation.  
**Task outline:**  
- Research and evaluate modern CDC algorithms (FastCDC, UltraCDC, Gear, etc.) based on academic papers and existing implementations
- Benchmark candidate algorithms for deduplication ratio and throughput on representative datasets
- Implement selected chunking algorithm(s) in Cython, following the existing buzhash/buzhash64 patterns
- Integrate new chunker(s) with BorgBackup's existing interfaces and test infrastructure
- Analyze and mitigate security concerns (fingerprinting attacks, predictable chunk boundaries)
- Extract `borg.chunkers` into a standalone `borgchunk` package with its own test suite and documentation
- Document performance characteristics and provide guidance for algorithm selection

**Additional details:** This project builds on the recent Cython conversion of buzhash32/64 chunkers. It does not require deep knowledge of the Borg codebase but benefits from background in algorithms, cryptography, and security. Practical experimentation and paper evaluation are key components.  
**Possible mentors:** @ThomasWaldmann (backup), primary mentor TBD

## Borgmatic

### Wrap all Borg sub-commands with borgmatic actions
**Difficulty**: Easy<br />
**Length**: 90 hours<br />
**Skills required**: Python, Linux<br />
**Description**: borgmatic is effectively a wrapper around Borg backup, providing additional features like a configuration file, database integration, etc. But borgmatic only wraps a fraction of the sub-commands that Borg provides. And for those that it does wrap, it doesn't necessarily support all command-line flags as borgmatic options. Users can always drop back down to running Borg directly for those missing sub-commands (or use the `borgmatic borg` action), but that doesn't provide all the conveniences of borgmatic and its configuration file.<br />
**Task outline**: Implement borgmatic actions for all Borg sub-commands that are not yet implemented. For each Borg flag within those sub-commands, decide whether it makes sense to add a new borgmatic configuration option for it—or whether it would be more appropriate as a borgmatic action command-line flag. Also as part of this work, consider implementing missing flags/options on existing borgmatic actions.<br />
**Additional details**: Not all Borg sub-commands make sense to wrap. For instance, Borg invokes `borg serve` internally, and there's likely not a good use case for running it via borgmatic. Similarly, some Borg flags like `--info` and `--debug` shouldn't be exposed directly via borgmatic configuration options or command-line flags, because borgmatic uses them implicitly (e.g. via `--verbosity`) without exposing them to the end-user. But at the risk of creeping scope, it would be a good idea to look through the [ticket backlog](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/) when implementing this project, as there may be tickets for adding individual actions that could be implemented as part of this effort. Potential examples: [#825](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/825), [#610](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/610), and [#345](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/345).<br />

### MySQL/MariaDB database directory format support
**Difficulty**: Medium<br />
**Length**: 80 hours<br />
**Skills required**: Python, Linux, MySQL/MariaDB<br />
**Description**: Today borgmatic supports dumping MySQL/MariaDB databases directly to Borg for backup purposes and also restoring them directly from Borg. However, borgmatic does not support the MySQL/MariaDB `directory` format for database dumps currently.<br />
**Task outline**: Implement a new `directory` value (or maybe `tab`?) for the existing MySQL/MariaDB `format` configuration options. When that's set, pass the relevant option (`--tab=...`?) to `mysqldump` so that database dumps are dumped into a directory instead of as a single file. Note that this will have to bypass the existing streaming to named pipe logic since a directory can't be streamed that way. Also note that there are separate MySQL and MariaDB hooks, which would both need similar updates to support this feature.<br />
**Additional details**: Look at the existing PostgreSQL and SQLite hooks for examples of database hooks that support both streaming database dumps and non-streaming directory format database dumps. You can probably take a similar approach with this MySQL/MariaDB work. Also see [the ticket](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/816).

### Docker/Podman container backups
**Difficulty**: Medium<br />
**Length**: 120 hours<br />
**Skills required**: Python, Linux, Docker/Podman<br />
**Description**: borgmatic has a variety of hooks for dumping non-filesystem data sources like databases, but now there's also a need to dump containers or container volumes for backup.<br />
**Task outline**: Implement a new borgmatic hook or multiple hooks for dumping and restoring containers or container volumes. Test against both Docker and Podman.<br />
**Additional details**: See [the ticket](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/685) for design and implementation ideas, and check out the related linked tickets there for prior discussion on the general topic of borgmatic and container backups.

### KVM snapshot backups
**Difficulty**: Medium<br />
**Length**: 100 hours<br />
**Skills required**: Python, Linux, KVM/libvirt<br />
**Description**: borgmatic has a variety of hooks for dumping data sources like databases and filesystem snapshots. Now there's also a need to snapshot VMs for backup.<br />
**Task outline**: Implement a new borgmatic hook for snapshotting KVM VM and including those snapshots in backups.<br />
**Additional details**: See [the ticket](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/252) for design and implementation ideas. borgmatic already has three filesystem hooks (ZFS, Btrfs, and LVM) that work by snapshotting and injecting that snapshot directory into the backed up patterns, so a KVM hook could likely take a similar approach. One difference though is that the existing filesystem hooks don't implement anything for the `borgmatic restore` action, and it *may* make sense to implement `restore` for a KVM hook.

Also see the [good first issues](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/?type=all&state=open&milestone=0&project=0&assignee=0&labels=52).


## DevOps and Packaging
For the [Borg+Borgmatic Docker image](https://github.com/borgmatic-collective/docker-borgmatic) and [Ansible role](https://github.com/borgbase/ansible-role-borgbackup)

### Add more validations to Molecule tests
**Difficulty**: Medium<br />
**Length**: 45 hours<br />
**Skills required**: Ansible, Molecule, Docker, Linux<br />
**Description**: We already use Molecule to test this role, but only do a few basic validations. This task would add more validations and maybe run a local backup to make sure the role works well.<br />
**Task outline**: Research how verification is done at similar projects. Then make a list of things we like to test. Then see which ones we *can* test in the context of a Docker test.<br />
**Additional details**: See [this issue](https://github.com/borgbase/ansible-role-borgbackup/issues/33) for more.<br />
**Possible mentors**: [@m3nu][m3nu], [@grantbevis][grantbevis] (backup mentor)


[m3nu]: https://github.com/m3nu
[real-yfprojects]: https://github.com/real-yfprojects
[Hofer-Julian]: https://github.com/Hofer-Julian
[TW]: https://github.com/ThomasWaldmann
[witten]: https://github.com/witten
[grantbevis]: https://github.com/grantbevis
