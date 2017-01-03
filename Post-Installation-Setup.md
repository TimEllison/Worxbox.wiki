# Post Installation Setup  

Before using WorxBox, you'll need to configure both the Workflow Commands you want to use through WorxBox (and subsequently the workflow states under which they reside) and you'll want to specify the templates that represent "Composite" templates.  For most Sitecore implementations you'll specify the templates that represent your pages (your pages inherit from these) and you'll specify all Commands in your workflow that transition state and may or may not perform auto-publish actions.

## Workflow Commands  

WorxBox Builds out sections similarly to how WorkBox does by breaking the item lists out by workflow state.  It does this implicitly based on the workflow commands you choose.  WorxBox takes into consideration however, that there may only be a certain number of Commands one wants to act on when in Composite workflow mode.  As an example, we'll use the Sample Workflow that ships out of box.  In Draft state, we have the "Submit" action that transitions an item from Draft to Awaiting Approval.  Once in Awaiting Approval, one can either "Approve" or "Reject".  For Sample Workflow, one could include all 3 commands "Submit", "Approve" and "Reject" since they simply transition items from one state to another.  

For some workflow implementations, including all commands may not be prudent.  On two separate engagements, I have implemented custom commands that do a whole lot more and may not function well or perform well with WorxBox.  I leave it up to you to test any of your custom commands out to ensure they function well with WorxBox.

## Page Templates  

Most Sitecore implementations will differentiate between Page and Content templates by using different templates for each.  Most solutions will just include Page templates however you may have other types of templates that could also benefit from composite submission.  I encourage you to experiment to help your content authors arrive at a better experience with Workbox.

# Filtering Capabilities  

WorxBox ships with Rules Engine based filtering.  Out of the box you'll discover 2 conditions for authors to use where they can filter items they've changed or items they've created.  If you can write a condition, you can extend filtering way beyond what's available.  I've imagined conditions such as aged content or content that is reaching a publishing restriction window (e.g., Seasonal Content) however these conditions may not fit well with how other shops work.  

I will include additional instructions for writing conditions in a future write-up.