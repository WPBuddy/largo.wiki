Largo uses the [[https://wordpress.org/plugins/options-framework/][Options Framework]] for the Appearance > Theme Options menu pages.

If you need to access a Theme Options value, use =of_get_option() instead= of the usual =get_option()=. The theme options pages themselves can be customized from =options.php= in the main theme folder.