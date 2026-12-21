# Symbolics Notes and Positions

## Overview

This folder contains artifacts that were ***not official documents of
X3J13 but rather Symbolics-internal artifacts.*** But I think they
offer a fascinating view into the kinds of effort that sometimes went
into the process behind the scenes, and what kinds of technology were
used to manage it.

### About Confidentiality

It's my informal belief (the original company is dissolved so there is
no one to speak for it) that though at the time it would have been
considered mildly confidential (note weak phrasing even on the first
document, which has my own hand-written admonition saying "These notes
are potentially not for non-Symbolics people to read. Please don't
browse without permission."), once the standard was published, they
lost any strategic power and became just historical artifacts.

When constructing this archive, I contacted Moon to see if he minded
having these notes of mine go public, since there are likely some of
his personal impressions somewhere in there; he said &ldquo;Better to
have the unfiltered primary sources available to future researchers
than for me to worry about the fact that I disagree with some
decisions I made 40 years ago.&rdquo; I heartily agree, and have tried
wherever possible to adhere to such a standard myself.

&emsp;&mdash;_Kent Pitman_, 20-Dec-2026

# &ldquo;Positions&rdquo; documents

### Context &amp; Process

For several years, David Moon and I (Kent Pitman) were the Symbolics
primary and alternate representatives, respectively. I maintained an
ever-growing document that was a master list of all the cleanup issues
that might come up at meetings along with information about the
history and current Symbolics position. Using this document, either
Moon or I would immediately have a sense of what our corporate
position was if something came up for vote.

I suspect I created the initial version of this by writing a Lisp
program to map over my local collection of cleanup issues (since there
was no web then, just FTP sites, email, and locally cached copies) and
heuristically extract the relevant metadata from each (since cleanup
issues, by design, contain their own metadata) to create entries for
each of these. I doubt I did that part by hand. The rest of the
evolution of the notes, however, keeping everything up-to-date, was
necessarily a manual process.

The document I took to the meeting had a bunch of blank pages at the
start of it to take notes in, with current positions and other notes
on all the issues following that. During the meeting, I wrote in the
blank pages and on the various positions pages, then after the meeting
I brought the positions file up to date so that we could do the same
again for the next meeting.

### Inventory of &ldquo;Positions&rdquo; documents

These are the meetings for which I kept such hardcopy positions
documents (and sometimes bundled-in meeting notes). The hand-written
notes on each version got absorbed into later versions for use at
later meetings, and then new notes added to those in a cycle.

Note also the version numbers (file version ranging from 322 to 580 in
these snapshots). Dynamically, within the company, between meetings,
this file was available to Symbolics people who wanted to know the
status of any issue, so they might have seen documents that were
between the ever-changing versions. I suspect such uses were not
super-common, but as a matter of our culture, all this was on shared
servers where people could browse around if they were curious.  And I
may have been asked questions where I just referred people to this
document.

| Notes<br />pages | Positions<br />pages | Total<sup>&dagger;</sup><br />Pages | Location | Meeting Date | File (&amp; file date) |
| :--------------: | :------------------: | :--------------------------------:  | -------: | -----------: | :--------------------- |
|  2 |  68 |  70 | Kauai, HI         | Jan 16-18, 1989 | [`positions.text.322`](1989-01_Symbolics_notes_by_KMP_for_X3J13_Jan89_meeting_in_Kauai_HI.pdf)         (1989-01-13) |
|  0 |  90 |  90 | Fairfax, VA       | Mar 28-30, 1989 | [`positions.text.407`](1989-03_Symbolics_notes_by_KMP_for_X3J13_Mar89_meeting_in_Fairfax_VA.pdf)       (1989-03-27) |
| 10 | 129 | 140 | Palo Alto, CA     | Nov 6-8,   1989 | [`positions.text.516`](1989-11_Symbolics_notes_by_KMP_for_X3J13_Nov89_meeting_in_Palo_Alto_CA.pdf)     (1989-11-03) |
| 16 | 139 | 156 | Burlington, MA    | Jun 7-8,   1990 | [`positions.text.518`](1990-06_Symbolics_notes_by_KMP_for_X3J13_Jun90_meeting_in_Burlington_MA.pdf)    (1990-06-06) |
|  9 | 160 | 169 | Mountain View, CA | Mar 21-22, 1991 | [`positions.text.558`](1991-03_Symbolics_notes_by_KMP_for_X3J13_Mar91_meeting_in_Mountain_View_CA.pdf) (1991-03-19) |
| 23 | 175 | 198 | Cambridge, MA     | Dec 9-10,  1991 | [`positions.text.580`](1991-12_Symbolics_notes_by_KMP_for_X3J13_Dec91_meeting_in_Cambridge_MA.pdf)     (1991-12-09) |

<sup>&dagger;</sup>Where &ldquo;Total pages&rdquo; seems off by one,
it's because the physical pages were 2-sided copies of an odd number
of pages and the back side of the final sheet got scanned, so there's
one additional scanned page beyond the numbered pages.
