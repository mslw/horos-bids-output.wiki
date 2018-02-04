# Regular expressions
##  Setting session label and renaming subjects
The plugin lets you set session label in a several ways. You can also modify subject labels. The popover under Subject & session rules button probably requires some explanation.

[[images/subject_session_rules.png]]

Matching and replacing uses regular expressions (sequences of characters which define a pattern). In most cases, they will be will be very simple, such as `(pre|post)` (one of the two words, either pre or post) or `_([a-z]*)$` (a set of letters between an underscore and the end of a string). Should you require a more complex pattern, you can use the tables 1 - 3 in [Apple documentation](https://developer.apple.com/documentation/foundation/nsregularexpression#1965589) for reference.

Here are some examples of elements you may use to build regular expressions:
* `^` - the beginning of a string
* `$` - the end of a string
* `[A-D]` - the set of letters between A and D
* `[BDIS]` - a set of letters: B, D, I, S
* `a|b` - letter a or b
* `[a-z]*` - letters from the set between a and z occurring zero or more times
* `[a-z]+` - letters from the set between a and z occurring one or more times
* `subject-01` - literally the string subject-01
* `subject-[0-9]+` - the string subject- followed by one or more digits

### Setting session labels
There are three options for setting session labels:
1. Fixed: all exported files come from the same session. If you leave it empty, it means that there are no sessions (and the structure will not have a session level).

2. Infer from subject name: can be used if session label was a part of subject name. No specific name format format is assumed. You have to enter a regular expression with one capture group. The match of this group will be removed from subject name and used as the session label.

For example, if subject names are `mystudy_pre_01` and `mystudy_post_01` (pre and post being the session name), one of the possible expressions is `mystudy_(pre|post)_[0-9]*`. The expression matches the whole subject name and the capture group contains either pre or post. Both subject names will then be reduced to mystudy__01 (and can be further altered in the next step). If the expression does not result in a match, session label is set to 'unknown'.

3. Infer from series name: can be used if session label was entered as part of series name. You have to enter a regular expression with one capture group, which will be used to extract session label (in a similar way as before). For each study, the regular expression will be matched against all series names until the first match is found (so it is sufficient to have the session label in only one series). The session label will then be used for the whole study. This option is provided for behaviour consistent with heudiconv.

### Renaming subjects
It is likely that you may wish the DICOM subject name to be modified when creating subject label. You may do this by specifying a pattern to be replaced (behind the scenes, the plugin uses a `StringByReplacingMatchesInString withTemplate` method with the arguments you supply). The 'with' string may be empty (meaning that the matched expression is removed from the label).

If session label was inferred from subject name, then the session label is already removed from subject name. Furthermore, all non-alphanumeric characters will be removed automatically when the subject label is being created.

To use the previous example, you may wish to keep only numeric labels for your subjects. Since this is done after series label gets extracted, replacing `mystudy` (or `mystudy__`) with an empty string will result in `01` subject label.

## Examples
### Example 1: session name in last letter
* Subject names: `mystudy-01-a`, `mystudy-01-b`, `mystudy-01-c`
* Regular expression: `([abc])$` - one letter (a, b or c) at the end of the string, the letter is captured
  * this captures a, b, and c respectively; subject names are reduced to mystudy-01-
  * if no substitution is performed, this will result in `mystudy01` subject label
* Replace `mystudy` with (empty)
  * this leaves only `-01-`, but the non-alphanumeric characters are removed anyway, resulting in `01` label
### Example 2: replacement with a complex template
The objective-c replacement method works with so-called templates, where you can reference subsequent capture groups in the pattern by $1, $2, etc. This comes useful in the following example.
* Subject names: `Chr_W20R_Pilot`, `Chr_W20G_Pilot`, `Chr_W20B_Pilot`
  * The letters R, G, B are session names, W20 is the subject label, both Chr and Pilot were used to identify the study, but are no longer needed.
* Regular expression: `([RGB])_Pilot` - the letter R, G or B before `_Pilot`, only the letter is captured
  * this captures R, G, and B respectively, reducing subject names to `Chr_W20_Pilot`
  * if no substitution is performed, this will result in a clumsy `ChrW20Pilot` subject label
* Replace `Chr_([A-Z0-9]*)_Pilot` with `$1`
  * the expression matches the whole subject name
  * the capture group captures multiple capital letters or numbers placed between underscores - in this case the desired subject label, `W20`
  * the content of the first (and only) capture group becomes the subject label, `W20`
