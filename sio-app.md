# Sio App

App is a container element for an Sio application. There should only be one <sio-app> element per project.

`<sio app title="" menu="" sidemenu="">`

## Properties

### title
This property let  you specify the title of your app.

### menu
This property let  you specify id of main menu of your app.

### sidemenu
This property let  you specify how the menu is displayed

* **none :**  no display
* **overlay :** overlay mode with swipe enabled
* **toogle :** overlay mode without swipe
* **reveal :** reveal mode

## Slot

* **side_header :** header of menu panel (default title of application)
* **side_content :** content of menu panel (default main menu)
* **footer_content :** footer of menu panel (default silicia credits)


