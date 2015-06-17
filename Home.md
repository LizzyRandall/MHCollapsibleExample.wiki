Welcome to the MHCollapsibleExample wiki!

This wiki includes specifics for the various pieces used in this example.

What triggered the creation of this repository was a task to make a filter modal for MissionHub iOS.

There are lots of labels, surveys, etc. for each organization within MissionHub, which means the user would be scrolling a lot in order to pick what they want to filter on regarding contacts. The request was made to filter on survey questions, etc. instead of just labels.

The filter modal needed to do the following:
* Collapse/Expand options based on type ex: Labels, Surveys (with survey questions), Interactions
* Each of these entities will have the list for the organization such as Freshman, Sophomore, Junior for Labels
* Handle modal interactions when a user picks a special cell, such as a survey answer for a question. The corresponding selection should pop up a modal depending on what type of question it is (multiple choice, free answer/text field)
* Handle clear, save and cancel options for "mini" modals (modals for cell interaction) and for the filter modal as a whole
* Package a filter into a class that can be parsed to get what the user really wanted to filter on
