These configurations can be accessed by creating a new view configuration or pressing "Edit" on an existing one.<br>
All changes become active, once the profile has been saved and activated (Use button)

# Selecting an Element
Most sections that allow you to select one or more elements use a ID / XPath input with a "Select" button next to it.
You can either manually enter an element ID or XPath ([learn more about XPath](https://www.w3schools.com/xml/xpath_syntax.asp)), a good way to get these is by right-clicking an element and pressing "Inspect" to see the element's HTML.<br>
It is also possible to select an element by pressing "Select" next to the input field and clicking on an element, the outlined element's ID or XPath will then be copied to the input field

# Hide Elements
1. Expand the "Hidden Elements" section by pressing "show"
2. Select an element
3. Press "Hide Element"
4. Save the profile

# Modify Element CSS Style or Class
1. Expand the "Modified Elements" section by pressing "show"
2. If you want to select an element using its CSS class, check the "Select by class" checkbox
3. if you checked "Select by class", enter one or more CSS classes to identify one or more elements, otherwise select an element using its ID or XPath
4. Select the operation, either "Add Style" (Add CSS Styles the element) or "Add Class" (Add CSS classes to the element)
5. Enter the values that should be added in the input field below, make sure to enter it in the format described as a placeholder in the input field
6. Press "Modify Element"
7. Save the profile

# Move Element
1. Expand the "Moved Elements" section by pressing "show"
2. Select the element you want to move
3. Select the container, where the element should be moved to
4. Enter the position at which the element should be place in the container (0 is the first position)
5. Press "Move Element"
6. Save the profile

# Change Link Destination
1. Expand the "Changed Links" section by pressing "show"
2. Select a link (anchor HTML tag)
3. Enter a new relative destination e.g. /pools
4. Press "Change Destination"
5. Save the profile

# Create Link / Button
1. Expand the "Created Links" section by pressing "show"
2. Enter an ID for the new link, this can be used to later modify your created element
3. Select a container where the new element should be placed
4. Enter a link / button text
5. Enter a relative destination for the link e.g. /post_sets/new
6. Check the "Open in new Tab" checkbox if the link is supposed to be opened in another tab
7. Select the element type, the only difference being, that the button type has the CSS class button assigned and has a custom background color.
8. Press "Create Link"
9. Save the profile

# Create custom set groups in the "Add to set" dialog (Only works for post view configurations)
1. Expand the "Custom Set Selection Groups" section by pressing "show"
2. Enter a title for the new set group
3. Enter a set selector with which, sets are assigned to the created group, this set selector can contain wild cards in the form of "\*". <br>
Sets are selected using their display name, this means that the selector "\*Avian*", will match all sets containing the word "avian"
4. Enter specific set names, these names have to match the set name exactly (not case-sensitive) and are separated by commas. This can be used in conjunction with the wild card set selector
5. Specify the position at which this new group is supposed to be placed in the "add to set" dropdown
6. Save the profile

# Create custom set tables on the sets page (Only works for sets view configurations)
1. Expand the "Custom Set Tables" section by pressing "show"
2. Enter a title for the new set table
3. Enter a set selector with which, sets are assigned to the created table, this set selector can contain wild cards in the form of "*". <br>
Sets are selected using their display name, this means that the selector "\*2", will match all sets ending with 2
4. Enter specific set names, these names have to match the set name exactly (not case-sensitive) and are separated by commas. This can be used in conjunction with the wild card set selector
5. Save the profile
