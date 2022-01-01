TODO: This needs considerable editing...

Things that must be supported:

- Create, edit, display ArM5 character data

- Supports a SINGLE character.
  If the implementation happens to support loading one or another character ("switching" between them), that would be fine -- so long as it does not increase the burden of the release.

- Supports a user doing things with it, and "logs" some label for "who" alters a character (creation, recording a Journal Entry, etc).  A field for "created by" and a field for "owner" may exist and be filled out. No support for multiple users beyond this.

- Can make (grog, companion, magus) characters, via the Detailed character generation process of ArM5.
    - Ability to create based upon template characters is "nice to have", but not required for this release.
    - Ability to do chargen using "packages" for XP is "nice to have", but not required for this release.  It may prove expedient to allow selection of "Sample Childhoods", per ArM5 pg 31 -- this is not essential. 
.
- A newly created, as near "blank" as possible character has the following state:
    - The (eventual) Character Type is specified (grog, companion, magus)
    - Size 0, Confidence (by type), Aging/Decrepitude 0, Warping 0
    - Characteristics are displayed as (0,0,0,0) and (0,0,0,0), with 7 Characteristics Points (which are not yet assigned).
    - Initial Age is 5, with (120 XP) not yet allocated (including Native Langauge, as the Flaw Feral Child might be selected in a subsequent step)

Note: Support for making child characters at arbitrary ages (per "Apprentices" rules, for ages 0..5), and other aspects of chargen tweaked by "Apprentices", will be part of a subsequent release.

In other words, this is the "Initial State".
We need to determine whether (class and objects-wise) this makes more sense as
- A distinct kind of entity, which the Journal consults, or contains as a member
- The initial, "first" Journal Entry, which is completed by (allocating Early Life XP, and selecting any Virtues/Flaws which are necessary to be coherent, such as Feral Child, Faerie Upbringing, etc)

- Some UI should display Decrepitude / Total Aging Points
    "Nice to have" some display of how Aging Points are applied to Characteristics (or not, if you have Unaging)

- Some UI should display Warping Score/ Warping Points

- Some UI should display Confidence Score / Confidence Points

- Some UI should display Faith Score / Faith Points
    Note that Score comes from True Faith, 
    but any character could have Faith Points 
    (from such as having attended Mass)
    "Nice to Have" display Faith Score of a Relic

- Some UI should display Magic Resistance. This can be
    - from the Parma Magica (for each Art), or 
    - from Faith Score or Guardian Angel or a Relic (same for all Arts, some of these combine). 

- Must be able to assign Characteristics Points.
- Characteristics should be altered by (Giant Blood, Large, Small Frame, Dwarf) and (Improved Characteristics, Weak Characteristics) and (Great <Characteristic>, Poor <Characteristic>).

- It may be helpful for the UI to allow selecting Characteristic-altering Virtues/Flaws during the Characteristics "wizard UI step".
    Alternatively, having the UI allow moving forward/backward among "steps" for such considerations is a possible means. 
.
- Must be able to select Virtues and Flaws
- Amount of Virtue/Flaw points based upon character type (grog, companion, magus)
    As mentioned previously, certain V/F imply that selecting them earlier, or allowing movement back/forth between steps, would be helpful.

    In general, having a V/F should result in appropriate changes reflected in various values/totals.  This is for modifiers which "always apply".  Situational modifiers might be supported by displaying (next to the relevant places) a notation such as:
    (Virtue) Special Circumstances: +3 to Casting Totals when <free-form condition text here>

    If implementation of a particular V/F is discovered to produce notable complications, or add habitat for weird bugs, (etc), then it may be valid to PUNT on supporting that V/F.  If so:
    - Document that this is so, in release notes and in a Trello card
    - Either remove the V/F from the in-app selectable lists, or leave it, with a warning shown that it is Unsupported 
.
- Must be able to assign Early Life XP
- Must be able to assign Later Life XP
- (Magi only) Must be able to assign Hermetic Apprenticeship XP (240 XP, recommend 120 to Abilities and 120 to Arts), and initial Spells (120 Levels, restricted by assumed Lab Totals)

