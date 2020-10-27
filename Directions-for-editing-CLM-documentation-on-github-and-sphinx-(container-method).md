## Intro to the CTSM documentation

**NOTE: This documentation is in development - it shows how to use the CESM Docker container to generate the documentation**

The CTSM documentation is written using [reStructuredText markup
language](http://www.sphinx-doc.org/en/stable/rest.html).
ReStructuredText is a markup language, like HTML, markdown or
latex. (See below for more resources on learning reStructuredText.)

[Sphinx](http://www.sphinx-doc.org/en/stable/index.html) is a python
tool for publishing reStructuredText documents in other formats such as
HTML and PDF.

The CTSM documentation source is stored in the `doc/source` directory of
the main CTSM repository. The built documentation is stored in the
gh-pages branch of the [ESCOMP/ctsm-docs
repository](https://github.com/escomp/ctsm-docs). The Sphinx-generated
HTML pages are accessible from URL
[https://escomp.github.io/ctsm-docs/](https://escomp.github.io/ctsm-docs/)

## What do I, as a contributor, need to do to update the tech note for my new feature?

As a contributor to CTSM, you don't necessarily need to know all of the
information laid out below. If you need to update the tech note for some
changes you have made, you should add or edit the necessary rst files in
`doc/source/tech_note` on your CTSM branch. Then simply commit your
changes to these rst files just as you would do for changes to Fortran
source files, and include these rst changes in your Pull
Request. Ideally these documentation changes will be on the same branch
and the same Pull Request as the related source file changes, but they
can also be made later, on a separate branch, and submitted to us via a
separate Pull Request. In either case, the CTSM maintainers will review
the documentation changes in the Pull Request and merge these changes to
CTSM's master branch when ready.

You do *not* need to open a Pull Request for the built documentation:
one of the CTSM maintainers will rebuild the documentation
later. However, if you have made more than minor edits to the
documentation, we prefer if you have tested the documentation build to
make sure there are no errors in the edited rst files and that the html
documentation appears how you intended. But you do *not* need to send us
or point us to your rebuilt documentation: One of the CTSM maintainers
will build the documentation themselves to review the build.

If you need to build the documentation, and/or if you need to change or
add any images, you will need to keep reading for instructions on
installing and using `git lfs`.

## One-time setup needed for a given machine

The CESM Docker container has all the necessary software (Git-LFS, Sphinx,
the Sphinx theme, latexmk, etc), and will work on Windows, Linux and Mac
systems equally.  Installation, then, simply requires three steps:
 1) Download and install Docker
 2) Download the CESM container image (see below for other options)
 3) Running the container, mapping a local directory into it

### Download and install Docker

Download from [Docker](https://www.docker.com/products/docker-desktop) and follow the instructions.  

### Download the CESM container image (recommended - but other options listed below)

Once Docker is successfully installed, you can obtain the CESM container via running the following command:

_docker pull escomp/cesm-2.2_

(This should work in the Windows command-prompt, Mac shell and Linux terminals.)

The image, in several layers, is about 2GB in size, so it'll take a little bit to download.

### Run the container

There are multiple ways to run the container - we'll cover two here.  To run it interactively, 
when you want to build the documentation, you can use a command like the following (for Mac/Linux):

_docker run -it --rm -v ${HOME}:/home/user_

This tells docker to _run_ the container (_docker run_), interactively with a terminal (_-it_), 
to clean up the container after running (_--rm_), and most importantly, to map the ${HOME} directory 
into the /home/user directory inside the container (_-v ${HOME}:/home/user_).  

It's up to the user to choose what directory to mount; mapping your whole home directory will make it all
accessible to the container, but often times we just want a project directory - for example, on Joe Smith (jsmith)
might want to map the 'docs' directory into the container from his Mac, and could do this via the following 
-v option:

_-v /Users/jsmith/docs:/home/user_

It's _recommended_ to use a subdirectory, as this avoids issues with the container reading startup files like .bashrc in
your home system, possibly leading to issues.  

The second way of running the container is to run it as a 'background' process.  This is similar to above, but we'll add
the '-d' flag for detached mode, and ideally (on newer versions of docker), the '--name' option as follows:

_docker run -it --rm --name cesm -d -v ${HOME}:/home/user_

By providing a name, we give an easier way of shutting down our docker container later if desired (eg, 'docker kill cesm').  Running the container in the background will return the user to the system shell immediately, but a 'docker ps' command will show the running container.
To connect to a running container, you can then use the 'docker exec' command with the name, as below:

_docker exec -it cesm /bin/bash -l_

For far more information on running Docker containers, you can look at [Docker's documentation](https://docs.docker.com/engine/reference/run/)


### Alternative Docker images & potential issues

Since the CESM image is large (~2GB) and includes CESM functionality that might not be necessary for users who are simply updating documentation, a 'sphinx' image is also available (_docker pull escomp/sphinx_), but this is a trial image and receives less testing than the CESM image.  Please do provide feedback on any issues you encounter.  The Sphinx image is only 1GB, and is run in the same fashion as above.

A rare issue to be aware when running either container is a 'system error' when writing to a mounted directory.  In the event this happens, simply re-running the previous command has worked every time.  This is a Docker issue.



## Management of image files

Image files are tracked using Git LFS (Large File Support). The images
are stored somewhere on GitHub, but aren't actually part of the main repository.
Instead, the repository contains small text files that direct git-lfs to
the appropriate storage location on GitHub.

For the most part, you can remain blissfully unaware of the details of
how this works. For example, if you want to add a new image file to the
repository, the process is just like adding any other file to the
repository, as long as you have installed git-lfs. In addition, building
the documentation does not require any additional steps - again, as long
as you have installed git-lfs. But here are some notes that may help
you:

### Obtaining the image files

We have configured git-lfs for CTSM so that it does *not* pull down any
images by default, since these images are only rarely needed. If you
have cloned CTSM or updated an existing clone and want to get the latest
version of the image files, you can run:

```
git lfs pull --exclude=""
```

Note that this is done automatically when building the documentation
via the Makefile, as described below.

### Seeing what files are tracked by git-lfs

To see what file types (extensions) are tracked by git-lfs, run the
following from within your CTSM clone:

```
git lfs track
```

To see every file currently being managed by git-lfs, run the following
from within your CTSM clone:

```
git lfs ls-files --exclude=""
```

### Adding a new image file type

If you want to add a new image file type, with an extension not
currently being managed by git-lfs, use this process **before** adding
the file to the git repository. Note that this assumes that you are in
the top-level directory of your CTSM clone:

```
git lfs track "*.extension"
git add .gitattributes
git commit -m "Use git-lfs for *.extension files"
```

Then you can check that it worked by running `git lfs track`. Finally,
you can add your new file with standard `git add` and `git commit`
commands.

## Procedure for building the html documentation

The following procedure assumes you have a clone of CTSM that is checked
out at the branch from which you want to build documentation, and that
you have run `./manage_externals/checkout_externals` to update your
externals in your checkout (this is needed to get the README files in
`PTCLM`, which are referenced by the documentation build).

### Building a test version of the documentation for your own review

If you are simply building a test version of the documentation for your
own review, you can do this in a temporary folder anywhere you
want. (But you may want to follow a procedure similar to the one
documented below for updating the official html documentation: That
allows you to do an incremental build rather than building the whole
documentation from scratch, which can take about 1/2 hour. You can just
avoid committing and pushing when following that procedure, if all you
want is to preview the documentation for your own review.) For example,
to do this in a directory named `my-ctsm-docs` in your home directory,
do the following from the `doc` directory of your CTSM clone:

```
mkdir ~/my-ctsm-docs
make BUILDDIR=~/my-ctsm-docs/ html
```

The location of these files will depend on what director you mapped into the container, but you should 
be able to navigate to that directory and click on the 'index.html' file to view the built documentation 
in your preferred browser.  Alternatively, open it directly in a different one.

(Note that the version dropdown menu will not work in these local
previews.)

### Updating the official html documentation

If you want to update the official html documentation, follow the below
procedure. (You can also use this procedure if you only intend to build
a test version for your own review. This can be helpful because this
procedure allows for an incremental build rather than building the
entire documentation from scratch.) First clone the ctsm-docs repository
to somewhere outside of your main CTSM repository. Here we'll assume
that you are cloning this to your home directory:

```
cd ~
git clone https://github.com/ESCOMP/ctsm-docs.git
```

Or, if you already have a copy of ctsm-docs, make sure it is up-to-date
as follows:

```
cd ~/ctsm-docs
git checkout -- .
git pull
```

Next, `cd` to the `doc` directory of your main CTSM clone; for example,
if CTSM is also checked out in your home directory:

```
cd ~/ctsm/doc
```

Then, to perform an incremental build (only updating files that need to
be updated), run the following. **Note that the following assumes you
are building the documentation for the master branch; if you are
building the documentation for one of the release branches, replace**
`master` **with the appropriate version.**

```
make BUILDDIR=~/ctsm-docs/versions/master/ html
```

However, if there have been significant changes to the documentation
since the last documentation build, and you are intending to push the
new build back to GitHub, it's probably best to first clean out the old
build in order to remove any no-longer-relevant files. The downside of
doing this is that the full documentation rebuild will take about 1/2
hour:

```
make BUILDDIR=~/ctsm-docs/versions/master/ clean
make BUILDDIR=~/ctsm-docs/versions/master/ html
```

You can preview the documentation as noted above.

Then commit and push the rebuilt documentation as follows:

```
cd ~/ctsm-docs
git add .
git commit -m "YOUR MESSAGE"
git push origin gh-pages
```

Within a few minutes, the official documentation at
[https://escomp.github.io/ctsm-docs/](https://escomp.github.io/ctsm-docs/)
will be updated automatically. Note that you can also fork the ctsm-docs
repository and push the gh-pages branch to your fork to allow others to
preview the documentation before you overwrite the official
documentation.

### Adding a new version

If you want to add a new version of the built documentation, so that it
appears in the dropdown menu, follow this process:

- In the ctsm-docs repository, create a new directory under `versions`
  with the name of the new version. Our convention is that this name
  should be the same as the name of the branch in the main CTSM
  repository that contains this version of the documentation source.
  
- In the ctsm-docs repository, add a line in the file
  `versions/versions.json`. Note that each line is a colon-delimited
  mapping; the name before the colon is the directory name (i.e., the
  name of the directory you just created, which is the same as the
  branch name in the CTSM repository), and the name after the colon is
  the version name that you want to appear in the dropdown menu. Make
  sure there is a comma at the end of every line except for the last in
  this file.

- In the main CTSM repository, check out the branch from which you want
  to build the documentation.
  
- In the main CTSM repository, edit the file `doc/source/conf.py`: edit
  the `version` and `release` variables (these should probably be the
  same as the version name that will appear in the dropdown menu) and
  anything else that needs to be changed for this release (`copyright`,
  etc.)
  
- Build the documentation as described above, being sure to specify your
  new directory for `BUILDDIR`.

## Building a pdf of the tech note

To build a pdf of the tech note (note that we currently do not support
building a pdf of the user's guide), do the following from the `doc`
directory of your CTSM clone:

```
mkdir ~/my-ctsm-docs-pdf
make BUILDDIR=~/my-ctsm-docs-pdf/ latexpdf
```

The pdf will appear at `~/my-ctsm-docs-pdf/latex/clmdoc.pdf`.

## Resources for learning markup with reStructuredText and using Sphinx.

* [reStructuredText Primer](http://www.sphinx-doc.org/en/stable/rest.html)
* [ReST Syntax](https://wiki.typo3.org/ReST_Syntax)
* [Sphinx (including how to get Sphinx)](http://www.sphinx-doc.org/en/stable/)
* [reStructured syntax](http://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html#tables)



