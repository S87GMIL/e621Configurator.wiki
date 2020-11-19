More specific view configurations are always loaded last, meaning that a view configuration for path "/posts" and the parameters "?tags=order:score", will be loaded a view configuration only containing the "/posts" path without any parameters.<br>
This enables you to create a general config for the posts page and specific ones for certain posts or search parameters.

1. Create a new profile or press "Edit" on an existing one.
2. Under the "View Configurations" section, enter the view path e.g. /posts, /post_sets etc. and press "Create"
<br>If you would like to configure the view you are currently on, just press "Use Current Path" and hit "Create"
3. In the top part of the dialog you can now see the entered path, check the "Include subpaths" checkbox if subpaths like "/posts/2459981" should be included.<br>
Underneath the path input you can define specific URL parameters that have to match in order for the view configuration to become active, an example would be you sets, here the creator ID in the URL has to match yours e.g. "\*[creator_id]=450757*".<br>
You can always press "Use Current Parameters" if you want to use the current parameters.<br>
This path and parameters are used to determine which view configuration should be used.
4. Press "Back" and save the profile