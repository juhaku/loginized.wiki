# Loginized is not listing any of themes or theme I want
If there is a case that application is not listing theme you want it to list it is because that theme does not have __gnome-shell/gnome-shell-theme.gresource__ in it. Only compiled themes can be currently installed as login theme via Loginized.

To solve this issue without furhter Googling you could follow next few simple steps:
 * Make folder __gnome-shell__ in your theme folder located in __/usr/share/themes/mytheme/__.
 * Run following command in terminal __# loginized-cli compile /usr/share/themes/mytheme /usr/share/themes/mytheme/gnome-shell__
 * Tada! Now when you restart the Loginized application or even run command __$ loginized-cli list__ it should list the theme you just compiled to be available in application.

Of course replace your the __mytheme__ with actual name of the theme.