- Support for post-Apprenticeship chargen (Magi taking additional post-Gauntlet years of XP) is for a future release.
.
- In addition to Character Creation, it must be possible to accomplish Character Advancement (post-chargen), via adding new Journal Entries for successive Seasons.
    Entries contain activities, some of which contain character-data-altering results such as:
    - Gain XP via <method> with <other relevant info>
    - Gain/alter/lose Virtues or Flaws, via such as Initiation, Pilgrimage, or Twilight (must offer at least one means; others might be deferred to a subsequent release)
    - Alterations to other character data, such as (Personality Traits, Reputations, increase in Confidence Pool size or Confidence Score, ...)

- Must be able to specify Personality Traits
    Three personal Personality traits, with values in the range (-3 .. +0 .. +3)
    In addition, certain Virtues/Flaws imply the addition of Personality Trait(s) with minimum Scores. These should be added upon V/F selection. 
.
- Must be able to specify starting Reputations, of at least trivial value (XP 0..5, Score 0 or 1).
    Certain V/F specify starting with notable Reputations, for good or ill.  These should be added upon V/F selection.
.
-Must be able to select some elementary equipment, notably:
    - any Armor worn
    - any Weapons wielded

- Combat totals for (Brawling:  fist / dodge, as well as any selected weapons) should be calculated.
Any relevant V/F should apply their effects.

- Combat/wounds values for Soak, Fatigue Roll and such should be calculated.
Any relevant V/F should apply their effects. 
.
- Certain basic Biographical data fields should be offered, so that they may be filled out.  Currently, these will generally not have any game effect, nor imply any implementation beyond "allow to specify/edit, and display them".
.
- Some UI should display Abilities data, and allow for editing.
    Default model to follow is per the PDF character sheet posted in ui-mockups 

- Some UI should display Arts data, and allow for editing.

- Some UI should display the various kinds of Casting Totals formulae, and either
    - Allow selecting Arts via <combo for Technique> <combo for Form>, to display the Casting Totals (prior to any die rolled) for ONE combination
    - Display a grid of <The 5 Techniques> x <The 10 Forms> to show Casting Totals (prior to any die rolled) for ALL combinations at the same time
.
- Some UI should display the various kinds of Lab Totals, in a manner analogous to Casting Totals, above
    - Select Arts, show value for 1 combination
    - Display a grid, show values for all 50 combinations

- Some UI should display Spell Design information, at least the available Ranges, Durations, Targets and their cost in +N Magnitudes

- Some UI should allow for recording quantities of Vis (of each Art), regular gains/losses (such as from Personal Vis Source, or from ongoing incoming payments, or outgoing debt repayments).
    It would be "nice to have" textual descriptions of vis sources involved, beyond these basic numbers "N pawns of Ignem per Year". 
.
- Fields should exist for various Personal Circumstances of Wizardry (especially: Twilight experiences and Twilight Scars, but the list described in the aforementioned PDF character sheet would be useful) to be filled out / edited / displayed.
.
- Some UI should display known spells (Formulaic and Ritual), and also allow specifying useful/favorite Spontaneous Spells in the same area.
    Default model to follow is per the PDF character sheet posted in ui-mockups
.
- Some UI is needed for the Journal.
    This one will need more TLC and vigorous specification efforts, before implementation is straight-forward.
This has potentially-subtle behaviors related to considerations such as:
    - Adding a new Journal Entry
    - Saving a new/edited Entry, leaving it in a state which may be (incomplete) or (complete).
        - An incomplete entry, for example, might indicate that N XP were gained, but not specify where they were assigned.
        - "Spanning" entries (such as "Early Life: 5 years, 120 XP") start as incomplete, with N XP, but without XP assigned.
    - Editing an existing (incomplete or complete) Entry
    - Deleting an Entry
    - Altering character data in the Initial State, which may imply that (some or all) of the subsequent Journal Entries should be (altered, deleted, etc)
.
- Distinct from the UI (used for purposes of entry, editing, etc of the Journal) it may be useful to have a distinct "View Journal" UI/layout.
    This might display Journal Entry data in a more terse form, so as to emphasize the narrative and essential numbers, at the expense of showing  full detail.  This might mean: 
    "Season XXX: Studied Leadership (+14 XP) from <name of text>"
rather than:
    "Season XXX: Studied Leadership (+14XP, Gain Limit=5) from <name of text> (L=5, Q=11, +3 Book Learner)"
or some such thing.

- Distinct from the overall UI (and any View Journal UI/layout), a printed character sheet will need a distinct layout.
    For future release, to be able to produce a beautiful printed character sheet (and likely with many layout options/preferences) will be essential.
    For initial release, it is needed to be able to produce some kind of printable view, which is not horrible to look at. 


