You can compile and build Tilix to a custom directory of your choice. The recommended method for installation of Tilix is to run the install script (`install.sh`). It will build and copy all of the required resources to the correct locations. By default, `install.sh` will install Tilix to your `/usr` directory.

However, If you are interested in installing Tilix to a custom location, you can specify the `PREFIX` as an argument to `install.sh` script (e.g : `./install.sh $HOME/.local` will install Tilix into `$HOME/.local`). This requires having to re-compile the glib schema manually and this would require `sudo` privileges.

Follow the steps below to re-compile the glib schema on your machine : 
1. Create a backup of your existing compiled schema.

   `sudo mv /usr/share/glib-2.0/schemas/gschemas.compiled /usr/share/glib-2.0/schemas/gschemas.compiled.bak`
2. Link the Tilix gschema symbolically to `/usr/share/glib-2.0/schemas/`

   `sudo ln --symbolic /path/to/tilix/data/gsettings/com.gexperts.Tilix.gschema.xml /usr/share/glib-2.0/schemas/`
3. Re-compile the schemas to apply the newly added schema.

   `sudo glib-compile-schemas /usr/share/glib-2.0/schemas/`

This should re-compile the necessary schema along with the existing ones and should be sufficient to run your installed version of Tilix right out of your custom directory.

PS : You would also be required to add your custom `bin` directory to your `PATH` so that you can access the application globally from anywhere. 