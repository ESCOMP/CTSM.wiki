# January 4, 2018

## Agenda

* [ ] Agendas now stored in the notes

* [ ] Git migration follow-up: see email from Bill before the holidays

* [ ] Ditching origflag

* [ ] Status of lateral flow modularization



# January 3, 2018 - Software Meeting

Present: Dave Lawrence, Rosie Fisher, Ben Andre, Mariana Vertenstein,
Bill Sacks, Erik Kluzek.

## git transition

We don't want to switch over to git until we're ready to totally drop
the svn trunk

The git transition will be in beta09. There are still some changes
needed in beta08, in the next week or so.

Still more work is needed to get tools working, probably. Erik will work
on that.

Let's create a stable development branch in git, so we can bring
together whatever changes in git we want. We can start with that at the
head of the branch in pr #189.

People feel that the svn to git migration is good to go: we won't need
to redo this. So it's safe to base other changes off of what's there.

### tagging

What is the workflow for tagging once we've moved to git? Do we want to
make a tag every time a PR is merged to master, or make less frequent
tags?

Initial feeling is that we don't need to tag everything.

We could distinguish between documentation-only changes (or things like
.gitignore) vs. substantive changes (code, updating version of mosart,
etc.) - allowing documentation-only changes to come to master without
full testing and without being tagged.

Dave points out that our whole tag numbering will need to change with
CTSM, since it is a multi-model system - so the science version is kind
of meaningless.

## PDF of tech note?

You should be able to do `make latexpdf`. You need the right tools
installed for that to work, though. One problem is that the tech note
and User's Guide may be bundled into one pdf.


