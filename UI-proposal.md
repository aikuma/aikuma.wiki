## Motivation

Aikuma started out using a wizard-style workflow where a user would be presented with a number of steps during a recording activity. The drawback of this approach is that the user is committing to a long chain of actions before they may change the activity they are performing. 

Recently this has changed so that activities contain a minimal number of steps. This is a better approach because it allows the application to be flexible as regards to the actions that the user is willing and able to perform at any one time. It should remain the guiding principal.

The current expectation is that the user will manually choose to perform the previous steps in the wizard, such as providing a photograph and indicating the speakers. Unless the user does this, we our metadata will be very sparse which makes it harder to incorporate into a workflow.

This is also motivated by my dislike of the long-press mechanism for actions which ought to be undertaken routinely. 

## The item list (main activity)

I propose that the list item entry (of primary recording) is expanded with notifications. For example, a minimal item may have no recording name, no text description, no picture and no associated speakers. In this case the notification bar will indicate that further actions are required. 

UI options: This notification at a minimal level could simply be a flashing red exclamation mark, or something suitably attention grabbing. Alternatively it could be a segmented-bar which progresses depending on how many of the optional activities have been performed. For now I suggest a single 'needs more work' prompt will suffice.

![](http://s17.postimg.org/mpyvvslwv/uiproposal_main.png)

In this example of the item list, a general warning icon is presented as well as colour coded icons for key metadata. Only the warning icon is essential.

## The item view

Within the expanded item view we present an action bar similar to the current long-press action bar. The critical difference is that the action bar is *always* present directly underneath the primary recording. This is justified for two reasons:

1. It allows fast activity for high-frequency actions
2. The primary recording is highlighted, secondary recordings appear underneath for clarity

I suggest that the action bar has two rows. The top row, nearest the recording, is a series of icons that indicate the urgent actions we wish a user to perform to enrich the primary recording such as:

* Picture/camera icon: The user clicks on this and is immediately taken to the camera activity
* People/speakers icon: The user clicks on this and is immediately taken to user tagging
* Text 'T' icon: The user clicks on this and can change name of recording and description
* Speaking question mark icon: The user clicks on this and records a per-file commentary (maybe) 

If pictures, speakers, text entries  and per-file commentary are not present then we draw a red bar under the icon. If they are present, we draw a green bar. If all icons are green (done) then the item view on the main activity no longer calls for attention.

The second row of the action bar is essentially the same as the current long-press UI. E.g. Share, tag, respeak, interpret. I suggest that there will be a way to group respeak, interpret, commentary so that the user knows they will be adding a new recording under the action bar. Perhaps an integrated + in the icons.

![](http://s27.postimg.org/96mezxixf/uiproposal_itemview2.png)

This example shows a two-row approach to buttons. The top row offers status indications (here green/red bars) to prompt the user to directly activate the tasks. The second row is intended to represent the actions of the current long-press bar. There is currently some crossover. They will more likely just be a two-row bar. 

The expand icon underneath the derived recording would open out something like the second bar, e.g. the current long-press bar.

## Anticipating issues

"This uses a lot of screen real estate"

Yes. That's fine, the views should scroll.

"What about performing actions on derived recordings?"

Long press is suitable for this, although I would prefer to have an 'expand' button that inserts the reduced action bar (e.g. the second row of the above scription) underneath derived recordings. 

"Some projects might not demand all of the actions as discussed"

True. This seems like it should be a setting where the user specifies which actions should trigger the 'more action required' notification. 



