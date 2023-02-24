# Lxqt first of all is a fantastic DE, but when it comes to Gtk/Libadwaita apps whether Native or Flatpak (Ignoring Snaps) , we can see poor and ugly fonts which are not the same as of system fonts, the cursor and themes are also not the same as of system and thus results in Gtk/Libadwaita apps looking ugly.

## This Problem can be fixed in few easy steps as follows -:
  i) Install Xsettingsd if not installed and do remember to logout.

  ii) Now,Check whether Xsettings is properly configured by typing 'xsettingsd' in the terminal, if the output is that no 
      xsettingsd file found, and the command is quit, that means Xsettingsd isnt properly configured, you should then do the 
      following.

  iii) Create Xsettingsd file by doing the following in your Terminal as follows -:

          a) sudo touch .xsettingsd

          b) featherpad .xsettingsd

          c) This is my Xsettingsd file,copy the contents and modify as needed :
                                                           # Configure our fonts.
                                                             Xft/Antialias 1
                                                             Xft/HintStyle "hintslight"
                                                             Xft/Hinting 1
                                                             Xft/RGBA "rgb"
                                                             Xft/lcdfilter "none"
                                                             Xft/DPI -1

                                                           # Configure our Display
                                                             Gtk/CursorThemeName "Breeze_Snow"
                                                             Net/IconThemeName "Papirus-Dark"
                                                             Net/ThemeName "Yaru-dark"
                                                             Gtk/FontName "Ubuntu 13"
 
          d) If you are confused about the spellings and name of fonts and icon simply open lxqt config directory in read mode 
             only with the following -->  xdg-open ~/.config/lxqt/lxqt.conf  
            **(DONT SAVE ANYTHING OR TRY TO MODIFY THE CONFIG FILE ONLY COPY THE ICON AND FONT NAMES ETC.)

          e) After your .xsettingsd file is ready, save it and enter password when asked.

          f) Now go to Session settings of lxqt and in autostart tab, click add and when the tab appears in the command section   
             type xsettingsd and name the auto start xsettings, click ok and exit.

          g) Logout or reboot, yipee Gtk apps will now look more beautiful and Native. 