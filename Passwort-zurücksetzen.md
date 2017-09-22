# Passwort zurücksetzen

Falls ein Benutzer sein Password vergessen hat, gibt es folgende Möglichkeiten:

# Mit Administratorrechten
Ein Administrator kann die Passwörter anderer Benutzer zurücksetzen: 
Dazu muss er `System->Benutzer` aufrufen und den gewünschten Benutzer auswählen. Im Tab "Passwort setzen" kann ein neues Passwort für den Benutzer gesetzt werden.

# Mit reset_admin_pw.php
Sollte es nicht möglich sein mit Hilfe der oben genannten Methode ein Passwort zu ändern (z.B. weil der Administrator sein Password vergessen hat), kann man das Passwort wie folgt ändern (Zugriff auf den Webserver benötigt): 
1. Kopiere die Datei `reset_admin_pw.php.noexec` aus dem Ordner `readme/` in das Wurzelverzeichnis von Part-DB.
2. Benenne die Datei in `reset_admin_pw.php` um.
3. Rufe http://Dein-Server.foo/reset_admin_pw.php in einem Browser auf. Das Passwort des Hauptadministrators wird zurückgesetzt und der Benutzername und das neue Passwort wird angezeigt. 
4. Ändere das Passwort des Administrators und lösche die `reset_admin_pw.php` Datei.