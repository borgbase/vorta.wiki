# Introduction

This idea page is for multiple Borg-related projects listed below. In short what each project does:

- **Borg** is a Python-based file backup tool. It can also compress, encrypt/authenticate and deduplicate the data. [Repository for Borg](https://github.com/borgbackup/borg/)
- **Vorta** is a desktop GUI for Borg. It sits in your task bar and runs backups in the background. You can also use it to view and restore different versions of your files. Vorta officially supports Linux and MacOS while the community is currently testing running vorta on Windows. Our latest release was downloaded over 9000 times via flathub or the MacOS installer. However many users install Vorta from the package repository of their Linux distribution. [Repository for Vorta](https://github.com/borgbase/vorta/)

In addition we have an [Ansible role](https://github.com/borgbase/ansible-role-borgbackup) and a [Docker image](https://github.com/borgmatic-collective/docker-borgmatic) to make installing Borg and Borgmatic easier on servers.

**Technologies used**: All projects use Python as main language. Vorta also relies on Qt for the GUI parts. The devops tasks use Ansible and Docker.


# Join the Borg Collective for Google Summer of Code 2025

GSoC is a program that allows students and open source beginners to learn contributing to an open-source project while receiving a stipend from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://developers.google.com/open-source/gsoc/).

The Borg Collective is part of the Python Software Foundation. Please read about our [expectations](https://wiki.python.org/moin/SummerOfCode/Expectations).

## Getting Started

1. Get in touch on [Github](https://github.com/borgbase/vorta/issues/2203) or [IRC](https://matrix.to/#/#vorta:matrix.org) and tell us that you are interested in one of our projects. This doesn't represent any commitment to apply as a contributor. You can choose to apply for a different project at any time.
2. Select an easy issue which are tagged/labelled with `good first issue` and try solving it. (view such issues in each project: [Vorta](https://github.com/borgbase/vorta/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and [Borg](https://github.com/borgbackup/borg/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). This allows you to get to know the project and its source code. This helps you determining whether it suits you and whether you want to apply as a contributor. Solving an issue and opening a pull request (PR) for it will also be required for applying.
3. Before working on an issue, please comment and make sure it's assigned to you, so no duplicate work is done. Also outline *how* you plan on solving the issue, so you are on the right track from the start. We can give you some hints on how to go about, but we also want to see how you manage on your own.
4. Open a PR fixing the issue. We will then review it as usual. Don't feel discouraged if the reviewer requests changes to your PR. This doesn't question your skills. We just want the code to meet our (formal) standards.
5. When you are sure that you want to apply as a contributor to one of our projects, it is time to discuss the [project ideas](#project-ideas) that you are interested in with your prospected mentors on [IRC/Matrix](https://matrix.to/#/#vorta:matrix.org). We will set up a private room with the relevant members. Make sure to communicate your current knowledge and expertise so that your prospected mentors can guide you adequately. After this step you should have a clear understanding of task you will apply for including expected results, tasks and steps towards that goal, time effort.
6. Your prospective mentors will then help you with writing your application. It is very important to check in with them on your application before submitting. Else your likelihood of being accepted shrinks drastically. To get quick feedback it's best to share your application using something like Google Docs with comments enabled.

During all steps communication is key. Talk to the mentors as well as other community members, take their feedback and advise into account.
You can find more information about the process alongside tips on the [website of the PSF](https://python-gsoc.org/index.html#gettingstarted).

To start coding, see the existing contributor guides for each project and setup your development environment:
- [Vorta](https://vorta.borgbase.com/contributing/)
- [Borg Backup](https://borgbackup.readthedocs.io/en/stable/development.html)

Feel free to ask questions. On your journey you might encounter unclear, insufficient or missing documentation.
Don't hesitate to point out the problems, so we can help you out as well as improve the documentation of our projects.

## Mentors

You will be working with the below maintainers to implement your projects and learn more about the daily tasks of maintaining an open source project. Please don't tag any mentors. We will see your comment or PR and someone will respond if you have a question.

- @m3nu: Primary mentor for Vorta
- @ThomasWaldmann: Mentor for Borg (backup mentor)
- Backup mentors and reviewers: [@real-yfprojects](https://github.com/real-yfprojects), [@Hofer-Julian](https://github.com/Hofer-Julian)

# Project Ideas

These are tasks you can work on. **You can combine any number of tasks, so they add up to a full- or part time project.** You can also suggest your own tasks to supplement the ones below. Especially if they are related. Keep in mind that this is not about picking the easiest tasks, but learning something that will be useful later. It's best to pick tasks from a single project, so you can work with the same mentor the whole time. Stated lengths are preliminary approximations.


## Vorta

### Unify file selector
**Difficulty**: Medium<br />
**Length**: 90 hours<br />
**Skills required**: Python, Qt<br />
**Description**:
Currently we have 2 file selectors for files and folders due to limitations in Qt. This project would use a custom Qt file selector class to unify them.<br />
**Possible mentors**: [@m3nu][m3nu]

### Change repository password
**Difficulty**: Medium<br />
**Length**: 90 hours<br />
**Skills required**: Python, Qt<br />
**Description**:
Currently there is no way to change the Borg repository passphrase. See [this issue](https://github.com/borgbase/vorta/issues/303) for more.<br />
**Possible mentors**: [@m3nu][m3nu]

### File selector dialog for excluded files and folders
**Difficulty**: Small to Medium<br />
**Length**: 90 hours<br />
**Skills required**: Python, Qt<br />
**Description**:
This will allow users to use a file selector dialog to add excluded file paths. Instead of pasting or writing match expressions. See also [this issue](https://github.com/borgbase/vorta/issues/2144)<br />
**Possible mentors**: [@m3nu][m3nu]

### Speed up Extract dialog, better logging
**Difficulty**: Medium<br />
**Length**: 90 hours<br />
**Skills required**: Python, Qt<br />
**Description**:
If there are hundreds of thousands of files, it can take a while for the Extract dialog to parse the list of files from Borg. This project would try to speed it up and also give better logging by removing the secondary logging below the Archive table. See [this](https://github.com/borgbase/vorta/issues/1570) related issue.<br />
**Possible mentors**: [@m3nu][m3nu]


### Error handling and report dialog/wizard
**Difficulty**: Medium<br />
**Length**: 90 hours<br />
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
**Length**: 25 hours<br />
**Skills required**: Python, Qt, Regex, Linux<br />
**Description**: Last year we added a new exclusion dialog. It allows to ship presets that users can easily exclude in their backups. E.g. to exclude all webdev files. This task would look into how to best add more built-in exclusions while keeping the proecess maintainable.<br />
**Task outline**:
Research exclusion patterns that would be useful to include
Suggest ways to ship them in Vorta, but also keep them updated
Implement any changes needed in Exclusion dialog<br />
**Additional details**: See discussion [#1231](https://github.com/borgbase/vorta/discussions/1231) <br />
**Possible mentors**: [@real-yfprojects][real-yfprojects], [@m3nu][m3nu], [@Hofer-Julian][Hofer-Julian]

### Other issues
You can also come up with own ideas to implement or choose to solve any other existing [issue](https://github.com/borgbase/vorta/issues).
Discuss your ideas with you prospective mentors.


## Borg

Issues tagged [help wanted](https://github.com/borgbackup/borg/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) and [good first issue](https://github.com/borgbackup/borg/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22)

## DevOps and Packaging
For the [Borg+Borgmatic Docker image](https://github.com/borgmatic-collective/docker-borgmatic) and [Ansible role](https://github.com/borgbase/ansible-role-borgbackup)

### Update Ansible role for new Borgmatic config file format
**Difficulty**: Medium<br />
**Length**: 90 hours<br />
**Skills required**: Ansible, Docker, Linux<br />
**Description**: Borgmatic's config file format has rapidly changed and our Ansible role hasn't fully caught up yet. This project would work on adding the new file format as template, adjust testing and add a condition on when to use which version. Also address smaller issues related to recent Borgmatic updates, like database hooks.<br />
**Task outline**: Research how verification is done at similar projects. Then make a list of things we like to test. Then see which ones we *can* test in the context of a Docker test.<br />
**Additional details**: See [this issue](https://github.com/borgbase/ansible-role-borgbackup/issues/145) for more.<br />
**Possible mentors**: [@m3nu][m3nu]


### Add more validations to Molecule tests (low priority)
**Difficulty**: Medium<br />
**Length**: 90 hours<br />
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
