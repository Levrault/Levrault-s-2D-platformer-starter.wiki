### Layout

Every menu interface should inherit from a Layout (you can create has much layout as you want). By my experience with interface, is way easier to update multiple interfaces this way.

### Navigation

The navigation between each interface is manager with three script

- NavigationRouter: root node that will contains all interface, it will search to next interface to display and manage the navigation history

- NavigationSwitch: Every interface (e.g. title screen menu, options list, video options). Is updated when the route changed.

- NavigationButton: Send an unique id (the switch name) when clicked, create the navigation



### Animation Transition

When a navigation occur, 3 signals are used to indicate the state of the animation

- signal transition_started(anim_name)
- signal transition_mid_animated
- signal transition_finished

For the moment, they are used to display/hide the menu

![menu_navigation](https://raw.githubusercontent.com/Levrault/Levrault-s-2D-platformer-starter/master/docs/menu_navigation.gif)

