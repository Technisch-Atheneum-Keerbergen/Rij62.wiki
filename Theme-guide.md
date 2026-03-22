# This guide will help you apply proper theming throughout your UI

## Normal UI elements
Most UI elements should use basic surface colors, to apply these use:

bg-50 for the pure background

bg-100 - bg-900 for other UI elements, depending on their layer

## UI elements that should draw attention (e.g buttons)

Some elements should draw the attention of the user, like buttons.
The expected action the user would undertake should be primary-500, which is auto applied when using buttons from Button.svelte and defining the variant as "primary".

When the user doesn't want to do what we suggest, that action should use the button variant "ghost".

Lastly we have the "secondary" variant, this shouldn't be used that often but can be useful for actions that are always and option but not necessary to continue like the "basket" button.

# Frequently used components

Some components like buttons but also cards and badges can be and should be used, updating them is not recommended as it might break other UI.
You can find examples of these components in: /admin/components you can view it in a web-browser and see the implementation there.

Good luck!
