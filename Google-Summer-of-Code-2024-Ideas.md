# Introduction

This idea page is for multiple Borg-related projects listed below. In short what each project does:

- **Borg** is a Python-based file backup tool. It can also compress, encrypt/authenticate and deduplicate the data. [Repository for Borg](https://github.com/borgbackup/borg/)
- **Borgmatic** is a CLI wrapper for it that keeps settings and runs pre- and post-backup tasks. It basically helps manage your Borg repos, settings and tasks that go with it. It also deals with monitoring. [Repository for Borgmatic](https://projects.torsion.org/borgmatic-collective/borgmatic)
- **Vorta** is a desktop GUI for Borg. It sits in your task bar and runs backups in the background. You can also use it to view and restore different versions of your files. Vorta officially supports Linux and MacOS while the community is currently testing running vorta on Windows. Our latest release was downloaded over 9000 times via flathub or the MacOS installer. However many users install Vorta from the package repository of their Linux distribution. [Repository for Vorta](https://github.com/borgbase/vorta/)

In addition we have an [Ansible role](https://github.com/borgbase/ansible-role-borgbackup) and a [Docker image](https://github.com/borgmatic-collective/docker-borgmatic) to make installing Borg and Borgmatic easier on servers.

**Technologies used**: All projects use Python as main language. Vorta also relies on Qt for the GUI parts. The devops tasks use Ansible and Docker.


# Join the Borg Collective for Google Summer of Code 2024

GSoC is a program that allows students and open source beginners to learn contributing to an open-source project while receiving a stipend from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://developers.google.com/open-source/gsoc/).

The Borg Collective is part of the Python Software Foundation. Please read about our [expectations](https://wiki.python.org/moin/SummerOfCode/Expectations).

## Getting Started

1. Get in touch on [Github](https://github.com/borgbase/vorta/issues/1583) or [IRC](https://matrix.to/#/#vorta:matrix.org) and tell us that you are interested in one of our projects. This doesn't represent any commitment to apply as a contributor. You can choose to apply for a different project at any time.
2. Select an easy issue which are tagged/labelled with `good first issue` and try solving it. (view such issues in each project: [Vorta](https://github.com/borgbase/vorta/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), [Borg](https://github.com/borgbackup/borg/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), [Borgmatic](https://projects.torsion.org/borgmatic-collective/borgmatic/issues?q=&type=all&state=open&labels=52&milestone=0&assignee=0&poster=0)) This allows you to get to know the project and its source code. This helps you determining whether it suits you and whether you want to apply as a contributor. Solving an issue and opening a pull request (PR) for it will also be required for applying.
3. Before working on an issue, please comment and make sure it's assigned to you, so no duplicate work is done. Also outline *how* you plan on solving the issue, so you are on the right track from the start. We can give you some hints on how to go about, but we also want to see how you manage on your own.
4. Open a PR fixing the issue. We will then review it as usual. Don't feel discouraged if the reviewer requests changes to your PR. This doesn't question your skills. We just want the code to meet our (formal) standards.
5. When you are sure that you want to apply as a contributor to one of our projects, it is time to discuss the [project ideas](#project-ideas) that you are interested in with your prospected mentors on [IRC/Matrix](https://matrix.to/#/#vorta:matrix.org). We will set up a private room with the relevant members. Make sure to communicate your current knowledge and expertise so that your prospected mentors can guide you adequately. After this step you should have a clear understanding of task you will apply for including expected results, tasks and steps towards that goal, time effort.
6. Your prospective mentors will then help you with writing your application. It is very important to check in with them on your application before submitting. Else your likelihood of being accepted shrinks drastically. To get quick feedback it's best to share your application using something like Google Docs with comments enabled.

During all steps communication is key. Talk to the mentors as well as other community members, take their feedback and advise into account.
You can find more information about the process alongside tips on the [website of the PSF](https://python-gsoc.org/index.html#gettingstarted).

To start coding, see the existing contributor guides for each project and setup your development environment:
- [Vorta](https://vorta.borgbase.com/contributing/)
- [Borg Backup](https://borgbackup.readthedocs.io/en/stable/development.html)
- [Borgmatic](https://torsion.org/borgmatic/#support-and-contributing)

Feel free to ask questions. On your journey you might encounter unclear, insufficient or missing documentation.
Don't hesitate to point out the problems, so we can help you out as well as improve the documentation of our projects.




# Project Ideas

These are tasks you can work on. You can combine any number of tasks, so they add up to a full- or part time project. You can also suggest your own tasks to supplement the ones below. Especially if they are related. Keep in mind that this is not about picking the easiest tasks, but learning something that will be useful later. It's best to pick tasks from a single project, so you can work with the same mentor the whole time.


## Vorta

#1924 support BORG_EXIT_CODES=modern

#1918 add UI for borg key backup

#1852 RTL scripts support (a mentor with some experience with that would be good)

### Error handling and report dialog/wizard
**Difficulty**: Medium<br />
**Length**: 100 hours<br />
**Skills required**: Python, Qt, Unix<br />
**Description**:
There is already some code to catch errors and display a simple dialog. However it isn't used consistently.
This task would add a dialog displaying the errors user friendly and a wizard for reporting an issue on Github. This task would also ensure we catch long Borg errors (maybe via return code). <br />
**Task outline**:
Get familiar with the kind of errors encountered in vorta and how they are handled.
Plan out the use cases and the functionalities of the error dialog and report wizard.
Draw a mockup of the new GUI.
Implement the GUI as a Qt UI file.
Do the coding needed to make the GUI functional.
Adjust the existing vorta code to use/work with the new dialog.<br />
**Possible mentors**: [@real-yfprojects][real-yfprojects], [@m3nu][m3nu], [@Hofer-Julian][Hofer-Julian]

### Expand built-in exclusions
**Difficulty**: Easy<br />
**Length**: 100 hours<br />
**Skills required**: Python, Qt, Regex, Linux<br />
**Description**: Last year we added a new exclusion dialog. It allows to ship presets that users can easily exclude in their backups. E.g. to exclude all webdev files. This task would look into how to best add more built-in exclusions while keeping the proecess maintainable.<br />
**Task outline**:
Research exclusion patterns that would be useful to include
Suggest ways to ship them in Vorta, but also keep them updated
Implement any changes needed in Exclusion dialog<br />
**Additional details**: See discussion [#1231](https://github.com/borgbase/vorta/discussions/1231) <br />
**Possible mentors**: [@real-yfprojects][real-yfprojects], [@m3nu][m3nu], [@Hofer-Julian][Hofer-Julian]

### Run backups as root
**Difficulty**: Medium-hard<br />
**Length**: 100 hours<br />
**Skills required**: Python, Unix<br />
**Description**: Vorta was first built for user backups. Some users also want to run it as root and backup the whole system. There are minor blocking issues to achieve this. <!-- TODO what issues? --> This task would resolve those and write documentation for it. This is a large task that needs additional Linux knowledge.<br />
**Task outline**:
Research ways of running vorta as root on Linux and possible ways to only run borg subcommands as root (polkit, sudo, root install, ...).
Weigh up the advantages and disadvantages of the options and decide on a way to implement.
Implement support for root backups.<br />
**Additional details**: See issues [#801](https://github.com/borgbase/vorta/discussions/801) and [#1482](https://github.com/borgbase/vorta/issues/1482)<br />
**Possible mentors**: [@real-yfprojects][real-yfprojects], [@m3nu][m3nu]


### Add a log viewer / analyser
**Difficulty**: Medium<br />
**Length**: 125-150 hours<br />
**Skills required**: Python, Qt<br />
**Description**: Currently Vorta just shows 0, 1 or 2 to inform about borg's return code and users have to wonder about what that could mean. It needs to offer a borg log file view, so that users can find more information about problems and also about successful runs. The log file view could colour the log lines according to their log level (e.g. display ERROR in red). A more advanced log line highlighter would be even better. The log viewer should also allowing filtering log lines by application session, borg command and other attributes.<br />
**Task outline**: Plan out how the log file viewer would integrate into the existing GUI. Plan out how the log file viewer should work from a user perspective. Draw a GUI mockup. Implement the GUI as a Qt UI file. Implement the logic of the new dialog. Implement filtering logs. Implement log syntax highlighting. Write unittests throughtout the process.<br />
**Additional details**: See issue [#1483](https://github.com/borgbase/vorta/issues/1483) <br/>
**Possible mentors**: [@real-yfprojects][real-yfprojects], [@m3nu][m3nu], [@Hofer-Julian][Hofer-Julian]

### Advanced borg command hooks
**Difficulty**: Medium<br />
**Length**: 150-175 hours<br />
**Skills required**: Python, Unix, basic Qt<br />
**Description**:
Vorta already allows specifying a custom command before and after `borg create` is run. We would like to have a more versatile way to run custom commands for different hooks. For example some users want to mount a drive before every borg command and unmount it afterwards. There should be hooks for these use cases. The custom commands could also be able to modify the behaviour of Vorta, e.g. through their output or by settings environment variables. The Vorta community did already thought about different ways of implementing such a feature. <br />
Our favourite one includes a script the user can configure that is called before and after every command. Vorta provides the script with information about the profile, repository and the hook the script is called for. The user can freely configure which commands the script executes for a given hook or set of arguments.<br />
**Task outline**:
Read [this thread][379]. Inform yourself about the use cases this feature might be able to help with.
Plan out the details of how this feature should work.
Implement GUI widget to configure the script.
Write code that makes vorta run the script for each hook and provides it with the correct arguments.
Write unittests for the implemented feature(s).
Write script template that allows users to get started quickly with configuring custom commands for common use cases.
Write documentation for this feature describing how to use it and how it works from a user perspective.<br />
**Additional details**: See issue [#379][379]<br />
**Possible mentors**: [@real-yfprojects][real-yfprojects], [@m3nu][m3nu], [@Hofer-Julian][Hofer-Julian]

[379]: https://github.com/borgbase/vorta/issues/379

### Other issues
You can also come up with own ideas to implement or choose to solve any other existing [issue](https://github.com/borgbase/vorta/issues).
Discuss your ideas with you prospective mentors.



## Borg

### Add `--format` option to `borg diff` command
**Difficulty**: Easy<br />
**Length**: 25 hours<br />
**Skills required**: Python, Unix<br />
**Description**: The similar `borg list` command already has a format option. This small task would add the same to `borg diff`.<br />
**Task outline**: This is a great starter task to find your way around the Borg codebase and make small edits.<br />
**Additional details**: See [this issue](https://github.com/borgbackup/borg/issues/4634)<br />
**Possible mentors**: [@m3nu][m3nu], backup mentor: [@ThomasWaldmann][TW]

### Update shell completions for Borg v2
**Difficulty**: Easy<br />
**Length**: 25 hours<br />
**Skills required**: Python, Shell<br />
**Description**: For the next release of Borg, a few commands have changed subtly. This small task would update shell completions for popular shells, like Zsh.<br />
**Task outline**: Review existing completions and adjust and test them for Borg v2<br />
**Additional details**: See [this issue](https://github.com/borgbackup/borg/issues/7011)<br />
**Possible mentors**: [@m3nu][m3nu], [@Hofer-Julian][Hofer-Julian], backup mentor: [@ThomasWaldmann][TW]

### Update intro video
**Difficulty**: Easy<br />
**Length**: 25 hours<br />
**Skills required**: Shell, reStructuredText<br />
**Description**: Borg's [website](https://borgbackup.readthedocs.io/en/stable/) shows a quick intro video that demonstrates how Borg works at a high level. There was already some work to automate the creation of this video, but still needs an update to cover the upcoming v2 release.<br />
**Task outline**: Review the existing script to create videos and adjust them for Borg v2<br />
**Additional details**: See [this issue](https://github.com/borgbackup/borg/issues/6303)<br />
**Possible mentors**: [@m3nu][m3nu], backup mentor: [@ThomasWaldmann][TW]

### Comparison with other backup tools
**Difficulty**: Easy<br />
**Length**: 175 hours<br />
**Skills required**: Unix, Shell, Google research<br />
**Description**: This would help users decide on the backup tool to use. Naturally there is no single best option for all use cases. This large task includes less programming and more research and qualitative work. You may need to write some scripts for benchmarking.<br />
**Task outline**: First step would be to determine the features to use for comparing. Then do qualitative research to find them for each backup tool. Finally set up a benchmarking process for quantitative comparison.<br />
**Additional details**: Some work on this was already done for [our docs](https://docs.borgbase.com/setup/) and a [recent benchmark](https://github.com/borgbase/benchmarks).<br />
**Possible mentors**: [@m3nu][m3nu], backup mentor: [@ThomasWaldmann][TW]

### Expand [Borg import tool](https://github.com/borgbackup/borg-import/)
**Difficulty**: Medium<br />
**Length**: 350 hours<br />
**Skills required**: Python, Unix<br />
**Description**: This is a large task, but doesn't require in-depth Borg knowledge. It would involve adding support for additional hardlink-based backup tools. So those users can migrate their existing backups into Borg.<br />
**Task outline**: Together with Borg maintainers you will decide on which backup tools to support for importing. Then research their format and add the import code and test cases. <!-- (TODO: Expand + confirm) --> <br />
<!-- **Additional details**: TODO<br /> -->
**Possible mentors**: [@m3nu][m3nu], backup mentor: [@ThomasWaldmann][TW]

Other issues tagged [help wanted](https://github.com/borgbackup/borg/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) and [good first issue](https://github.com/borgbackup/borg/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22)


## Borgmatic

### Restore a database backup to a different database or server
**Difficulty**: Easy<br />
**Length**: 30 hours<br />
**Skills required**: Python, Linux, relational database administration basics (PostgreSQL and/or MySQL/MariaDB)<br />
**Description**: Today, borgmatic supports creating database backups and restoring those backups to the same database. However, this doesn't support use cases likes: 1. Running a test restore to another database or server without impacting the production database, or 2. In the event of a database loss, restoring a database to a newly created replacement server with a different hostname and/or credentials.<br />
**Task outline**: Add command-line support to borgmatic's restore action to override the restored database name, hostname, port username, password, etc. and plumb those values through to the restore commands. Additionally, manually test on all database types borgmatic supports, update the existing documentation, and add/update tests for these features.<br />
**Additional details**: See [the ticket](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/326)<br />
**Possible mentors**: [@witten][witten], [@real-yfprojects][real-yfprojects] (backup mentor)

### Wrap all Borg sub-commands with borgmatic actions
**Difficulty**: Easy<br />
**Length**: 90 hours<br />
**Skills required**: Python, Linux<br />
**Description**: borgmatic is effectively a wrapper around Borg backup, providing additional features like a configuration file, database integration, etc. But borgmatic only wraps a fraction of the sub-commands that Borg provides. And for those that it does wrap, it doesn't necessarily support all command-line flags as borgmatic options. Users can always drop back down to running Borg directly for those missing sub-commands (or use the `borgmatic borg` action), but that doesn't provide all the conveniences of borgmatic and its configuration file.<br />
**Task outline**: Implement borgmatic actions for all Borg sub-commands that are not yet implemented. For each Borg flag within those sub-commands, decide whether it makes sense to add a new borgmatic configuration option for it—or whether it would be more appropriate as a borgmatic action command-line flag. Also as part of this work, consider implementing missing flags/options on existing borgmatic actions.<br />
**Additional details**: Not all Borg sub-commands make sense to wrap. For instance, Borg invokes `borg serve` internally, and there's likely not a good use case for running it via borgmatic. Similarly, some Borg flags like `--info` and `--debug` shouldn't be exposed directly via borgmatic configuration options or command-line flags, because borgmatic uses them implicitly (e.g. via `--verbosity`) without exposing them to the end-user.<br />
**Possible mentors**: [@witten][witten], [@real-yfprojects][real-yfprojects] (backup mentor)

### Bootstrap a borgmatic restore from nothing
**Difficulty**: Medium<br />
**Length**: 80 hours<br />
**Skills required**: Python, Linux, relational database administration basics (PostgreSQL and/or MySQL/MariaDB)<br />
**Description**: borgmatic is great for restoring the occasional accidentally deleted file or database, but it's not as streamlined for the use case of spinning up an entire replacement system from nothing in the case of catastrophic server loss. That's because in order to function, borgmatic needs a configuration file with a list of Borg repositories to restore from, databases to restore, credentials, etc. <br />
**Task outline**: Design and implement a better, more streamlined workflow for bootstrapping the restore of backed up files and databases to a totally blank system. This could include approaches like: 1. Automatically storing borgmatic configuration in a canonical location in any backup archive such that it can be restored or used upon restore, 2. Automatically storing borgmatic database configuration along with each backed up database dump so as to facilitate restore, and/or 3. Implementing a new borgmatic action like `borgmatic bootstrap` to provide the user with an entry point to some of these features. Additionally, update the documentation and tests accordingly.<br />
**Additional details**: See a [related ticket](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/345)<br />
**Possible mentors**: [@witten][witten], [@real-yfprojects][real-yfprojects] (backup mentor)

### Perform ZFS filesystem snapshots
**Difficulty**: Hard<br />
**Length**: 150 hours<br />
**Skills required**: Python, Linux, relational database administration basics (PostgreSQL and/or MySQL/MariaDB)<br />
**Description**: borgmatic creates backup archives by reading a collection of files on a filesystem. However, this can result in inconsistent backups if the files change as borgmatic/Borg are reading them, which may pose problems for some users / use cases. A common solution today is to take advantage of the snapshotting capabilities of various filesystems like ZFS to produce a consistent view of the filesystem from a particular point in time, but those snapshots are not natively integrated with borgmatic.<br />
**Task outline**: Implement native ZFS support in borgmatic such that a snapshot is created before backups occur and then the snapshot is removed / cleaned up afterwards. This should ideally be integrated with borgmatic via a new general-purpose filesystem snapshotting hook internal API (analogous to the existing database hook internal API already in place) so that subsequent projects can support other filesystems. Additionally, update the documentation and tests accordingly.<br />
**Additional details**: See [the ticket](https://projects.torsion.org/borgmatic-collective/borgmatic/issues/261)<br />
**Possible mentors**: [@witten][witten], [@real-yfprojects][real-yfprojects] (backup mentor)

Also see [good first issues](https://projects.torsion.org/borgmatic-collective/borgmatic/issues?q=&type=all&state=open&labels=52&milestone=0&assignee=0&poster=0).


## DevOps and Packaging
For the [Borg+Borgmatic Docker image](https://github.com/borgmatic-collective/docker-borgmatic) and [Ansible role](https://github.com/borgbase/ansible-role-borgbackup)


### Add more validations to Molecule tests
**Difficulty**: Medium<br />
**Length**: 75 hours<br />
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
