## The LCD control module supports the creation of a linked-list based LCD menu system. Menus can display text and optionally support user interaction, and can be linked together to form different navigation structures.

---
### Usage Guide:
Before you include `BCI.h`, you must define `MENU_NUM` to be the number of menus in your menu system. For example, `#define MENU_NUM 2` is appropriate for a system using two menus.

In addition, the function `void invoke(int func)` must be implemented. This function is used for menu callbacks. The value of the callback is passed to `invoke` as `int func`. The recommended implementation of `invoke` is to switch over `int func`.

---
### Function Reference:
`menu* newMenu(const string *msg, const int dispatchFuncVal = -1, const menu *next = NULL, const menu *prev = NULL, const menu *up = NULL, const menu *down = NULL)`

This function returns an initialized menu. The parameter `msg` is a string, which is displayed as the menu's text on the LCD. The parameter `dispatchFuncVal` is the value of the menu's callback in LCD Control's dispatch table. If you want a menu to run a callback when the LCD's center button is pressed, use this parameter and a matching case in `invoke`. The parameters `next`, `prev`, `up`, and `down` are slots for menus that can be linked at initialization time. If you don't link menus using these parameters, you can use functions `formLevel`, `putMenuInRow` and `linkMenus` instead.

-
`void setBacklightBlinkRate(const int rate)`

This function sets the blink rate of the LCD backlight. The units of `rate` are Hz. A rate zero will hold the backlight on.

-
`void changeFunction(menu *m, const int func)`

This function changes the callback a menu has.

-
`void changeMessage(const menu *m, const string *newMsg)`

This function changes the message a menu has, which is displayed on the LCD.

-
`bool getLCDSafetyState()`

This function returns whether LCD Control's safety fired. If configured, the safety will start task `userControl` and stop the LCD Control task. The intent of this safety is to give control to a driver when a match begins, even if the robot is waiting for input.

-
`void formLevel(menu *parent, menu *child)`

This functions forms a hierarchical level between a parent menu and a child menu. If the LCD's center button is pressed on the parent menu, and the parent menu doesn't have a callback function, LCD Control will try to navigate to the child of parent. This function supports up to six children. If you have more children, use this function instead:

`void formLevel(menu *parent, menu *startingMenu, const int count = 1)`

In this instance, `child` has become an array specified by `starginMenu`, the first element of the array, and `count`, the length of the array.

-
`void putMenuInRow(menu *m, menu *next, menu *prev = NULL)`

This functions inserts a menu into a row. The final result looks like this:

`prev <-- m --> next`

-
`void linkMenus(menu *m1, menu *m2)`

This function links menus together to form a one-level list. This function supports up to seven menus. If you want to link more, use this function instead:

`void linkMenus(menu *m1, const int count = 1)`

Here, `m1` and `m2` have become an array specified by `m1`, the first element of the array, and `count`, the length of the array.

-
`task updateLCDTask()`

This task is the main LCD Control task. Start this task when your all of your menus are initialized and you want to begin interaction.

-
For further reference, see `Modules\Core\lcdControl.h`

---
### Typical usage:

    #define MENU_NUM 3 //Tell BCI we want to have three menus
    #include "BCI.h" //Include BCI after we've told it what we want
    
    //Make our three menus, these must be pointers
    menu *mainMenu, *callbackMenu, *parentMenu;
    
    task main()
    {
      //Make a menu with only a string
      mainMenu = newMenu("Main Menu");
    
      //Menu a menu with a string and a callback
      callbackMenu = newMenu("Callback", 1);
    
      //Make a menu with only a string
      parentMenu = newMenu("Parent");
    
      //Link the two menus together. linkMenus() supports up to seven menus. If you
      //want to link more, give it an array of menus and the length of the array
      linkMenus(mainMenu, callbackMenu);
    
      //Form a level between parentMenu and mainMenu. If we hit the center button on
      //parentMenu, we will move down to mainMenu. If we hold the center button on
      //mainMenu, we will move up to parentMenu. If we navigate to callbackMenu and
      //try holding up, we won't move up to parentMenu because we havnen't linked it
      //n formLevel()
      formLevel(parentMenu, mainMenu);
    }
    
    //We need to implement invoke
    void invoke(int func)
    {
      switch (func)
      {
        //Each case of the switch corresponds to a different callback
        //Case 1 corresponds to the second parameter to newMenu for callbackMenu
        case 1:
          writeDebugStreamLine("Callback run!");
          break;
    
        default:
          break;
      }
    }